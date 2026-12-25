# Day 13 - SSH and Firewalls

**Time:** 60-75 minutes

## Goal
Log into a Linux machine securely with **SSH**, switch from passwords to **keys**, harden the SSH server, and control network traffic with a **firewall**.

🔐 **Why this matters for security:** SSH is how administrators manage nearly every server, so it is the #1 target for brute-force attacks (you saw one in Day 10). A firewall decides which network traffic is allowed in. Together they are the front door and the lock.

> 🪟 **WSL note:** The SSH parts work in WSL. **Firewall (UFW) may not work properly in WSL**, so do the firewall part in the VirtualBox VM if you can.
> 🧩 **RHEL/Fedora:** the SSH service is **`sshd`** (not `ssh`) and the firewall is **firewalld**. See the notes in each section and the [README tables](README.md#3-service-names-day-7-day-13).

---

# Part A - SSH

## 1. What is SSH?
**S**ecure **Sh**ell: an **encrypted** way to get a command line on another computer. It replaced **Telnet**, which sent passwords in plain text. SSH listens on **TCP port 22**.

We'll connect your machine to *itself* (`localhost`), which is a safe way to practice everything.

## 2. Install and start the SSH server
```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
systemctl status ssh --no-pager
```
🧩 **RHEL/Fedora:** `sudo dnf install -y openssh-server` then `sudo systemctl enable --now sshd`.

Expected output:
```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Fri 2026-12-25 14:00:01 UTC; 5s ago
```
Confirm it is listening:
```bash
sudo ss -tlnp | grep :22
```
```
LISTEN 0  128  0.0.0.0:22  0.0.0.0:*  users:(("sshd",pid=1234,fd=3))
```
> 🪟 **WSL without systemd:** use `sudo service ssh start` instead.

## 3. Connect with a password
```bash
ssh student@localhost
```
(Replace `student` with **your** username: `ssh $(whoami)@localhost` does it automatically.)

First time only:
```
The authenticity of host 'localhost (127.0.0.1)' can't be established.
ED25519 key fingerprint is SHA256:AbCdEf1234...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
Type `yes` and press Enter. This checks the **server's identity** to prevent man-in-the-middle attacks; the fingerprint is saved in `~/.ssh/known_hosts`. Then enter your password:
```
student@localhost's password:
Welcome to Ubuntu 24.04.1 LTS (GNU/Linux 6.8.0-45-generic x86_64)
...
student@ubuntu-lab:~$
```
You are now in an SSH session (a shell inside a shell). Prove it:
```bash
who
exit
```
```
student  pts/1   2026-12-25 14:05 (127.0.0.1)
logout
Connection to localhost closed.
```
Run a single command remotely without a full login:
```bash
ssh $(whoami)@localhost hostname
```
```
ubuntu-lab
```

## 4. Key-based authentication (much safer than passwords)

A key pair (like Day 12): the **private key** stays on your computer; the **public key** goes on the server. No password is ever sent, and bots can't guess a 256-bit key.

### Create a key pair
```bash
ssh-keygen -t ed25519 -C "student lab key"
```
Press **Enter** for the default file location. **Set a passphrase** (it protects the key if your laptop is stolen).
```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/student/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Your identification has been saved in /home/student/.ssh/id_ed25519
Your public key has been saved in /home/student/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:xYz... student lab key
```
```bash
ls -l ~/.ssh
```
```
-rw------- 1 student student  464 Dec 25 14:10 id_ed25519
-rw-r--r-- 1 student student  100 Dec 25 14:10 id_ed25519.pub
-rw-r--r-- 1 student student  142 Dec 25 14:06 known_hosts
```
🔐 **NEVER share or upload `id_ed25519` (the private key). Only `.pub` is shareable.** SSH refuses to use a private key that others can read (needs `600`).

### Install the public key on the server
```bash
ssh-copy-id $(whoami)@localhost
```
```
Number of key(s) added: 1
Now try logging into the machine, with:   "ssh 'student@localhost'"
```
(You type your account password one last time.)

### Log in with the key
```bash
ssh $(whoami)@localhost
```
It now asks only for the **key passphrase** (not the account password), or nothing if you left it empty. 

The server stores allowed keys here:
```bash
cat ~/.ssh/authorized_keys
```
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... student lab key
```
Required permissions (SSH is strict):
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

## 5. Copying files securely - `scp`
```bash
echo "sent over ssh" > ~/lab/ssh_test.txt
scp ~/lab/ssh_test.txt $(whoami)@localhost:/tmp/
ls -l /tmp/ssh_test.txt
```
```
ssh_test.txt                         100%   14     9.2KB/s   00:00
-rw-rw-r-- 1 student student 14 Dec 25 14:20 /tmp/ssh_test.txt
```
Pattern: `scp SOURCE USER@HOST:DESTINATION` (swap the order to download).

## 6. Harden the SSH server

**Before you start, do these safety steps:**
1. **Confirm key login works** (section 4).
2. **Keep one SSH/terminal window open** while you change settings so you can undo mistakes.

Ubuntu reads extra settings from `/etc/ssh/sshd_config.d/`. The **first** value found wins, so we name our file `00-` to take priority.
```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```
Paste in:
```
# Day 13 hardening
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
PermitEmptyPasswords no
```
Save (**Ctrl + O**, Enter, **Ctrl + X**).

| Setting | Why |
|---|---|
| `PermitRootLogin no` | attackers always try `root`, so don't allow it |
| `PasswordAuthentication no` | passwords can be guessed; only keys allowed |
| `MaxAuthTries 3` | fewer guesses per connection |
| `LoginGraceTime 30` | 30 s to log in, then disconnect |
| `X11Forwarding no` | disables an unneeded feature (smaller attack surface) |

**Test the configuration for typos** (no output = good):
```bash
sudo sshd -t
```
Apply it:
```bash
sudo systemctl reload ssh
```
🧩 **RHEL/Fedora:** `sudo systemctl reload sshd`.

Check the **effective** settings:
```bash
sudo sshd -T | grep -E "^(permitrootlogin|passwordauthentication|maxauthtries)"
```
```
permitrootlogin no
passwordauthentication no
maxauthtries 3
```
Prove passwords are now refused:
```bash
ssh -o PubkeyAuthentication=no $(whoami)@localhost
```
Expected output:
```
student@localhost: Permission denied (publickey).
```
And the key still works:
```bash
ssh $(whoami)@localhost
```

**To undo** (if locked out of password login and need it back):
```bash
sudo rm /etc/ssh/sshd_config.d/00-hardening.conf
sudo systemctl reload ssh
```

## 7. Optional: automatic banning with fail2ban
```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```
```
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
|  `- Total failed:     0
`- Actions
   |- Currently banned: 0
   `- Total banned:     0
```
fail2ban reads logs (like in Day 10) and **blocks IPs** with too many failures, automating what you did by hand. (🧩 RHEL needs `epel-release` first.)

---

# Part B - Firewalls

## 8. What is a firewall?
A firewall filters network traffic by rules: **allow** or **deny** by port, protocol and address. Best practice: **default deny** (block everything incoming), then **allow only what's needed**.

Ubuntu includes **UFW** (Uncomplicated Firewall), a friendly front-end for the kernel firewall (netfilter/nftables).

## 9. Using UFW

Check the status (it starts **inactive**):
```bash
sudo ufw status verbose
```
```
Status: inactive
```

⚠️ **If you work over SSH, allow SSH *before* enabling the firewall, or you lock yourself out!**

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw enable
```
```
Default incoming policy changed to 'deny'
Default outgoing policy changed to 'allow'
Rules updated
Rules updated (v6)
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
```
```bash
sudo ufw status verbose
```
```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
```

### Common rules

| Goal | Command |
|---|---|
| Allow a web server | `sudo ufw allow 80/tcp` and `sudo ufw allow 443/tcp` |
| Allow a custom port | `sudo ufw allow 8080/tcp` |
| Allow one trusted IP only to SSH | `sudo ufw allow from 192.168.1.20 to any port 22 proto tcp` |
| Block one bad IP | `sudo ufw deny from 203.0.113.5` |
| **Rate-limit SSH** (blocks IPs making 6+ connections in 30 s) | `sudo ufw limit ssh` |
| Show numbered rules | `sudo ufw status numbered` |
| Delete a rule by number | `sudo ufw delete 3` |
| Turn logging on | `sudo ufw logging on` |
| Disable firewall | `sudo ufw disable` |
| Delete all rules | `sudo ufw reset` |

Try:
```bash
sudo ufw allow 8080/tcp
sudo ufw deny from 203.0.113.5
sudo ufw status numbered
```
```
     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 8080/tcp                   ALLOW IN    Anywhere
[ 3] Anywhere                   DENY IN     203.0.113.5
```
Remove rule 3 (the number may differ for you):
```bash
sudo ufw delete 3
```

### Testing the firewall
Traffic from the machine to *itself* (`localhost`) is not filtered, so `nmap localhost` will not show the firewall's effect. To test properly, scan the VM from **another machine you own** on the same network (set the VM's network adapter to **Bridged** in VirtualBox). Compare an `nmap` scan **before** and **after** `sudo ufw enable`:

