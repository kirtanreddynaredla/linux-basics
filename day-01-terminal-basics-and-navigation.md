# Day 1 - Terminal Basics and Navigation

**Time:** 45 minutes

## Goal
Move around the Linux filesystem confidently, list what is inside folders, and learn how to get help for any command.

🔐 **Why this matters for security:** Attackers and defenders both live in the filesystem. Knowing *where* things are (logs, configs, user files) is step one of any investigation.

---

## 1. The Linux filesystem map

Linux has **one tree** starting at `/` (called **root directory**, not to be confused with the *root user*). There are no `C:` or `D:` drives.

```
/
├── home/      ← users' personal folders (/home/student)
├── etc/       ← configuration files (very important for security)
├── var/       ← changing data, especially logs (/var/log)
├── tmp/       ← temporary files (anyone can write here)
├── bin/ usr/  ← programs (commands live here)
├── root/      ← the home folder of the root (admin) user
├── dev/       ← devices shown as files (disks, terminals)
├── proc/      ← live information about the system and processes
└── boot/      ← files needed to start the computer
```

---

## 2. Where am I? - `pwd`

```bash
pwd
```
Expected output:
```
/home/student
```
**Explanation:** `pwd` = **p**rint **w**orking **d**irectory. It shows your current folder (your "location").

## 3. What is here? - `ls`

```bash
ls
```
Expected output (a fresh system):
```
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos
```
(In WSL the list may be empty. That's fine.)

Useful options:

```bash
ls -l
```
```
total 32
drwxr-xr-x 2 student student 4096 Dec 25 10:00 Desktop
drwxr-xr-x 2 student student 4096 Dec 25 10:00 Documents
...
```
**Explanation:** `-l` = long format: permissions, owner, group, size (bytes), date, name. We decode this on Day 6.

```bash
ls -a
```
```
.  ..  .bash_history  .bashrc  .profile  Desktop  Documents  ...
```
**Explanation:** `-a` = **a**ll, including **hidden files** (names that begin with a dot `.`). Attackers love hiding things in hidden files!

```bash
ls -la
```
Combines both. Another handy one:
```bash
ls -lh /var/log
```
`-h` = human-readable sizes (K, M, G).

## 4. Change folder - `cd`

```bash
cd /etc
pwd
```
Expected output:
```
/etc
```

More `cd` tricks:

| Command | What it does |
|---|---|
| `cd /var/log` | go to an **absolute path** (starts with `/`) |
| `cd ..` | go **up** one folder |
| `cd ../..` | go up two folders |
| `cd ~` or just `cd` | go to your **home** folder |
| `cd -` | go back to the **previous** folder |
| `cd Documents` | go to a folder **relative** to where you are |

Try it:
```bash
cd /var/log
pwd
cd ..
pwd
cd ~
pwd
cd -
pwd
```
Expected output:
```
/var/log
/var
/home/student
/var
```

**Absolute vs relative paths**
* **Absolute**: starts with `/` and works from anywhere → `/home/student/Documents`
* **Relative**: starts from where you are now → `Documents`

## 5. Looking around the important folders
```bash
ls /
ls /etc | head
ls /var/log
```
Expected output of `ls /`:
```
bin   boot  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
```

## 6. Getting help (the most important skill!)

```bash
ls --help
```
Prints a short summary of the options.

```bash
man ls
```
Opens the **manual page**. Navigation: **↑ ↓** or **Space** to scroll, **/word** to search, **n** for the next match, **q** to quit.

```bash
whatis ls
```
```
ls (1)               - list directory contents
```

```bash
type cd
```
```
cd is a shell builtin
```

## 7. Command history

```bash
history | tail -n 10
```
Expected output (example):
```
  101  pwd
  102  ls -la
  103  cd /etc
  ...
```
* **↑** arrow recalls previous commands.
* **Ctrl + R**, then type part of an old command, to search history.
* `!!` repeats the last command. (`sudo !!` = rerun last command with sudo.)

🔐 History is stored in `~/.bash_history`. Investigators read it to see what a user (or attacker) typed.

## 8. System information

```bash
uname -a
```
```
Linux ubuntu-lab 6.8.0-45-generic #45-Ubuntu SMP PREEMPT_DYNAMIC ... x86_64 x86_64 x86_64 GNU/Linux
```
```bash
uptime
```
```
 10:20:11 up 1:05,  1 user,  load average: 0.10, 0.08, 0.03
```
```bash
df -h
```
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda3        24G  8.5G   14G  39% /
```
`df -h` = how much **d**isk is **f**ree.
```bash
free -h
```
```
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       1.1Gi       1.5Gi        40Mi       1.2Gi       2.5Gi
```
`free -h` = memory usage.

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `pwd` | where am I? |
| `ls`, `ls -l`, `ls -a`, `ls -lah` | list files |
| `cd <folder>` / `cd ..` / `cd ~` / `cd -` | change folder |
| `man <cmd>` / `<cmd> --help` | get help |
| `history` | past commands |
| `clear` | clear screen |
| `uname -a`, `uptime`, `df -h`, `free -h` | system info |

---

## ✅ Practice Challenge
1. Go to `/var/log` and list its files with sizes in human-readable form.
2. Go back to your home folder using a **single** command.
3. Find your hidden files. What is in your home folder that starts with a dot?
4. Use `man` to find out what `ls -S` does. (Hint: search with `/-S`.)

<details><summary>Answers</summary>

```bash
cd /var/log && ls -lh
cd ~
ls -a      # e.g. .bashrc  .profile  .bash_history
man ls     # -S sorts by file size, largest first
```
</details>

## ❓ Quick Quiz
1. What is the difference between `/` and `~`?
2. What does `cd ..` do?
3. How do you see hidden files?
4. Which folder usually contains log files?

<details><summary>Answers</summary>

1. `/` is the top of the whole filesystem; `~` is *your* home folder.
2. Moves up one folder.
3. `ls -a`
4. `/var/log`
</details>

⬅️ [Day 0](day-00-setup-your-linux-lab.md) | ➡️ [Day 2 - Working with Files and Folders](day-02-working-with-files-and-folders.md)
