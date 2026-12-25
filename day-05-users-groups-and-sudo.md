# Day 5 - Users, Groups and sudo

**Time:** 60 minutes

## Goal
Understand how Linux identifies users, how groups work, what `root` is, and how `sudo` grants limited admin power.

🔐 **Why this matters for security:** Access control starts with **who you are** (authentication) and **what you are allowed to do** (authorization). The **principle of least privilege** (give people only the access they need) is a core cybersecurity idea. Attackers try to become `root`; defenders limit who can.

---

## 1. Who am I? Who else is here?

```bash
whoami
```
```
student
```
```bash
id
```
Expected output:
```
uid=1000(student) gid=1000(student) groups=1000(student),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users)
```
**Explanation:**
* `uid` = numeric **user ID** (`root` is always `0`; normal users start at 1000).
* `gid` = primary **group** ID.
* `groups` = every group you belong to. **`sudo`** means you can use admin power.

```bash
groups
```
```
student adm cdrom sudo dip plugdev users
```
```bash
who
```
```
student  tty2         2026-12-25 09:55 (tty2)
```
```bash
w
```
```
 10:30:11 up 1:20,  1 user,  load average: 0.05, 0.03, 0.01
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
student  tty2     tty2             09:55    1:20m  0.05s  0.04s /usr/libexec/gnome-session-binary
```
`who`/`w` show who is logged in right now.

```bash
last -n 5
```
```
student  tty2         tty2             Fri Dec 25 09:55   still logged in
reboot   system boot  6.8.0-45-generic Fri Dec 25 09:54   still running
...
```
`last` shows login history (from `/var/log/wtmp`).

## 2. The root user and `sudo`

* **root** (UID 0) can do **anything**: delete the whole system, read any file. That is dangerous.
* Instead of logging in as root, we use **`sudo`** to run **one command** with root power. It asks for *your* password and writes a log entry.

```bash
whoami
sudo whoami
```
Expected output:
```
student
root
```
Open a root shell (rarely needed; be careful):
```bash
sudo -i
whoami
exit
```
```
root
```
The prompt ends with `#` when you are root.

🧩 **RHEL/Fedora:** administrators are in the group **`wheel`** instead of `sudo`.

⚠️ **Careful:** `sudo` + a typo can destroy a system. Always re-read before pressing Enter.

## 3. Where accounts are stored: `/etc/passwd`

```bash
head -n 5 /etc/passwd
```
Expected output:
```
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
```
Each line has 7 fields separated by `:`

| Field | Example | Meaning |
|---|---|---|
| 1 | `root` | username |
| 2 | `x` | password is stored elsewhere (`/etc/shadow`) |
| 3 | `0` | UID |
| 4 | `0` | primary GID |
| 5 | `root` | description |
| 6 | `/root` | home folder |
| 7 | `/bin/bash` | login shell (`nologin` = cannot log in interactively) |

See only your account:
```bash
grep "^$(whoami):" /etc/passwd
```
```
student:x:1000:1000:Student,,,:/home/student:/bin/bash
```

List only the accounts that **can log in** (have a real shell):
```bash
grep -E "/bin/(bash|sh|zsh)$" /etc/passwd | cut -d: -f1
```
```
root
student
```

🔐 **Red flags to look for:** an unexpected account with UID `0`, or a service account (`www-data`, `daemon`) that has `/bin/bash` as shell.
```bash
awk -F: '$3 == 0 {print $1}' /etc/passwd
```
```
root
```
(Only `root` should have UID 0.)

## 4. Where passwords are stored: `/etc/shadow`

Normal users cannot read it:
```bash
cat /etc/shadow
```
```
cat: /etc/shadow: Permission denied
```
With sudo:
```bash
sudo head -n 3 /etc/shadow
```
Example output:
```
root:*:19800:0:99999:7:::
daemon:*:19800:0:99999:7:::
student:$y$j9T$Qk2pD...long-random-looking-text...:19800:0:99999:7:::
```
**Explanation:**
* `*` or `!` = no password login possible for that account.
* `$y$...` = a **salted hash** of the password (yescrypt on Ubuntu 22.04+; `$6$` means SHA-512 on older/RHEL). The real password is **never** stored. Day 12 explains hashing.

🔐 Attackers who steal `/etc/shadow` try to crack the hashes offline; that's why it is locked down and why strong passwords matter.

## 5. Creating and managing users (lab safe: we'll delete them after)

