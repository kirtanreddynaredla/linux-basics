# Day 4 - Finding Files and Archives

**Time:** 45-60 minutes

## Goal
Locate files anywhere on the system by name, size, owner or age, and pack/unpack archives (`.tar.gz`, `.zip`).

🔐 **Why this matters for security:** "Find the file that changed in the last hour", "find everything owned by this user", and "find files that anyone can write to" are classic incident-response and hardening questions. Evidence and malware also usually arrive compressed.

> We continue in `~/lab`. Create some sample files first:
> ```bash
> cd ~/lab
> mkdir -p findme/docs findme/logs
> echo "secret plan" > findme/docs/plan.txt
> echo "meeting notes" > findme/docs/notes.txt
> echo "error: disk full" > findme/logs/app.log
> seq 1 20000 > findme/logs/big.log
> touch findme/.hidden_config
> ```

---

## 1. `find` - the search power tool

Pattern: `find <where> <conditions>`

### By name
```bash
find ~/lab -name "plan.txt"
```
Expected output:
```
/home/student/lab/findme/docs/plan.txt
```

Wildcards (put them in quotes!):
```bash
find ~/lab/findme -name "*.txt"
```
```
/home/student/lab/findme/docs/plan.txt
/home/student/lab/findme/docs/notes.txt
```
Case-insensitive: `-iname "PLAN.TXT"`.

### By type
```bash
find ~/lab/findme -type f      # files only
find ~/lab/findme -type d      # directories only
```
```
/home/student/lab/findme
/home/student/lab/findme/docs
/home/student/lab/findme/logs
```

### Hidden files
```bash
find ~/lab/findme -name ".*" -type f
```
```
/home/student/lab/findme/.hidden_config
```

### By size
```bash
find ~/lab/findme -size +50k
```
```
/home/student/lab/findme/logs/big.log
```
`+50k` = bigger than 50 KB; `-1M` = smaller than 1 MB; `+100M` = bigger than 100 MB.

### By time
```bash
find ~/lab -mmin -10            # modified in the last 10 minutes
find ~/lab -mtime -1            # modified in the last 24 hours
find ~/lab -mtime +30           # modified more than 30 days ago
```
Your new files will appear in the first two.

### By owner
```bash
find ~/lab -user $(whoami) | head -n 5
```

### Run a command on each result
```bash
find ~/lab/findme -name "*.log" -exec ls -l {} \;
```
```
-rw-rw-r-- 1 student student     16 Dec 25 11:00 /home/student/lab/findme/logs/app.log
-rw-rw-r-- 1 student student 108894 Dec 25 11:00 /home/student/lab/findme/logs/big.log
```
`{}` stands for each file found; `\;` ends the command.

### Searching the whole system (hide permission errors)
```bash
find / -name "passwd" 2>/dev/null
```
```
/etc/passwd
/etc/pam.d/passwd
/usr/bin/passwd
...
```
Without `2>/dev/null` you would get a flood of "Permission denied" messages.

## 2. `grep -r` - search *inside* files

```bash
grep -r "secret" ~/lab/findme
```
```
/home/student/lab/findme/docs/plan.txt:secret plan
```
Useful flags: `-i` ignore case, `-l` list only the file names, `-n` line numbers.

🔐 This is how you hunt for leaked passwords or API keys in a folder of source code.

## 3. Finding commands - `which`, `whereis`, `locate`

```bash
which ls
```
```
/usr/bin/ls
```
```bash
whereis nmap
```
```
nmap: /usr/bin/nmap /usr/share/nmap /usr/share/man/man1/nmap.1.gz
```
`locate` searches a pre-built index (very fast):
```bash
sudo apt install -y plocate
sudo updatedb
locate plan.txt
```
🧩 **RHEL/Fedora:** `sudo dnf install -y plocate` (same commands afterwards).

## 4. Archives and compression

| Word | Meaning |
|---|---|
| **Archive** | many files packed into one (`.tar`) |
| **Compression** | making it smaller (`.gz`, `.zip`) |