| Port | Before | After |
|---|---|---|
| 22 (allowed) | open | open |
| 8080 (not allowed) | open or closed | **filtered** |

🔐 `filtered` means the firewall silently drops the packets, so the attacker can't even tell whether a service is there.

Check the firewall log (after `sudo ufw logging on`):
```bash
sudo tail -n 5 /var/log/ufw.log
```
```
Dec 25 14:40:11 ubuntu-lab kernel: [UFW BLOCK] IN=enp0s3 OUT= SRC=203.0.113.5 DST=10.0.2.15 PROTO=TCP SPT=40022 DPT=22 ...
```
`[UFW BLOCK]` shows an attempt that was blocked, with source and destination.

Clean-up (optional): `sudo ufw delete allow 8080/tcp`

## 10. 🧩 RHEL/Fedora: firewalld equivalent
```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --state                              # running
sudo firewall-cmd --list-all                           # zone, services, ports
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="203.0.113.5" drop'
sudo firewall-cmd --reload
```

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `ssh USER@HOST` | remote login |
| `ssh-keygen -t ed25519` | create key pair |
| `ssh-copy-id USER@HOST` | install public key |
| `scp FILE USER@HOST:DIR` | copy over SSH |
| `sudo sshd -t` | test SSH config |
| `sudo sshd -T` | show effective SSH config |
| `sudo systemctl reload ssh` | apply SSH changes |
| `sudo ufw status verbose` | firewall status |
| `sudo ufw default deny incoming` | block by default |
| `sudo ufw allow PORT/tcp` | open a port |
| `sudo ufw limit ssh` | rate-limit SSH |
| `sudo ufw enable` / `disable` | turn on / off |

