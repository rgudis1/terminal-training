# Future-Ready Engineer - LLMs, Cloud & Hybrid Architecture
# 12-week hands-on plan + daily habits (RHEL and macOS)

---

## HOW TO USE THIS GUIDE

- **Daily:** 60-90 min. Follow the routine below every day, even on busy days (do 20 min minimum).
- **Weekly:** finish the week's lab and tick its checkpoint. Don't move on until the checkpoint passes.
- **One project, growing every week:** everything builds into a single app called `askdocs`
  (an AI assistant over your own documents) that ends up deployed, hybrid and observable.
- **Time split:** 70% building, 20% reading primary sources, 10% writing/teaching.

### The Daily Routine

| Time   | What                    | Example                                                        |
|--------|-------------------------|----------------------------------------------------------------|
| 15 min | Read a primary source   | One changelog, model release note, or paper abstract + figures |
| 45 min | Build                   | One small feature or fix on `askdocs`                          |
| 10 min | Tool drill              | git / docker / kubectl / terraform / cloud CLI commands        |
| 5 min  | Learning log            | 3 lines: tried / broke / learned                               |

```bash
# Learning log - one command, zero friction
mkdir -p ~/learning-log
log() { echo "$(date +%F) | $*" >> ~/learning-log/log.md; }   # add to ~/.bashrc or ~/.zshrc

log "tried: pgvector hybrid search | broke: wrong dims | learned: embedding size must match column"
tail -20 ~/learning-log/log.md     # weekly review
```

---

## PHASE 0: Setup (Day 1-2)

```bash
# Core tools
# RHEL:
sudo dnf install -y git python3.12 python3.12-pip jq podman make
# macOS:
brew install git python@3.12 jq docker make

# Python tooling (fast env + package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version

# Cloud / infra CLIs (pick your cloud; install the others later)
# AWS:   https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
# Azure: https://learn.microsoft.com/cli/azure/install-azure-cli
# GCP:   https://cloud.google.com/sdk/docs/install
# Terraform/OpenTofu, kubectl, kind, helm - install when you reach that phase

# Local LLM runtime
curl -fsSL https://ollama.com/install.sh | sh      # Linux
brew install ollama                                 # macOS
ollama pull llama3.2:3b                             # small model that runs on a laptop

# Project skeleton
mkdir -p ~/projects/askdocs && cd ~/projects/askdocs
git init && uv init
```

**Safety first (do this before any cloud work):**
- Turn on MFA on your cloud root account; never use root for daily work.
- Create a **budget alert** (e.g. $10/month) on day one.
- Keep API keys in env vars or a secrets manager, never in git:

```bash
echo ".env" >> .gitignore
echo 'ANTHROPIC_API_KEY=sk-...' > .env      # load with python-dotenv or `set -a; source .env; set +a`
```

---

## PHASE 1: LLM Foundations (Week 1-3)

### 1.1 Talk to a Model Directly (Week 1)
No frameworks yet. Learn what's really happening.

```python
# chat.py - minimal streaming chatbot with memory
import anthropic

client = anthropic.Anthropic()           # reads ANTHROPIC_API_KEY
history = []

while True:
    user = input("you> ")
    if user in ("exit", "quit"):
        break
    history.append({"role": "user", "content": user})
    reply = ""
    with client.messages.stream(
        model="claude-sonnet-5-5",
        max_tokens=1024,
        system="You are a concise technical assistant.",
        messages=history,
    ) as stream:
        for text in stream.text_stream:
            print(text, end="", flush=True)
            reply += text
    print()
    history.append({"role": "assistant", "content": reply})
```

```bash
uv add anthropic
uv run chat.py
```

**Concepts to understand (write one line each in your log):**
- Tokens, context window, `max_tokens`, temperature
- System prompt vs user messages
- Why the model has "memory" only because *you* resend history
- Streaming vs non-streaming
- Cost = input tokens + output tokens (check pricing page)

**Do the same against a local model** (same idea, different endpoint):
```bash
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.2:3b",
  "messages": [{"role": "user", "content": "Explain a VPC in 2 sentences"}],
  "stream": false
}' | jq -r .message.content
```

