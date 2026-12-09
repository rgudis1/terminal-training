# Terminal Mastery - GUI Independence Training
# Works on both RHEL and macOS

> **Next step:** once you're comfortable here, follow the 12-week
> [LLMs, Cloud & Hybrid Architecture roadmap](ai-cloud-hybrid-roadmap.md).

---

## PHASE 1: Foundation (Week 1-2)
Master these before anything else.

### 1.1 Navigation & File Management

```bash
# Navigation
cd ~/projects              # go to directory
cd -                       # go back to previous directory
cd ..                      # go up one level
pushd /tmp && popd         # bookmark directory, then return

# Listing
ls -lah                    # list all, human-readable sizes
ls -lt                     # sort by modification time
ls -lS                     # sort by size
tree -L 2                  # visual directory tree (2 levels deep)

# File operations
cp -r src/ backup/         # copy directory recursively
mv old.txt new.txt         # rename/move
mkdir -p a/b/c             # create nested directories
rm -ri folder/             # remove interactively (safe)

# Disk usage
du -sh *                   # size of each item in current dir
du -sh * | sort -h         # sorted by size
df -h                      # disk space on all mounts

# File info
file document.pdf          # what type of file is this?
stat myfile.txt            # detailed file metadata
wc -l *.py                 # count lines in all python files
```

### 1.2 Viewing & Reading Files

```bash
# Quick view
cat file.txt               # print entire file
head -20 file.txt           # first 20 lines
tail -20 file.txt           # last 20 lines
tail -f /var/log/messages   # follow log in real-time (Ctrl+C to stop)

# Paging (for large files)
less file.txt               # scrollable viewer
  # Inside less:
  # /pattern    search forward
  # ?pattern    search backward
  # n/N         next/prev match
  # g/G         go to top/bottom
  # q           quit

# Quick file differences
diff file1.txt file2.txt
diff -u old.py new.py       # unified diff (like git)
```

### 1.3 Search - Your Superpower

```bash
# Find files by name
find . -name "*.py"                    # all .py files
find . -name "*.log" -mtime -1         # .log files modified in last 24h
find . -type f -size +100M             # files larger than 100MB
find . -name "*.pyc" -delete           # find and delete .pyc files

# Search file contents
grep -r "TODO" .                       # search recursively
grep -rn "def main" --include="*.py"   # search with line numbers, only .py
grep -ri "error" /var/log/             # case-insensitive in logs
grep -v "^#" config.conf               # show lines NOT starting with #
grep -c "pattern" file.txt             # count matches

# Faster alternative (install if needed)
# RHEL: sudo dnf install ripgrep
# macOS: brew install ripgrep
rg "pattern" .                         # ripgrep - much faster
rg -t py "import"                      # search only python files
rg -l "TODO"                           # list files with matches only
```

---

## PHASE 2: Text Editing with Vim (Week 2-3)
This is the #1 skill for GUI independence.

### 2.1 Vim Survival Kit (memorize these first)

```
vim file.txt               # open file

# MODES (this is the key concept)
i                          # enter INSERT mode (type normally)
Esc                        # back to NORMAL mode
v                          # enter VISUAL mode (select text)
:                          # enter COMMAND mode

# Save & Quit (from NORMAL mode)
:w                         # save
:q                         # quit
:wq                        # save and quit
:q!                        # quit without saving
ZZ                         # save and quit (faster)

# Movement (NORMAL mode) - USE THESE, not arrow keys
h j k l                   # left, down, up, right
w / b                     # jump word forward / backward
0 / $                     # start / end of line
gg / G                    # top / bottom of file
Ctrl+d / Ctrl+u           # half-page down / up
```

### 2.2 Vim Editing Power

```
# Deleting
x                          # delete character
dd                         # delete line
dw                         # delete word
d$  or  D                  # delete to end of line
5dd                        # delete 5 lines

# Copy & Paste
yy                         # copy (yank) line
5yy                        # copy 5 lines
p                          # paste after cursor
P                          # paste before cursor

# Undo & Redo
u                          # undo
Ctrl+r                     # redo

# Search & Replace
/pattern                   # search forward
n / N                      # next / previous match
:%s/old/new/g              # replace all in file
:%s/old/new/gc             # replace all, ask confirmation

# Multi-file editing
:e otherfile.txt           # open another file
:bn / :bp                  # next / previous buffer
:ls                        # list open buffers
:split file.txt            # horizontal split
:vsplit file.txt           # vertical split
Ctrl+w w                   # switch between splits
Ctrl+w q                   # close split

# Useful tricks
.                          # repeat last command
*                          # search for word under cursor
ciw                        # change inner word (delete word + insert mode)
ci"                        # change inside quotes
>>  /  <<                  # indent / un-indent line
```

