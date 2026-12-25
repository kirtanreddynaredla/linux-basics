# Day 14 - Bash Scripting Basics

**Time:** 60-75 minutes

## Goal
Write small **bash scripts** that automate security tasks: checking ports, spotting brute-force IPs and detecting changed files.

🔐 **Why this matters for security:** Defenders automate repetitive checks, and attackers automate attacks. A security professional who can script can scan thousands of files or log lines in seconds. Today's three scripts are tiny versions of real security tools.

---

## 1. Your first script

```bash
cd ~/lab
nano hello.sh
```
Type (or paste) this:
```bash
#!/bin/bash
# My first script
echo "Hello, $(whoami)!"
echo "Today is $(date +%A)."
echo "This machine is called $(hostname)."
```
Save (**Ctrl + O**, Enter, **Ctrl + X**), make it executable and run it:
```bash
chmod +x hello.sh
./hello.sh
```
Expected output:
```
Hello, student!
Today is Friday.
This machine is called ubuntu-lab.
```
**Explanation:**
* `#!/bin/bash` (the "shebang") tells Linux which program runs the script.
* `#` starts a comment.
* `$(command)` inserts the output of a command.
* `./hello.sh`: the `./` means "the one in this folder".

> **Tip:** To create a file fast from the terminal, use `cat > file << 'EOF'` ... `EOF` (as in the copy-paste blocks below).

## 2. Variables and arguments

```bash
cat > greet.sh << 'EOF'
#!/bin/bash
NAME="$1"                 # first argument
COURSE="AP Cybersecurity"
echo "Welcome to $COURSE, $NAME!"
echo "You gave me $# argument(s)."
EOF
chmod +x greet.sh
./greet.sh Alex
```
```
Welcome to AP Cybersecurity, Alex!
You gave me 1 argument(s).
```

| Variable | Meaning |
|---|---|
| `$1` `$2` ... | first, second ... argument |
| `$#` | number of arguments |
| `$0` | script name |
| `$@` | all arguments |
| `$?` | exit code of the last command (`0` = success) |
| `$USER`, `$HOME`, `$PWD` | built-in environment variables |

Rules: **no spaces** around `=` (`NAME="x"`, not `NAME = "x"`), and **quote** your variables (`"$NAME"`).

Exit codes:
```bash
ls /etc > /dev/null; echo "exit code: $?"
ls /nonexistent 2> /dev/null; echo "exit code: $?"
```
```
exit code: 0
exit code: 2
```

## 3. Reading input
```bash
cat > ask.sh << 'EOF'
#!/bin/bash
read -p "What is your name? " NAME
read -s -p "Enter a password: " PASS
echo
echo "Hi $NAME, your password has ${#PASS} characters."
EOF
chmod +x ask.sh
./ask.sh
```
```
What is your name? Alex
Enter a password:
Hi Alex, your password has 10 characters.
```
(`-s` hides what you type.)

## 4. Decisions - `if`

```bash
cat > checkfile.sh << 'EOF'
#!/bin/bash
FILE="$1"
if [ -z "$FILE" ]; then
    echo "Usage: $0 <file>"
    exit 1
fi
if [ -e "$FILE" ]; then
    echo "$FILE exists."
    if [ -r "$FILE" ]; then echo " - you can read it"; fi
    if [ -w "$FILE" ]; then echo " - you can write it"; fi
    if [ -x "$FILE" ]; then echo " - you can execute it"; fi
else
    echo "$FILE does not exist."
fi
EOF
chmod +x checkfile.sh
./checkfile.sh /etc/passwd
./checkfile.sh /etc/shadow
./checkfile.sh nothing_here
```
Expected output:
```
/etc/passwd exists.
 - you can read it
/etc/shadow exists.
nothing_here does not exist.
```

Common tests (inside `[ ... ]`, with spaces inside the brackets!):

| Test | True when |
|---|---|
| `-e f` / `-f f` / `-d f` | exists / is a file / is a directory |
| `-r f` `-w f` `-x f` | readable / writable / executable |
| `-z "$s"` / `-n "$s"` | string is empty / not empty |
| `"$a" = "$b"` | strings equal |
| `$n -eq 5`, `-ne`, `-gt`, `-lt`, `-ge`, `-le` | number comparisons |

## 5. Loops

### `for`
```bash
for fruit in apple banana cherry; do
    echo "I like $fruit"
done
```
```
I like apple
I like banana
I like cherry
```
```bash
for i in $(seq 1 5); do echo "Attempt $i"; done
```