✅ **Checkpoint:** a CLI chatbot that works with both a cloud model and a local model.

### 1.2 Prompting, Structured Output & Tools (Week 2)

- Prompt patterns: clear role, explicit format, examples (few-shot), "think step by step" for hard tasks.
- **Structured output:** ask for JSON, validate with Pydantic, retry on failure.
- **Tool use:** the model asks to call your function; you run it and return the result.

```python
# Tool-use skeleton (the core of every "agent")
tools = [{
    "name": "get_disk_usage",
    "description": "Return disk usage for a path",
    "input_schema": {"type": "object",
                     "properties": {"path": {"type": "string"}},
                     "required": ["path"]},
}]
# Loop: send messages+tools -> if stop_reason == "tool_use": run the tool,
# append a tool_result message -> send again -> until stop_reason == "end_turn"
```

**Lab:** build a "server helper" CLI with 3 tools (`disk_usage`, `top_processes`, `tail_log`).
Ask it: "why is my disk full?" and watch it chain tool calls.

✅ **Checkpoint:** you can explain the tool-use loop on a whiteboard without notes.

### 1.3 RAG - Answer Questions Over Your Own Docs (Week 3)
This is the start of `askdocs`.

```bash
# Local vector DB: Postgres + pgvector
podman run -d --name pg -e POSTGRES_PASSWORD=dev -p 5432:5432 pgvector/pgvector:pg16
# (macOS: use docker instead of podman)

ollama pull nomic-embed-text        # local embedding model
uv add psycopg[binary] pgvector pypdf
```

**Pipeline to build:**
```
documents -> chunk (500-1000 tokens, overlap) -> embed -> store in pgvector
question  -> embed -> top-k similar chunks -> (rerank) -> LLM answers WITH citations
```

**Experiments (log the results):**
- Chunk size 300 vs 800 vs 1500 — which answers better?
- Vector search only vs **hybrid** (vector + keyword `tsvector`)
- With vs without telling the model "say 'I don't know' if the answer isn't in the context"

✅ **Checkpoint:** `askdocs ask "..."` answers from your own notes/PDFs and cites sources.

---

## PHASE 2: Evals & Agents (Week 4-5)

### 2.1 Evals - The Professional Skill (Week 4)
If you can't measure it, you can't improve it.

```bash
mkdir -p evals
```

```jsonc
// evals/questions.jsonl - start with 20, grow to 100
{"q": "What port does pgvector container expose?", "must_contain": ["5432"]}
{"q": "How do I detach from tmux?", "must_contain": ["Ctrl"], "source": "README.md"}
```

**Build `make eval` that reports:**
- Retrieval hit rate (was the right doc in top-k?)
- Answer correctness (string checks + LLM-as-judge with a rubric)
- Latency p50/p95 and cost per question

```bash
make eval            # run before AND after every change
git commit -m "chunk 800->500: correctness 72% -> 81%"   # numbers in commits
```

✅ **Checkpoint:** every change to `askdocs` now has a before/after score.

### 2.2 Agents & MCP (Week 5)
- An agent = model + tools + loop + stopping condition. Keep it simple.
- **MCP (Model Context Protocol):** a standard way to expose tools/data to any AI client.

**Lab:**
1. Wrap `askdocs` search as an **MCP server** (official Python SDK: `uv add mcp`).
2. Connect it to an MCP client (e.g. Claude Code / Claude Desktop) and query your docs from there.
3. Add one write action (e.g. "save a note") and require confirmation for it.

**Learn when NOT to use an agent:** if a fixed pipeline works, use the pipeline. Agents cost
more, are slower and are harder to test.

✅ **Checkpoint:** your docs are searchable from an AI client through your own MCP server.

### 2.3 Optional Lab: Mini-Shunt - Local Delegation (Week 4-5)
Idea from Spotify's "Shunt" plugin: send big, simple reading/writing jobs to a cheap
worker model so the main agent's context stays small. Here the worker is your **local
Ollama model**, so files never leave your machine (same pattern as Phase 5 hybrid).

**The key question this lab answers:** *when does delegating to a small model actually help,
and when does it lose important details?* The eval matters more than the scripts.