### `tar` - the standard

| Letter | Meaning |
|---|---|
| `c` | **c**reate |
| `x` | e**x**tract |
| `t` | **t**able of contents (list) |
| `v` | **v**erbose (show progress) |
| `z` | gzip compression |
| `f` | **f**ile name follows (always last!) |

Create a compressed archive:
```bash
cd ~/lab
tar -czvf findme_backup.tar.gz findme
```
Expected output:
```
findme/
findme/logs/
findme/logs/app.log
findme/logs/big.log
findme/docs/
findme/docs/plan.txt
findme/docs/notes.txt
findme/.hidden_config
```
List what is inside without extracting:
```bash
tar -tzvf findme_backup.tar.gz
```
Extract into another folder:
```bash
mkdir restore
tar -xzvf findme_backup.tar.gz -C restore
ls -a restore/findme
```
```
.  ..  .hidden_config  docs  logs
```

Compare sizes:
```bash
ls -lh findme_backup.tar.gz
du -sh findme
```
```
-rw-rw-r-- 1 student student 33K Dec 25 11:05 findme_backup.tar.gz
152K	findme
```
(`du -sh` = **d**isk **u**sage, **s**ummary, **h**uman-readable.)

### `zip` / `unzip` (compatible with Windows)
```bash
zip -r findme.zip findme
unzip -l findme.zip
unzip findme.zip -d unzipped
```
Expected (first command):
```
  adding: findme/ (stored 0%)
  adding: findme/logs/ (stored 0%)
  adding: findme/logs/app.log (stored 0%)
  adding: findme/logs/big.log (deflated 63%)
  ...
```

### Single file compression
```bash
gzip numbers.txt 2>/dev/null; ls numbers.txt.gz 2>/dev/null
gunzip numbers.txt.gz 2>/dev/null
```
(Only works if `numbers.txt` still exists from Day 2. Skip if not.)

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `find DIR -name "*.txt"` | find by name |
| `find DIR -type f` / `-type d` | files / folders |
| `find DIR -size +10M` | bigger than 10 MB |
| `find DIR -mtime -1` | modified in the last day |
| `find DIR -user NAME` | owned by user |
| `find DIR ... -exec CMD {} \;` | run command on each result |
| `grep -r "word" DIR` | search inside files |
| `which CMD` `whereis CMD` | where is a command |
| `tar -czvf x.tar.gz DIR` | create archive |
| `tar -xzvf x.tar.gz -C DEST` | extract archive |
| `tar -tzvf x.tar.gz` | list archive |
| `zip -r x.zip DIR` / `unzip x.zip` | zip / unzip |

---

## ✅ Practice Challenge
1. Find all files in `~/lab` ending in `.log` and print their sizes with `ls -l`.
2. Find every file in `~/lab` modified in the last 60 minutes.
3. Search all of `~/lab` for the word `error` (case-insensitive) and list only the file names.
4. Archive `~/lab/findme` into `evidence.tar.gz`, then print its table of contents.

<details><summary>Answers</summary>

```bash
find ~/lab -name "*.log" -exec ls -l {} \;
find ~/lab -type f -mmin -60
grep -ril "error" ~/lab
tar -czvf evidence.tar.gz -C ~/lab findme && tar -tzvf evidence.tar.gz
```
</details>

## ❓ Quick Quiz
1. What does `2>/dev/null` do when added to a `find /` command?
2. Which tar letter creates an archive? Which extracts?
3. Why quote `"*.txt"` in `find -name "*.txt"`?
4. What is the difference between `find` and `grep -r`?

<details><summary>Answers</summary>

1. Hides "Permission denied" error messages.
2. `c` creates, `x` extracts.
3. So the shell doesn't expand the `*` itself; `find` must receive the pattern.
4. `find` searches by file *properties* (name, size, time); `grep -r` searches the *text inside* files.
</details>

⬅️ [Day 3](day-03-pipes-redirection-and-text-processing.md) | ➡️ [Day 5 - Users, Groups and sudo](day-05-users-groups-and-sudo.md)