### `while`
```bash
COUNT=1
while [ $COUNT -le 3 ]; do
    echo "Round $COUNT"
    COUNT=$((COUNT + 1))
done
```
```
Round 1
Round 2
Round 3
```
Read a file line by line:
```bash
while read -r LINE; do echo "Line: $LINE"; done < ~/lab/todo.txt 2>/dev/null || echo "(create a file first)"
```

---

# Security Script 1: Local Port Checker

Checks whether common ports are open **on your own machine**. (A tiny cousin of nmap.)

```bash
cat > portcheck.sh << 'EOF'
#!/bin/bash
# Checks a list of TCP ports on a host (default: localhost, YOUR OWN machine only!)
HOST="${1:-127.0.0.1}"
PORTS="22 80 443 3306 8080"

echo "Checking $HOST ..."
for PORT in $PORTS; do
    if (echo > /dev/tcp/"$HOST"/"$PORT") 2>/dev/null; then
        echo "  Port $PORT is OPEN"
    else
        echo "  Port $PORT is closed"
    fi
done
EOF
chmod +x portcheck.sh
./portcheck.sh
```
Expected output (depends on your machine):
```
Checking 127.0.0.1 ...
  Port 22 is OPEN
  Port 80 is closed
  Port 443 is closed
  Port 3306 is closed
  Port 8080 is closed
```
Test it: start `python3 -m http.server 8080` in another terminal and run again. Port 8080 flips to OPEN.
**How it works:** bash can open a network connection through the special path `/dev/tcp/HOST/PORT`. If the connection succeeds, the port is open. `${1:-127.0.0.1}` means "first argument, or `127.0.0.1` if none given".

⚠️ Only run it against machines you own.

---

# Security Script 2: Brute-Force Detector

Reads a log and reports any IP address with too many failed logins (same logic as Day 10, now reusable).

```bash
cat > failed_logins.sh << 'EOF'
#!/bin/bash
# Usage: ./failed_logins.sh <logfile> [threshold]
LOGFILE="$1"
THRESHOLD="${2:-3}"

if [ -z "$LOGFILE" ] || [ ! -f "$LOGFILE" ]; then
    echo "Usage: $0 <logfile> [threshold]"
    exit 1
fi

echo "IPs with at least $THRESHOLD failed logins in $LOGFILE:"
FOUND=0
while read -r COUNT IP; do
    if [ "$COUNT" -ge "$THRESHOLD" ]; then
        echo "  $IP  ->  $COUNT failures"
        FOUND=1
    fi
done < <(grep "Failed password" "$LOGFILE" \
          | grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' \
          | sort | uniq -c | sort -nr)

if [ "$FOUND" -eq 0 ]; then
    echo "  (none)"
fi
EOF
chmod +x failed_logins.sh
./failed_logins.sh sample_auth.log
./failed_logins.sh sample_auth.log 2
./failed_logins.sh
```
Expected output:
```
IPs with at least 3 failed logins in sample_auth.log:
  203.0.113.5  ->  5 failures
IPs with at least 2 failed logins in sample_auth.log:
  203.0.113.5  ->  5 failures
  198.51.100.23  ->  2 failures
  192.0.2.77  ->  2 failures
Usage: ./failed_logins.sh <logfile> [threshold]
```
Run it against the real system log too (this needs sudo; it may find nothing, which is fine):
```bash
sudo ./failed_logins.sh /var/log/auth.log
```
🧩 **RHEL/Fedora:** use `/var/log/secure`.

---

# Security Script 3: File Integrity Monitor

Records a "known good" fingerprint (SHA-256, Day 12) of every file in a folder, then alerts you if anything changes: the idea behind real tools like **AIDE** and **Tripwire**.

