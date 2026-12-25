# Day 3 - Pipes, Redirection and Text Processing

**Time:** 60 minutes

## Goal
Search inside files and combine small commands into powerful "pipelines". This is the **#1 skill for reading logs** and finding attacks.

🔐 **Why this matters for security:** A server can produce millions of log lines. Nobody reads them by hand. Analysts use `grep`, `sort`, `uniq` and `awk` to find the few lines that matter, like repeated failed logins.

---

## 1. Create a sample log file (keep this - we reuse it on Days 10 and 14!)

Copy and paste the **whole block** below at once. It writes a pretend SSH log to a file.

```bash
mkdir -p ~/lab && cd ~/lab
cat > sample_auth.log << 'EOF'
Dec 25 10:01:12 server sshd[1001]: Failed password for root from 203.0.113.5 port 40022 ssh2
Dec 25 10:01:15 server sshd[1001]: Failed password for root from 203.0.113.5 port 40024 ssh2
Dec 25 10:01:18 server sshd[1001]: Failed password for root from 203.0.113.5 port 40026 ssh2
Dec 25 10:02:03 server sshd[1005]: Failed password for admin from 198.51.100.23 port 51000 ssh2
Dec 25 10:02:07 server sshd[1005]: Failed password for admin from 198.51.100.23 port 51002 ssh2
Dec 25 10:05:44 server sshd[1010]: Accepted password for student from 192.168.1.20 port 52211 ssh2
Dec 25 10:06:10 server sudo: student : TTY=pts/0 ; PWD=/home/student ; USER=root ; COMMAND=/usr/bin/apt update
Dec 25 10:07:31 server sshd[1020]: Failed password for root from 203.0.113.5 port 40100 ssh2
Dec 25 10:08:02 server sshd[1022]: Failed password for test from 192.0.2.77 port 33000 ssh2
Dec 25 10:09:15 server sshd[1025]: Accepted password for student from 192.168.1.20 port 52300 ssh2
Dec 25 10:10:00 server sshd[1030]: Failed password for root from 203.0.113.5 port 40200 ssh2
Dec 25 10:11:45 server sshd[1033]: Failed password for root from 192.0.2.77 port 33010 ssh2
EOF
wc -l sample_auth.log
```
Expected output:
```
12 sample_auth.log
```
(The IP addresses are from ranges reserved for documentation, so they are not real machines.)

---

## 2. `grep` - search for text

```bash
grep "Failed" sample_auth.log
```
Expected output (9 lines):
```
Dec 25 10:01:12 server sshd[1001]: Failed password for root from 203.0.113.5 port 40022 ssh2
Dec 25 10:01:15 server sshd[1001]: Failed password for root from 203.0.113.5 port 40024 ssh2
Dec 25 10:01:18 server sshd[1001]: Failed password for root from 203.0.113.5 port 40026 ssh2
Dec 25 10:02:03 server sshd[1005]: Failed password for admin from 198.51.100.23 port 51000 ssh2
...
```
**Explanation:** `grep` prints every line containing the word. (Think "global regular expression print".)

Handy `grep` options:

| Command | Meaning | Output on our file |
|---|---|---|
| `grep -c "Failed" f` | **c**ount matching lines | `9` |
| `grep -i "failed" f` | **i**gnore upper/lower case | same 9 lines |
| `grep -n "Accepted" f` | show line **n**umbers | `6:Dec 25 10:05:44 ...` and `10:Dec 25 10:09:15 ...` |
| `grep -v "Failed" f` | in**v**ert: lines that do **not** match | 3 lines |
| `grep "root" f` | lines about the root user | 6 lines |
| `grep -r "text" folder/` | search **r**ecursively in all files | — |

Try:
```bash
grep -c "Failed" sample_auth.log
grep -n "Accepted" sample_auth.log
```
```
9
6:Dec 25 10:05:44 server sshd[1010]: Accepted password for student from 192.168.1.20 port 52211 ssh2
10:Dec 25 10:09:15 server sshd[1025]: Accepted password for student from 192.168.1.20 port 52300 ssh2
```

## 3. The pipe `|` - connect commands

The pipe sends the **output of one command into the input of the next**. Like an assembly line.

```bash
grep "Failed" sample_auth.log | wc -l
```
```
9
```
**Explanation:** `grep` finds the failed lines → `wc -l` counts them.

```bash
cat sample_auth.log | head -n 3
```
Shows the first 3 lines (same as `head -n 3 sample_auth.log`).

## 4. Redirection - send output to files

| Symbol | Meaning |
|---|---|
| `>` | write output to a file (overwrite) |
| `>>` | append output to a file |
| `<` | read input from a file |
| `2>` | send **error messages** to a file |
| `2>/dev/null` | throw away error messages |