```
Claude / you ──> bulk-read "which methods write to the DB?" a.py b.py
                    │  script reads files (contents never enter Claude's context)
                    │  wraps each in <file path="..."> ... </file>
                    ▼
                 Ollama (llama3.2:3b, temperature 0.2, num_ctx 8192)
                    │
                    ▼
                 short structured answer ──> back to Claude / you
```

**Build 1 - `bulk-read` (Week 4):**
```python
# tools/bulk_read.py  usage: uv run tools/bulk_read.py "question" file1 file2 ...
import sys, pathlib, ollama

question, paths = sys.argv[1], sys.argv[2:]
files = "\n".join(
    f'<file path="{p}">\n{pathlib.Path(p).read_text()}\n</file>' for p in paths
)
resp = ollama.chat(
    model="llama3.2:3b",
    options={"temperature": 0.2, "num_ctx": 8192},   # default 4096 is too small for big files
    messages=[
        {"role": "system", "content":
            "Answer ONLY the question. Be concise. List relevant names (functions, classes, "
            "config keys) and the file they are in. Say 'not found' if the files don't answer it. "
            "Do not give line numbers."},
        {"role": "user", "content": f"{files}\n\nQuestion: {question}"},
    ],
)
print(resp.message.content)
```

**Build 2 - `code-write` (Week 4):** spec + reference file in, code out, written straight to disk.
```bash
uv run tools/code_write.py --spec "pytest tests for chunk_text(): empty input, overlap, max size" \
    --reference tests/test_embed.py --out tests/test_chunk.py
# Strip ``` fences from the reply. Then ALWAYS: uv run pytest tests/test_chunk.py
```

**Measure it - the eval (Week 4):**
Pick 10 questions over files in `askdocs` (and a bigger open-source repo you clone).
For each, compare *Claude reads the files* vs *Claude uses bulk-read*:

| Metric                       | How                                                     |
|------------------------------|---------------------------------------------------------|
| Tokens into main context     | Size of file contents vs size of bulk-read answer      |
| Correct? (did it miss things)| You check against the source; score right / partial / wrong |
| Latency                      | `time uv run tools/bulk_read.py ...`                    |
| Generated tests pass + test the right behavior | `pytest` + read the asserts             |

Expected result: good for *"where is X / what calls Y"*, poor for *"is this correct /
thread-safe / why does it fail"*. Write down where your line is.

**Wire it up (Week 5):**
1. Expose `bulk_read` and `code_write` as tools on your MCP server from 2.2.
2. Add a Claude Code **skill** that explains when to use them.
3. Optional **PreToolUse hook**, in the project's `.claude/settings.json` only (so it never
   affects other repos). Start in **log mode**: record full reads of files over 350 lines
   to a file and allow them. Switch to **block mode** (exit code 2 + a message pointing to
   `bulk_read`) only if the eval says it's worth it. Reads with offset/limit always pass.

**Rules from the original design (keep them):**
- Summaries are for *finding* code. Before editing, read the real code (targeted read).
- Don't delegate debugging, architecture decisions or security-sensitive code.
- Don't trust worker line numbers.
- Small files: skip delegation, the extra round trip costs more than it saves.

✅ **Checkpoint:** an eval table showing where Mini-Shunt helps and where it fails,
plus a decision: keep the hook in log mode, block mode, or remove it.

---

## PHASE 3: Cloud Foundations (Week 6-8)
Pick ONE cloud. Concepts transfer.

| Concept           | AWS                  | Azure                       | GCP                     |
|-------------------|----------------------|-----------------------------|-------------------------|
| Identity          | IAM                  | Entra ID + RBAC             | IAM                     |
| Network           | VPC                  | VNet                        | VPC                     |
| VMs               | EC2                  | Virtual Machines            | Compute Engine          |
| Containers (easy) | ECS / App Runner     | Container Apps              | Cloud Run               |
| Kubernetes        | EKS                  | AKS                         | GKE                     |
| Object storage    | S3                   | Blob Storage                | Cloud Storage           |
| Managed Postgres  | RDS / Aurora         | Database for PostgreSQL     | Cloud SQL / AlloyDB     |
| Secrets           | Secrets Manager      | Key Vault                   | Secret Manager          |
| Managed LLMs      | Bedrock              | AI Foundry                  | Vertex AI               |
| Hybrid mgmt       | EKS Anywhere / SSM   | Arc                         | GKE Enterprise (Anthos) |

### 3.1 Containerize (Week 6)

```dockerfile
# Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN pip install uv && uv sync --frozen --no-dev
COPY . .
EXPOSE 8000
CMD ["uv", "run", "uvicorn", "askdocs.api:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
# Add a small FastAPI layer first: POST /ask {"q": "..."}
podman build -t askdocs:dev .
podman run --rm -p 8000:8000 --env-file .env askdocs:dev
curl -s localhost:8000/ask -d '{"q":"what is in my notes about tmux?"}' -H 'content-type: application/json' | jq
```

**Daily drills this week:** `docker/podman ps, logs -f, exec -it, inspect, images, system prune`

### 3.2 Infrastructure as Code (Week 7)
Never click-ops the same thing twice.

```bash
mkdir -p infra && cd infra
# terraform (or tofu) init / fmt / validate / plan / apply / destroy
```

**Lab - write Terraform for:**
- A private network (VPC/VNet) with public + private subnets
- Managed Postgres with pgvector in the private subnet
- Container service running `askdocs` image
- Secret for the API key, read by the container through its identity (no keys in env files)
- Budget alert

```bash
terraform plan -out plan.tfplan
terraform apply plan.tfplan
# ...test it...
terraform destroy          # ALWAYS tear down labs at the end of the day
```

### 3.3 CI/CD (Week 8)

```yaml
# .github/workflows/ci.yml - outline
# on: push / pull_request
# jobs:
#   test:   uv sync -> pytest -> make eval (fail if score drops)
#   build:  build + push image to registry
#   deploy: terraform plan (on PR) / apply (on main), using OIDC - no long-lived cloud keys
```

✅ **Checkpoint:** push to `main` -> tests + evals run -> image builds -> app deploys to cloud.
Tear down with one command.

---

## PHASE 4: Kubernetes (Week 9)

```bash
# Local cluster
kind create cluster --name lab
kubectl get nodes

# Daily kubectl drills
kubectl get pods -A
kubectl describe pod <name>
kubectl logs -f deploy/askdocs
kubectl exec -it deploy/askdocs -- sh
kubectl port-forward svc/askdocs 8000:80
kubectl rollout restart deploy/askdocs
kubectl rollout undo deploy/askdocs
kubectl get events --sort-by=.lastTimestamp
```

**Lab:**
- Write Deployment, Service, ConfigMap, Secret manifests for `askdocs`
- Package as a Helm chart
- Add readiness/liveness probes and resource requests/limits
- Run Ollama in the cluster as its own Deployment; point `askdocs` at it via the Service DNS name
- Set up **GitOps** with Argo CD: the cluster syncs from your git repo

✅ **Checkpoint:** `git push` changes a value -> Argo CD rolls it out -> `rollout undo` works.

---

## PHASE 5: Hybrid Architecture (Week 10-11)
Real companies keep some data on-prem (compliance, cost, latency) and use cloud for scale.

### 5.1 The Pattern to Build

```
                 ┌──────────────── ON-PREM / LOCAL ───────────────┐
 user ──> API ──>│ router ──> sensitive? ──yes──> local model     │
                 │    │                          (Ollama / vLLM)  │
                 │    │                                           │
                 │    └──no──> redact PII ──> VPN / private link ─┼──> cloud LLM
                 │                                                │   (Bedrock / Foundry /
                 │ pgvector (docs never leave)                    │    Vertex / direct API)
                 └────────────────────────────────────────────────┘
                     observability (OpenTelemetry) across both sides
```

### 5.2 Labs
1. **Router:** classify each request (rules first, then a small local model) -> local or cloud.
2. **PII redaction** before anything leaves the "on-prem" side (emails, phone numbers, IDs).
3. **Fallback:** if the cloud call fails or times out, fall back to the local model.
4. **Connectivity concepts:** set up a site-to-site VPN or WireGuard tunnel between your
   machine/home lab and your cloud VPC; reach the private Postgres without a public IP.
5. **Identity:** workload identity federation (OIDC) so on-prem workloads get short-lived
   cloud credentials instead of stored keys.
6. **Run the eval suite against both paths:** compare quality, latency and cost of local vs cloud.

**Topics to read about (15-min daily slot):**
- Data residency & sovereignty
- DNS across environments (split-horizon, private DNS zones)
- Azure Arc / EKS Anywhere / GKE Enterprise: managing on-prem k8s from the cloud
- GPU capacity planning: when owning GPUs beats renting

✅ **Checkpoint:** sensitive questions never leave your machine (prove it with logs);
others go to the cloud; quality numbers exist for both.

---

## PHASE 6: Production-Ready (Week 12)

```bash
# Observability stack (local)
# - OpenTelemetry SDK in askdocs -> traces for every request
# - Prometheus + Grafana -> latency, error rate, tokens, cost
# - LLM tracing: Langfuse or Arize Phoenix (both self-hostable)
```

**Checklist:**
- [ ] Auth on the API (API key or OIDC)
- [ ] Rate limiting per user
- [ ] Prompt caching for repeated system prompts/context
- [ ] Token + cost dashboard, with an alert on spend
- [ ] Prompt-injection guard: retrieved docs are data, not instructions
- [ ] Evals run in CI and block regressions
- [ ] Runbook: how to roll back, rotate keys, switch model provider
- [ ] README with an architecture diagram and your eval numbers

✅ **Final checkpoint:** write a 1-page blog post / LinkedIn post: "I built a hybrid RAG
assistant — here's what I measured." Link the repo. This is your portfolio piece.

---

## WEEKLY / MONTHLY / QUARTERLY RHYTHM

```
Weekly   - finish the week's lab + checkpoint
         - 1 public artifact (commit, short post, demo GIF)
         - review learning log (Sunday, 15 min)

Monthly  - delete/ignore tools you didn't use
         - re-run evals with the newest models; note what changed
         - 1 deep-dive read (a paper, or an architecture blog from a big company)

Quarterly- optional certification if it helps your job:
           AWS SA Associate | Azure AI Engineer (AI-102) | CKA | Terraform Associate
         - update resume/portfolio with numbers from your projects
```

---

## STAYING CURRENT WITHOUT DROWNING

**Primary sources (pick 5, not 50):**
- Model provider news/docs: Anthropic, OpenAI, Google DeepMind, Meta AI
- Your cloud's "What's New" feed
- Hugging Face trending models & papers
- Simon Willison's blog (practical LLM engineering)
- One newsletter: Latent Space, The Batch, or similar

**Filter for every new tool/framework:**
1. What problem does it solve that I actually have?
2. Is it a thin wrapper over something I already understand?
3. Can I try it in 30 minutes inside `askdocs`? If yes, try it. If no, bookmark and move on.

**Foundations that never expire (practice in the 10-min drill slot):**
- Python, SQL, Linux, networking, git (see `README.md` for terminal mastery)
- How transformers/attention work (Karpathy "Neural Networks: Zero to Hero")
- System design: queues, caching, idempotency, rate limits, retries with backoff

---

## QUICK REFERENCE - DAILY DRILL ROTATION

| Day | Drill (10 min)                                                    |
|-----|-------------------------------------------------------------------|
| Mon | git: rebase, bisect, stash, worktree                              |
| Tue | containers: build, run, logs, exec, inspect, multi-stage builds   |
| Wed | kubectl: get/describe/logs/exec/port-forward/rollout              |
| Thu | terraform: plan/apply/state list/import/destroy                   |
| Fri | cloud CLI: list/describe resources, IAM policy checks, costs      |
| Sat | Python: async, typing, write a tiny CLI from scratch              |
| Sun | review learning log + plan next week                              |

---

## THE RULES
1. **Build every day.** Even 20 minutes.
2. **Measure.** Evals for AI, metrics for infra, costs for everything.
3. **Tear down labs.** Budget alerts on.
4. **Ship ugly, then improve.**
5. **Teach what you learn.** Writing exposes gaps fast.