### 2.3 Practice Exercise
```bash
# Run the built-in vim tutor (takes ~30 min)
vimtutor
```

---

## PHASE 3: Terminal Multiplexer - tmux (Week 3-4)
Run multiple terminals in one window. Essential for remote work.

### 3.1 Install & Start

```bash
# Install
# RHEL: sudo dnf install tmux
# macOS: brew install tmux

tmux                       # start new session
tmux new -s work           # start named session
tmux ls                    # list sessions
tmux attach -t work        # reattach to session
```

### 3.2 tmux Commands (prefix = Ctrl+b)

```
# Sessions
Ctrl+b d                   # detach (session keeps running!)
Ctrl+b $                   # rename session
Ctrl+b s                   # switch between sessions

# Windows (like browser tabs)
Ctrl+b c                   # create new window
Ctrl+b n / p               # next / previous window
Ctrl+b 0-9                 # go to window by number
Ctrl+b ,                   # rename window
Ctrl+b &                   # close window

# Panes (split current window)
Ctrl+b %                   # split vertically (left|right)
Ctrl+b "                   # split horizontally (top/bottom)
Ctrl+b arrow-key           # move between panes
Ctrl+b z                   # zoom pane (toggle fullscreen)
Ctrl+b x                   # close pane
Ctrl+b Space               # cycle pane layouts

# Copy mode (scroll & copy)
Ctrl+b [                   # enter copy mode (scroll with arrows/PgUp)
q                          # exit copy mode
```

### 3.3 Recommended tmux config

```bash
# Create ~/.tmux.conf with these settings:
cat > ~/.tmux.conf << 'EOF'
# Better prefix (Ctrl+a instead of Ctrl+b)
unbind C-b
set -g prefix C-a
bind C-a send-prefix

# Split panes with | and -
bind | split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"

# Mouse support
set -g mouse on

# Start windows and panes at 1, not 0
set -g base-index 1
setw -g pane-base-index 1

# 256 colors
set -g default-terminal "screen-256color"

# Status bar colors (matches our Dracula theme)
set -g status-style 'bg=colour236 fg=colour253'
set -g status-left '#[fg=colour84,bold] #S '
set -g status-right '#[fg=colour215] %H:%M #[fg=colour117] %d-%b '
set -g window-status-current-style 'fg=colour141,bold'
set -g pane-border-style 'fg=colour237'
set -g pane-active-border-style 'fg=colour117'

# Fast escape (for vim)
set -sg escape-time 10

# Big history
set -g history-limit 50000
EOF
```

### 3.4 Typical Workflow

```
# SSH into server, start tmux
tmux new -s project

# Window 1: Editor (vim)
# Window 2: Running app / server
# Window 3: Git / misc commands

# Disconnect your SSH? No problem!
# Everything keeps running. Reconnect and:
tmux attach -t project
```

---

## PHASE 4: Process & System Management (Week 4-5)

### 4.1 Process Management

```bash
# View processes
ps aux                     # all processes
ps aux | grep python       # find python processes
top                        # live process monitor
htop                       # better process monitor (install it!)

# Job control
./long_script.sh &         # run in background
jobs                       # list background jobs
fg %1                      # bring job 1 to foreground
bg %1                      # resume stopped job in background
Ctrl+Z                     # suspend current process
Ctrl+C                     # kill current process

# Kill processes
kill PID                   # graceful kill
kill -9 PID                # force kill
pkill -f "python app.py"   # kill by name pattern
killall node               # kill all processes named "node"

# Run something that survives logout
nohup ./server.sh &        # keeps running after you disconnect
```

### 4.2 System Info

```bash
uname -a                   # kernel info
hostname                   # machine name
uptime                     # how long system has been running
free -h                    # memory usage (RHEL)
vm_stat                    # memory usage (macOS)
lscpu                      # CPU info (RHEL)
sysctl -n hw.ncpu          # CPU count (macOS)
```

### 4.3 Networking

```bash
# Connectivity
ping -c 3 google.com       # test connectivity
curl -I https://example.com # HTTP headers only
curl -s https://api.example.com/data | python3 -m json.tool  # pretty-print JSON

# Ports & connections
ss -tulnp                  # listening ports (RHEL)
lsof -i :8080              # what's using port 8080 (both)
netstat -an | grep LISTEN   # listening ports (macOS)

# Download files
curl -O https://example.com/file.tar.gz     # download file
wget https://example.com/file.tar.gz        # alternative (RHEL)

# Transfer files
scp file.txt user@server:/path/             # copy to remote
scp user@server:/path/file.txt .            # copy from remote
rsync -avz folder/ user@server:/backup/     # sync directory
```