```bash
grep "Failed" sample_auth.log > failed_only.txt
wc -l failed_only.txt
```
```
9 failed_only.txt
```

Error redirection example:
```bash
ls /root 2>/dev/null
echo "Nothing printed above because the error was hidden"
```
(`/root` is off-limits to normal users; without `2>/dev/null` you would see `ls: cannot open directory '/root': Permission denied`.)

## 5. More text tools

### `cut` - pick columns
```bash
cut -d' ' -f1,2,3 sample_auth.log | head -n 3
```
```
Dec 25 10:01:12
Dec 25 10:01:15
Dec 25 10:01:18
```
`-d' '` = delimiter is a space; `-f1,2,3` = fields 1, 2 and 3.

### `sort` and `uniq` - order and count
```bash
echo -e "banana\napple\nbanana\ncherry\napple\nbanana" | sort | uniq -c
```
```
      2 apple
      3 banana
      1 cherry
```
* `sort` puts lines in order. **`uniq` only works on sorted input**, so always `sort` first.
* `uniq -c` counts duplicates.
* `sort -n` sorts numerically; `sort -r` reverses (biggest first).

### `awk` - a mini programming language for columns
`awk '{print $11}'` prints the **11th word** of every line.

```bash
grep "Failed" sample_auth.log | awk '{print $11}'
```
```
203.0.113.5
203.0.113.5
203.0.113.5
198.51.100.23
198.51.100.23
203.0.113.5
192.0.2.77
203.0.113.5
192.0.2.77
```

### `tr` - change characters
```bash
echo "hello world" | tr 'a-z' 'A-Z'
```
```
HELLO WORLD
```

---

## 6. 🌟 Your first real detection: who is attacking us?

Put it all together: *Which IP addresses failed to log in the most?*

```bash
grep "Failed" sample_auth.log | awk '{print $11}' | sort | uniq -c | sort -nr
```
Expected output:
```
      5 203.0.113.5
      2 198.51.100.23
      2 192.0.2.77
```
**Step by step:**
1. `grep "Failed" ...` → keep only failed-login lines.
2. `awk '{print $11}'` → keep only the IP address column.
3. `sort` → group identical IPs together.
4. `uniq -c` → count each IP.
5. `sort -nr` → highest count first.

Conclusion: `203.0.113.5` tried **5 times**, mostly against `root`. That looks like a **brute-force attack**.

Which usernames were targeted?
```bash
grep "Failed" sample_auth.log | awk '{print $9}' | sort | uniq -c | sort -nr
```
```
      6 root
      2 admin
      1 test
```

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `grep word file` | find lines containing `word` (`-i` ignore case, `-c` count, `-v` invert, `-n` line numbers, `-r` recursive) |
| `cmd1 \| cmd2` | pipe output of cmd1 into cmd2 |
| `> file` / `>> file` | write / append to file |
| `2>/dev/null` | hide error messages |
| `wc -l` | count lines |
| `sort` / `sort -nr` | sort / sort numbers largest first |
| `uniq -c` | count duplicates (after sort) |
| `cut -d' ' -f1` | pick a column |
| `awk '{print $N}'` | print the Nth word of each line |

---

## ✅ Practice Challenge
Using `sample_auth.log` and pipes only:
1. How many lines contain `Accepted`?
2. Which **usernames** logged in successfully? (Show only the names, no duplicates.)
3. Show only the **line numbers** and text of any line containing `sudo`.
4. Save the list of **unique** attacking IPs (failed logins) into a file `bad_ips.txt`.

<details><summary>Answers</summary>

```bash
grep -c "Accepted" sample_auth.log                          # 2
grep "Accepted" sample_auth.log | awk '{print $9}' | sort | uniq   # student
grep -n "sudo" sample_auth.log                              # 7:Dec 25 10:06:10 server sudo: ...
grep "Failed" sample_auth.log | awk '{print $11}' | sort -u > bad_ips.txt
cat bad_ips.txt
# 192.0.2.77
# 198.51.100.23
# 203.0.113.5
```
(`sort -u` = sort and keep only unique lines.)
</details>

## ❓ Quick Quiz
1. Why must you run `sort` before `uniq`?
2. What does `grep -v` do?
3. What is the difference between `|` and `>`?
4. In the attack above, which IP is the most suspicious and why?

<details><summary>Answers</summary>

1. `uniq` only compares neighbouring lines, so duplicates must be next to each other.
2. Shows lines that do **not** match.
3. `|` sends output to another command; `>` sends it to a file.
4. `203.0.113.5` - most failed attempts, repeated against `root` in a short time.
</details>

⬅️ [Day 2](day-02-working-with-files-and-folders.md) | ➡️ [Day 4 - Finding Files and Archives](day-04-finding-files-and-archives.md)