```bash
sudo adduser labuser
```
It asks questions. Enter a password; press **Enter** to skip the other prompts (name, phone ...) and `Y` at the end.
```
Adding user `labuser' ...
Adding new group `labuser' (1001) ...
Adding new user `labuser' (1001) with group `labuser' ...
Creating home directory `/home/labuser' ...
New password:
Retype new password:
passwd: password updated successfully
...
Is the information correct? [Y/n] y
```
🧩 **RHEL/Fedora:** `sudo useradd -m labuser` then `sudo passwd labuser`.

Check it worked:
```bash
id labuser
grep labuser /etc/passwd
ls /home
```
```
uid=1001(labuser) gid=1001(labuser) groups=1001(labuser)
labuser:x:1001:1001:,,,:/home/labuser:/bin/bash
labuser  student
```

Switch to that user:
```bash
su - labuser
whoami
pwd
exit
```
```
labuser
/home/labuser
```
(`su` = **s**witch **u**ser. `exit` returns you to your own account.)

Run one command *as* another user:
```bash
sudo -u labuser whoami
```
```
labuser
```

### Groups

```bash
sudo addgroup cyberclub
sudo usermod -aG cyberclub labuser
id labuser
getent group cyberclub
```
Expected output:
```
uid=1001(labuser) gid=1001(labuser) groups=1001(labuser),1002(cyberclub)
cyberclub:x:1002:labuser
```
* `-aG` = **a**ppend to **G**roup (never forget the `-a`, otherwise you *replace* all their groups!).
* 🧩 **RHEL/Fedora:** `sudo groupadd cyberclub`.

Lock and unlock an account (disable without deleting):
```bash
sudo passwd -l labuser      # lock
sudo passwd -S labuser      # status
sudo passwd -u labuser      # unlock
```
```
labuser L 12/25/2026 0 99999 7 -1
```
(`L` = locked, `P` = has a usable password.)

Force a password change at next login:
```bash
sudo passwd -e labuser
```

### Give admin rights? (Just to see; then remove)
```bash
sudo usermod -aG sudo labuser
getent group sudo
sudo gpasswd -d labuser sudo
```
```
sudo:x:27:student,labuser
Removing user labuser from group sudo
```
🧩 **RHEL/Fedora:** use group `wheel` instead of `sudo`.

## 6. Clean up
```bash
sudo deluser --remove-home labuser
sudo delgroup cyberclub
```
🧩 **RHEL/Fedora:** `sudo userdel -r labuser` and `sudo groupdel cyberclub`.

## 7. The sudoers file (who can use sudo)

Never edit it with a normal editor; use `visudo`, which checks syntax:
```bash
sudo visudo
```
(Exit with **Ctrl + X**. Don't change anything today.) Peek instead:
```bash
sudo grep -v '^#' /etc/sudoers | grep -v '^$'
```
```
Defaults	env_reset
Defaults	mail_badpass
Defaults	secure_path="/usr/local/sbin:/usr/local/bin:..."
root	ALL=(ALL:ALL) ALL
%admin	ALL=(ALL) ALL
%sudo	ALL=(ALL:ALL) ALL
@includedir /etc/sudoers.d
```
`%sudo ALL=(ALL:ALL) ALL` = anyone in group `sudo` may run any command as any user.

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `whoami` `id` `groups` | my identity |
| `who` `w` `last` | who is / was logged in |
| `sudo CMD` | run as root |
| `su - USER` | switch user |
| `sudo adduser NAME` | create user |
| `sudo usermod -aG GROUP USER` | add user to group |
| `sudo passwd -l/-u USER` | lock / unlock |
| `sudo deluser --remove-home NAME` | delete user |
| `/etc/passwd` / `/etc/shadow` / `/etc/group` | accounts / password hashes / groups |

---

## ✅ Practice Challenge
1. Create a user `intern`.
2. Add `intern` to a new group `auditors`.
3. Prove it with one command that shows the groups of `intern`.
4. Lock `intern`'s account and show its status.
5. Delete the user and group.

<details><summary>Answers</summary>

```bash
sudo adduser intern
sudo addgroup auditors
sudo usermod -aG auditors intern
id intern
sudo passwd -l intern
sudo passwd -S intern
sudo deluser --remove-home intern
sudo delgroup auditors
```
</details>

## ❓ Quick Quiz
1. What UID does root have?
2. Why does `/etc/passwd` show `x` in the password column?
3. What happens if you forget `-a` in `usermod -G`?
4. Which security principle says to give users only the access they need?

<details><summary>Answers</summary>

1. `0`
2. The password hash is in `/etc/shadow`, which only root can read.
3. The user is removed from all other secondary groups (including `sudo`!).
4. Principle of **least privilege**.
</details>

⬅️ [Day 4](day-04-finding-files-and-archives.md) | ➡️ [Day 6 - File Permissions](day-06-file-permissions.md)
