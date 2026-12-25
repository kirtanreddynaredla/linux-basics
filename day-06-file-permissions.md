# Day 6 - File Permissions

**Time:** 60 minutes

## Goal
Read and change Linux permissions (`rwx`), understand ownership, and spot dangerous permission settings.

🔐 **Why this matters for security:** Permissions are Linux's **access control**. Misconfigured permissions (for example a password file readable by everyone, or a script that anyone can edit) are among the most common real-world vulnerabilities.

> You will need the `labuser` account again. Create it quickly (set any password):
> ```bash
> sudo adduser labuser
> ```
> (Remove it at the end of the day: `sudo deluser --remove-home labuser`.)

---

## 1. Reading `ls -l`

```bash
cd ~/lab
echo "top secret" > secret.txt
ls -l secret.txt
```
Expected output:
```
-rw-rw-r-- 1 student student 11 Dec 25 11:30 secret.txt
```

Break it down:

```
-  rw-  rw-  r--   1   student  student   11   Dec 25 11:30   secret.txt
│   │    │    │    │      │        │      │         │            │
│   │    │    │    │      │        │      │         │            └ name
│   │    │    │    │      │        │      │         └ last modified
│   │    │    │    │      │        │      └ size in bytes
│   │    │    │    │      │        └ group owner
│   │    │    │    │      └ user (owner)
│   │    │    │    └ number of links
│   │    │    └ OTHERS (everyone else)
│   │    └ GROUP
│   └ USER (owner)
└ file type: - file, d directory, l symbolic link
```

### The three permissions

| Letter | On a **file** | On a **directory** |
|---|---|---|
| `r` read | view contents | list names inside |
| `w` write | change contents | create / delete files inside |
| `x` execute | run it as a program | enter it with `cd` |
| `-` | not allowed | not allowed |

### The numeric (octal) system

Each permission has a value: **r = 4, w = 2, x = 1**. Add them up per group.

| Symbolic | Math | Number |
|---|---|---|
| `rwx` | 4+2+1 | **7** |
| `rw-` | 4+2 | **6** |
| `r-x` | 4+1 | **5** |
| `r--` | 4 | **4** |
| `---` | 0 | **0** |

So `rw-r--r--` = **644**, and `rwxr-xr-x` = **755**.

## 2. Changing permissions - `chmod`

### Numeric way
```bash
chmod 600 secret.txt
ls -l secret.txt
```
```
-rw------- 1 student student 11 Dec 25 11:30 secret.txt
```
Only the owner can read/write. Nobody else can do anything.

Test it with the other user:
```bash
sudo -u labuser cat /home/student/lab/secret.txt
```
Expected output:
```
cat: /home/student/lab/secret.txt: Permission denied
```
> If you see "Permission denied" on the *folder* instead, that's also access control at work. (Ubuntu keeps `/home/student` private from other users.) That's fine. To follow along either way, use a shared place: `sudo -u labuser cat /tmp/...` (see section 5).

Common settings:

| Number | Meaning | Typical use |
|---|---|---|
| `600` | owner read/write | private files, SSH private keys |
| `644` | owner rw, everyone else read | normal documents |
| `700` | owner only, full | private folders, `~/.ssh` |
| `755` | owner full, others read/enter | programs, public folders |
| `777` | **everyone can do everything** | ⚠️ **almost never correct** |

### Symbolic way (add/remove one thing)

`u` = user, `g` = group, `o` = others, `a` = all; `+` add, `-` remove, `=` set.

```bash
chmod g+r secret.txt        # let the group read
chmod o-rwx secret.txt      # remove all access from others
chmod u+x secret.txt        # owner may execute
ls -l secret.txt
```
```
-rwxr----- 1 student student 11 Dec 25 11:30 secret.txt
```

### Making a script runnable
```bash
echo -e '#!/bin/bash\necho "I ran!"' > hello.sh
ls -l hello.sh
./hello.sh
```
```
-rw-rw-r-- 1 student student 30 Dec 25 11:40 hello.sh
bash: ./hello.sh: Permission denied
```
```bash
chmod +x hello.sh
./hello.sh
```
```
I ran!
```

## 3. Changing the owner - `chown` and `chgrp`

Only root can give a file away:
```bash
sudo chown labuser secret.txt
ls -l secret.txt
```
```
-rwxr----- 1 labuser student 11 Dec 25 11:30 secret.txt
```
Change owner **and** group at once:
```bash
sudo chown student:student secret.txt
```
Change only the group:
```bash
sudo chgrp labuser secret.txt
```
Folders and everything inside (`-R` = recursive):
```bash
mkdir -p project
sudo chown -R student:student project
```

## 4. Default permissions - `umask`

New files don't start at 777/666; `umask` subtracts permissions.
```bash
umask
```
```
0002
```
(Typical for Ubuntu desktop; many servers use `0022`.)