---

## ✅ Practice Challenge
1. Generate a **new** key pair named `lab2` (`ssh-keygen -t ed25519 -f ~/.ssh/lab2`) and show its public key and permissions.
2. Verify with one command that `root` cannot log in over SSH.
3. Add UFW rules to allow ports 80 and 443 and show the numbered list; then delete them.
4. Explain "default deny" in one sentence.

<details><summary>Answers</summary>

```bash
ssh-keygen -t ed25519 -f ~/.ssh/lab2 -N "" && cat ~/.ssh/lab2.pub && ls -l ~/.ssh/lab2*
sudo sshd -T | grep permitrootlogin
sudo ufw allow 80/tcp && sudo ufw allow 443/tcp && sudo ufw status numbered
sudo ufw delete allow 80/tcp && sudo ufw delete allow 443/tcp
```
4. Block all incoming traffic unless a rule specifically allows it, so mistakes fail *safe*.
</details>

## ❓ Quick Quiz
1. Which port does SSH use?
2. Which key must stay secret: public or private?
3. Why is `PasswordAuthentication no` safer?
4. What does a `filtered` port in nmap tell you?

<details><summary>Answers</summary>

1. TCP 22.
2. Private.
3. Passwords can be guessed by brute force; keys can't realistically be.
4. A firewall is dropping or hiding traffic to that port.
</details>

⬅️ [Day 12](day-12-hashing-encoding-and-encryption.md) | ➡️ [Day 14 - Bash Scripting Basics](day-14-bash-scripting-basics.md)