---

## PHASE 5: Text Processing - The Unix Superpower (Week 5-6)

### 5.1 Pipes & Redirection

```bash
# Pipes: output of one command → input of next
cat access.log | grep "404" | wc -l         # count 404 errors

# Redirection
command > output.txt        # write stdout to file (overwrite)
command >> output.txt       # append to file
command 2> errors.txt       # redirect stderr
command &> all.txt          # redirect both stdout and stderr
command 2>&1                # merge stderr into stdout
```

### 5.2 Essential Text Tools

```bash
# sort
sort file.txt               # sort lines alphabetically
sort -n file.txt             # sort numerically
sort -u file.txt             # sort and remove duplicates
sort -t',' -k2 data.csv     # sort CSV by 2nd column

# uniq (needs sorted input)
sort file.txt | uniq -c      # count occurrences
sort file.txt | uniq -d      # show only duplicates

# cut - extract columns
cut -d',' -f1,3 data.csv    # columns 1 and 3 from CSV
cut -d':' -f1 /etc/passwd   # usernames from passwd

# awk - powerful column processing
awk '{print $1, $3}' file.txt           # print columns 1 and 3
awk -F',' '{sum+=$2} END {print sum}' data.csv  # sum column 2
awk '/ERROR/ {print $0}' logfile        # lines matching ERROR
df -h | awk 'NR>1 {print $5, $6}'      # disk usage percentages

# sed - stream editor
sed 's/old/new/g' file.txt              # replace (print to stdout)
sed -i 's/old/new/g' file.txt           # replace in place (RHEL)
sed -i '' 's/old/new/g' file.txt        # replace in place (macOS)
sed -n '10,20p' file.txt                # print lines 10-20
sed '/^$/d' file.txt                    # remove blank lines

# xargs - build commands from input
find . -name "*.tmp" | xargs rm         # delete found files
cat urls.txt | xargs -I{} curl -s {}    # curl each URL
```

### 5.3 Real-World One-Liners

```bash
# Top 10 largest files in current directory tree
find . -type f -exec du -h {} + | sort -rh | head -10

# Count lines of code by language
find . -name "*.py" | xargs wc -l | sort -n | tail -5

# Show which IPs hit your server most
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# Watch a file for changes
watch -n 2 'ls -la output/'

# Monitor a log file with highlighting
tail -f app.log | grep --color=always -E 'ERROR|WARNING|$'

# Find and replace across multiple files
find . -name "*.py" -exec sed -i 's/old_func/new_func/g' {} +

# Quick HTTP server (serve current directory)
python3 -m http.server 8000

# Generate a random password
openssl rand -base64 20
```

---

## PHASE 6: Git from Terminal (Week 6-7)

```bash
# Daily workflow
git status                  # what's changed?
git diff                    # see unstaged changes
git diff --staged           # see staged changes
git add -p                  # stage changes interactively (hunk by hunk)
git commit -m "message"     # commit
git log --oneline -20       # recent commits
git log --oneline --graph   # visual branch graph

# Branching
git branch                  # list branches
git checkout -b feature     # create & switch to branch
git switch main             # switch branch (modern)
git merge feature           # merge branch
git rebase main             # rebase onto main

# Exploring history
git log --oneline --all --graph   # full visual history
git show abc1234                  # show a specific commit
git blame file.py                 # who changed each line?
git log -p -- file.py             # history of one file

# Stashing (save work temporarily)
git stash                   # stash changes
git stash list              # list stashes
git stash pop               # restore latest stash

# Useful aliases (add to ~/.gitconfig)
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all"
```

---

## PHASE 7: Package & Environment Management (Week 7-8)

### RHEL
```bash
sudo dnf search package     # search
sudo dnf install package    # install
sudo dnf remove package     # remove
sudo dnf update             # update all
dnf list installed          # what's installed
```

### macOS
```bash
# Install Homebrew first: /bin/bash -c "$(curl -fsSL ...)"
brew search package          # search
brew install package         # install
brew uninstall package       # remove
brew update && brew upgrade  # update all
brew list                    # what's installed
brew install --cask app      # install GUI app from terminal!
```

### Python (conda - you already have it)
```bash
conda create -n myenv python=3.11   # new environment
conda activate myenv                 # activate
conda install numpy pandas           # install packages
conda list                           # what's installed
conda env list                       # list all environments
pip install package                  # pip also works inside conda
```

---