With `0002`, new files are `664` and folders `775`. With `0077`, only the owner gets access:
```bash
umask 077
touch private_by_default.txt
ls -l private_by_default.txt
umask 002        # put it back
```
```
-rw------- 1 student student 0 Dec 25 11:50 private_by_default.txt
```

## 5. Shared folder demo

```bash
sudo mkdir -p /tmp/shared
sudo chmod 777 /tmp/shared
echo "visible to everyone" > /tmp/shared/open.txt
echo "only me" > /tmp/shared/mine.txt
chmod 600 /tmp/shared/mine.txt
sudo -u labuser cat /tmp/shared/open.txt
sudo -u labuser cat /tmp/shared/mine.txt
```
Expected output:
```
visible to everyone
cat: /tmp/shared/mine.txt: Permission denied
```
Lesson: permissions on the **file** and on the **folder** both matter.

## 6. Special permissions (important for security!)

### SUID (`s` in the owner's execute spot)
A program with SUID runs with the **owner's** power, even when a normal user runs it.
```bash
ls -l /usr/bin/passwd
```
```
-rwsr-xr-x 1 root root 59976 Nov 24 2024 /usr/bin/passwd
```
The `s` lets you change *your* password (which edits root-owned `/etc/shadow`). But a **vulnerable** SUID program can let an attacker become root, so auditors list them all:

```bash
find / -perm -4000 -type f 2>/dev/null
```
Expected output (a normal list; yours will vary):
```
/usr/bin/passwd
/usr/bin/sudo
/usr/bin/su
/usr/bin/mount
/usr/bin/chfn
/usr/bin/gpasswd
...
```
🔐 **Anything unusual in this list (like `/tmp/something`) is a red flag.**

### Sticky bit (`t`)
On `/tmp`, anyone can create files but **only the owner can delete their own**.
```bash
ls -ld /tmp
```
```
drwxrwxrwt 18 root root 4096 Dec 25 11:55 /tmp
```
The final `t` is the sticky bit.

### SGID (`s` in the group spot)
Files created inside a SGID folder inherit the folder's group. Set with `chmod g+s folder` or the leading digit `2` (e.g. `2775`).

## 7. Find dangerous permissions (a security audit mini-task)

World-writable files (anyone can modify them):
```bash
find /etc -type f -perm -0002 2>/dev/null
```
Expected output: *nothing* (that is good!). Any result is worth investigating.

Files in your home folder readable by everyone:
```bash
find ~ -maxdepth 2 -type f -perm -004 2>/dev/null | head
```

Check the critical files:
```bash
ls -l /etc/passwd /etc/shadow /etc/sudoers
```
```
-rw-r--r-- 1 root root   2850 Dec 25 09:00 /etc/passwd
-rw-r----- 1 root shadow 1450 Dec 25 09:00 /etc/shadow
-r--r----- 1 root root    1800 Dec 25 09:00 /etc/sudoers
```
(`/etc/shadow` is not readable by others, and `sudoers` only by root/group: correct!)
🧩 **RHEL/Fedora:** `/etc/shadow` is typically `----------` (mode `000`); root bypasses permissions anyway.

## 8. Clean up
```bash
sudo rm -rf /tmp/shared
sudo deluser --remove-home labuser
```
🧩 **RHEL/Fedora:** `sudo userdel -r labuser`.

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `ls -l` | show permissions |
| `chmod 644 f` / `chmod u+x f` | change permissions |
| `chown user:group f` | change owner/group |
| `umask` | default permission mask |
| `find / -perm -4000 2>/dev/null` | find SUID files |
| `find DIR -perm -0002` | find world-writable files |
| r=4, w=2, x=1 | octal math |

---

## ✅ Practice Challenge
1. Create `diary.txt` that **only you** can read or write.
2. Create a folder `team` where the group can read and enter but not modify, others have no access (`750`).
3. Make a script `scan.sh` that prints `Scanning...` and make it executable only by you.
4. What does `-rwxr-xr--` equal in numbers?

<details><summary>Answers</summary>

```bash
touch diary.txt && chmod 600 diary.txt
mkdir team && chmod 750 team
printf '#!/bin/bash\necho "Scanning..."\n' > scan.sh && chmod 700 scan.sh && ./scan.sh
```
4. `754`  (rwx=7, r-x=5, r--=4)
</details>

## ❓ Quick Quiz
1. What does permission `x` mean on a directory?
2. Why is `chmod 777` dangerous?
3. What number is `rw-r-----`?
4. What is the sticky bit used for?

<details><summary>Answers</summary>

1. You may enter the directory with `cd` (and access items inside).
2. Anyone on the system can read, modify or run the file.
3. `640`
4. In shared folders like `/tmp`, it stops users from deleting other users' files.
</details>

⬅️ [Day 5](day-05-users-groups-and-sudo.md) | ➡️ [Day 7 - Processes and Services](day-07-processes-and-services.md)