```bash
cat > integrity.sh << 'EOF'
#!/bin/bash
# Usage: ./integrity.sh init|check <folder>
MODE="$1"
DIR="$2"
BASELINE="$HOME/lab/baseline.sha256"

if [ -z "$MODE" ] || [ ! -d "$DIR" ]; then
    echo "Usage: $0 init|check <folder>"
    exit 1
fi

case "$MODE" in
    init)
        find "$DIR" -type f -exec sha256sum {} \; > "$BASELINE"
        echo "Baseline saved for $(wc -l < "$BASELINE") file(s) -> $BASELINE"
        ;;
    check)
        if sha256sum -c --quiet "$BASELINE"; then
            echo "OK: no changes detected."
        else
            echo "ALERT: files were modified, deleted or are unreadable!"
            exit 2
        fi
        ;;
    *)
        echo "Unknown mode '$MODE' (use init or check)"
        exit 1
        ;;
esac
EOF
chmod +x integrity.sh
```
Test it:
```bash
mkdir -p ~/lab/watch
echo "config=safe" > ~/lab/watch/app.conf
echo "data" > ~/lab/watch/data.txt
./integrity.sh init ~/lab/watch
./integrity.sh check ~/lab/watch
```
```
Baseline saved for 2 file(s) -> /home/student/lab/baseline.sha256
OK: no changes detected.
```
Now play the attacker:
```bash
echo "config=HACKED" > ~/lab/watch/app.conf
./integrity.sh check ~/lab/watch
```
```
/home/student/lab/watch/app.conf: FAILED
sha256sum: WARNING: 1 computed checksum did NOT match
ALERT: files were modified, deleted or are unreadable!
```
You detected tampering with one changed byte. 🎉

Bonus: run it automatically every minute with cron (Day 7) and write alerts to a log:
```bash
(crontab -l 2>/dev/null; echo "* * * * * $HOME/lab/integrity.sh check $HOME/lab/watch >> $HOME/lab/integrity.log 2>&1") | crontab -
```
Look at `~/lab/integrity.log` after a few minutes, then remove the job with `crontab -r`.

---

## Debugging tips
* `bash -n script.sh` checks syntax without running.
* `bash -x script.sh` prints every command as it runs (great for finding bugs).
* **`bad interpreter: ^M`** or strange errors? The file has Windows line endings. Fix with `sed -i 's/\r$//' script.sh`.
* `Permission denied` → forgot `chmod +x`.
* `command not found` for your own script → use `./script.sh`.
* Use **ShellCheck** (`sudo apt install -y shellcheck`, then `shellcheck script.sh`) to catch mistakes. 🧩 RHEL/Fedora: `sudo dnf install -y ShellCheck`.

---

## Cheat box for today

| Item | Syntax |
|---|---|
| Shebang | `#!/bin/bash` |
| Variable | `NAME="value"` → `"$NAME"` |
| Command output | `X=$(command)` |
| Argument | `$1`, `$2`, `$#` |
| Default value | `${1:-default}` |
| If | `if [ cond ]; then ... elif ...; else ...; fi` |
| For | `for x in a b c; do ... done` |
| While | `while [ cond ]; do ... done` |
| Math | `$((a + b))` |
| Exit | `exit 0` ok / `exit 1` error |
| Run | `chmod +x s.sh && ./s.sh` |

---

## ✅ Practice Challenge
1. Write `whoisroot.sh` that prints **WARNING** if any account other than `root` has UID 0, otherwise prints **OK**. (Hint: Day 5, `awk -F: '$3==0 {print $1}' /etc/passwd`.)
2. Write `backup.sh` that takes a folder name and creates `backup_YYYY-MM-DD.tar.gz` of it. (Hint: `$(date +%F)`.)
3. Modify `portcheck.sh` so that the ports list can be passed as additional arguments.

<details><summary>Answers</summary>

```bash
cat > whoisroot.sh << 'EOF'
#!/bin/bash
EXTRA=$(awk -F: '$3==0 && $1!="root" {print $1}' /etc/passwd)
if [ -n "$EXTRA" ]; then echo "WARNING: extra UID 0 account(s): $EXTRA"; else echo "OK"; fi
EOF

cat > backup.sh << 'EOF'
#!/bin/bash
[ -d "$1" ] || { echo "Usage: $0 <folder>"; exit 1; }
tar -czf "backup_$(date +%F).tar.gz" "$1" && echo "Created backup_$(date +%F).tar.gz"
EOF

# portcheck.sh: replace the PORTS line with
# HOST="${1:-127.0.0.1}"; shift; PORTS="${*:-22 80 443}"
```
</details>

## ❓ Quick Quiz
1. What does `chmod +x` do for a script?
2. What does `$?` contain?
3. Why is the file integrity monitor useful against malware?
4. What does `${1:-default}` do?

<details><summary>Answers</summary>

1. Makes it executable so you can run it with `./script.sh`.
2. The exit code of the last command (0 means success).
3. Malware often modifies or replaces system files; a changed hash reveals that.
4. Uses the first argument, or `default` if none was given.
</details>

⬅️ [Day 13](day-13-ssh-and-firewalls.md) | ➡️ [Day 15 - Capstone Security Audit](day-15-capstone-security-audit.md)