## PHASE 8: Advanced Workflows (Week 8+)

### 8.1 SSH Mastery

```bash
# SSH config (~/.ssh/config) - stop typing long commands
# Add this to ~/.ssh/config:
#   Host myserver
#       HostName 192.168.1.100
#       User rgudishala
#       IdentityFile ~/.ssh/id_rsa

ssh myserver               # now just this!
ssh -L 8080:localhost:80 myserver  # port forwarding (access remote :80 at local :8080)
ssh -D 1080 myserver               # SOCKS proxy through server
```

### 8.2 Archiving & Compression

```bash
tar czf archive.tar.gz folder/     # compress
tar xzf archive.tar.gz             # extract
tar tzf archive.tar.gz             # list contents
zip -r archive.zip folder/         # zip
unzip archive.zip                  # unzip
```

### 8.3 Cron Jobs (scheduled tasks)

```bash
crontab -e                 # edit your cron jobs
crontab -l                 # list your cron jobs

# Format: min hour day month weekday command
# Examples:
# 0 9 * * * /home/user/backup.sh          # daily at 9am
# */5 * * * * /home/user/check_health.sh   # every 5 minutes
# 0 0 * * 0 /home/user/weekly_cleanup.sh   # every Sunday midnight
```

### 8.4 Terminal-Based Replacements for GUI Apps

| GUI App          | Terminal Alternative              | Install                    |
|-----------------|----------------------------------|----------------------------|
| File Manager    | `ranger` or `lf`                 | `dnf/brew install ranger`  |
| System Monitor  | `htop` or `btop`                 | `dnf/brew install htop`    |
| Disk Usage      | `ncdu`                           | `dnf/brew install ncdu`    |
| JSON viewer     | `jq`                             | `dnf/brew install jq`      |
| API testing     | `curl` / `httpie`                | `dnf/brew install httpie`  |
| Markdown viewer | `glow`                           | `brew install glow`        |
| PDF viewer      | `less file.pdf` or `pdftotext`   | built-in                   |
| Image viewer    | `chafa` or `timg`                | `brew install chafa`       |
| Music player    | `cmus`                           | `dnf/brew install cmus`    |
| Calculator      | `bc` or `python3`                | built-in                   |
| Notes           | vim + markdown files             | built-in                   |
| Web browsing    | `w3m` or `lynx`                  | `dnf/brew install w3m`     |
| Spreadsheet     | `sc-im`                          | `brew install sc-im`       |

---

## Daily Practice Challenges

### Week 1-2: Basics
- [ ] Navigate your entire home directory using only `cd`, `ls`, `tree`
- [ ] Find the 5 largest files on your system
- [ ] Search all `.py` files for a specific function name
- [ ] Create a nested directory structure and populate it with files

### Week 3-4: Vim + tmux
- [ ] Complete `vimtutor` (do it twice)
- [ ] Edit 3 different files using only vim for a full day
- [ ] Set up a tmux session with 3 windows and split panes
- [ ] SSH into a server, start tmux, detach, reattach

### Week 5-6: Text Processing
- [ ] Parse a CSV file using only `awk`, `cut`, and `sort`
- [ ] Write a pipeline that counts word frequency in a text file
- [ ] Use `sed` to batch-rename patterns across 10+ files
- [ ] Process a log file to extract error summaries

### Week 7-8: Full Workflow
- [ ] Do an entire git workflow (branch, edit, commit, merge) without GUI
- [ ] Set up a dev environment (clone, install deps, run) purely in terminal
- [ ] Write and schedule a cron job
- [ ] Spend a full workday without opening any GUI except the terminal

---

## Quick Reference Card

```
NAVIGATION          EDITING             SEARCH
cd dir              vim file            grep -rn pattern .
cd -                :w :q :wq           find . -name "*.py"
pushd/popd          dd yy p             rg pattern

PROCESSES           NETWORKING          TEXT PROCESSING
ps aux              curl -s URL         | pipe
kill PID            ssh user@host       sort | uniq -c
htop                scp file host:      awk '{print $1}'
Ctrl+Z, bg, fg      ss -tulnp          sed 's/a/b/g'

TMUX (prefix=Ctrl+a after our config)
new session         Ctrl+a c (window)   Ctrl+a | (vsplit)
detach: Ctrl+a d    Ctrl+a n/p          Ctrl+a - (hsplit)
attach: tmux a      Ctrl+a z (zoom)     Ctrl+a [ (scroll)
```

---

*Remember: GUI independence isn't about avoiding GUIs forever—it's about
having the CHOICE. When your only tool is a terminal (remote servers,
containers, SSH), you'll be fully capable.*
