# Day 7 - Processes and Services

**Time:** 60 minutes

## Goal
See what is running on a Linux machine, stop programs, run things in the background, and manage background **services** (like SSH or a web server).

🔐 **Why this matters for security:** Malware is a running process. A rogue service listening on a port is a backdoor. Defenders constantly ask: *"What is running, who started it, and should it be running?"* Reducing unnecessary services also shrinks the **attack surface**.

> 🪟 **WSL note:** `systemctl` needs systemd. Recent Ubuntu installs on WSL have it on by default. If you see `System has not been booted with systemd`, run:
> ```bash
> sudo nano /etc/wsl.conf
> ```
> and add these two lines:
> ```
> [boot]
> systemd=true
> ```
> Save, then in **PowerShell** run `wsl --shutdown` and reopen Ubuntu. (If it still fails, use the VirtualBox VM.)

---

## 1. What is a process?

A **process** is a program that is running. Every process has:
* a **PID** (process ID number),
* an **owner** (user),
* a **parent** (PPID), the process that started it.

## 2. Listing processes - `ps`

```bash
ps
```
```
    PID TTY          TIME CMD
   2201 pts/0    00:00:00 bash
   2350 pts/0    00:00:00 ps
```
Only your current terminal. For **everything**:

```bash
ps aux | head -n 8
```
Expected output (shortened):
```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.3 167936 12288 ?        Ss   09:54   0:02 /sbin/init
root           2  0.0  0.0      0     0 ?        S    09:54   0:00 [kthreadd]
root         345  0.0  0.4  50112 17000 ?        Ss   09:54   0:01 /lib/systemd/systemd-journald
...
```

| Column | Meaning |
|---|---|
| USER | who owns it |
| PID | process ID |
| %CPU / %MEM | resource use |
| STAT | state (`S` sleeping, `R` running, `Z` zombie) |
| COMMAND | the program |

Tree view (see parent/child relationships):
```bash
ps -ef --forest | head -n 15
```
Search for a specific process:
```bash
ps aux | grep ssh
pgrep -a ssh
```
```
 812 /usr/sbin/sshd -D
```
Who is running the most?
```bash
ps aux --sort=-%mem | head -n 5
ps aux --sort=-%cpu | head -n 5
```

## 3. Live view - `top`

```bash
top
```
Expected (live, updates every 3 seconds):
```
top - 10:40:11 up  1:45,  1 user,  load average: 0.10, 0.08, 0.03
Tasks: 210 total,   1 running, 209 sleeping,   0 stopped,   0 zombie
%Cpu(s):  1.2 us,  0.5 sy,  0.0 ni, 98.0 id
MiB Mem :   3900.0 total,   1500.0 free,   1100.0 used
    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   1521 student   20   0 4512344 312000  98000 S   2.0   8.1   0:42.11 gnome-shell
```
Keys: **q** quit • **M** sort by memory • **P** sort by CPU • **k** kill a PID • **h** help.

A friendlier version:
```bash
sudo apt install -y htop
htop
```
(**F10** or **q** to quit.) 🧩 **RHEL/Fedora:** `sudo dnf install -y htop`.

## 4. Stopping processes - `kill`

Start a harmless process that sleeps for 10 minutes:
```bash
sleep 600 &
```
```
[1] 3105
```
The `&` runs it in the **background**; `3105` is its PID.

```bash
jobs
```
```
[1]+  Running                 sleep 600 &
```
Find it and stop it:
```bash
pgrep sleep
kill 3105
```
Check:
```bash
jobs
```
```
[1]+  Terminated              sleep 600
```

| Command | Effect |
|---|---|
| `kill PID` | polite request to stop (SIGTERM, signal 15) |
| `kill -9 PID` | forceful stop (SIGKILL) - use only if the polite way fails |
| `pkill NAME` | kill by name |
| `killall NAME` | kill all with that name |
| **Ctrl + C** | stop the foreground process |
| **Ctrl + Z** | pause the foreground process |

Foreground/background control:
```bash
sleep 300
```
Press **Ctrl + Z**:
```
[1]+  Stopped                 sleep 300
```
```bash
bg          # continue it in the background
jobs
fg          # bring it back to the foreground (then Ctrl + C to stop)
```

⚠️ **Careful:** Don't `kill -9` random system processes. You may crash the system. You can only kill *your own* processes unless you use `sudo`.

## 5. Services and `systemctl`

A **service** (daemon) is a process that starts at boot and runs in the background, e.g. a web server or SSH. Modern Ubuntu manages them with **systemd** using `systemctl`.

### Check a service
```bash
systemctl status cron
```
Expected output:
```
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running) since Fri 2026-12-25 09:54:10 UTC; 1h 5min ago
   Main PID: 650 (cron)
      Tasks: 1 (limit: 4500)
```
Press **q** if it opens in a pager.

Key words:
* **active (running)** = on right now.
* **enabled** = starts automatically at boot.
* **disabled** = does not start at boot.

🧩 **RHEL/Fedora:** the service is `crond`: `systemctl status crond`.

### List running services
```bash
systemctl list-units --type=service --state=running
```
```
UNIT                      LOAD   ACTIVE SUB     DESCRIPTION
cron.service              loaded active running Regular background program processing daemon
dbus.service              loaded active running D-Bus System Message Bus
NetworkManager.service    loaded active running Network Manager
ssh.service               loaded active running OpenBSD Secure Shell server
...
```
Count them:
```bash
systemctl list-units --type=service --state=running --no-pager | grep -c "\.service"
```

### Start / stop / restart / enable (try on a safe service: Apache web server)
```bash
sudo apt install -y apache2
systemctl status apache2 --no-pager
```
```
● apache2.service - The Apache HTTP Server
     Active: active (running) since ...
```
🧩 **RHEL/Fedora:** `sudo dnf install -y httpd` and the service is `httpd`.

Is it serving a page?
```bash
curl -I http://localhost
```
```
HTTP/1.1 200 OK
Server: Apache/2.4.58 (Ubuntu)
Content-Type: text/html
...
```
Now control it:
```bash
sudo systemctl stop apache2
curl -I http://localhost
```
```
curl: (7) Failed to connect to localhost port 80 after 0 ms: Couldn't connect to server
```
```bash
sudo systemctl start apache2
sudo systemctl restart apache2
sudo systemctl disable apache2     # don't start at boot
sudo systemctl enable apache2      # start at boot
systemctl is-enabled apache2
systemctl is-active apache2
```
```
enabled
active
```

### 🔐 Hardening idea
If you don't need a web server, **stop and disable it** and remove it:
```bash
sudo systemctl disable --now apache2
sudo apt remove -y apache2
sudo apt autoremove -y
```
(`--now` = disable *and* stop immediately.)
🧩 **RHEL/Fedora:** `sudo dnf remove -y httpd`.

## 6. Service logs - first look
```bash
journalctl -u cron --no-pager -n 5
```
```
Dec 25 10:17:01 ubuntu-lab CRON[3001]: pam_unix(cron:session): session opened for user root(uid=0) by root(uid=0)
...
```
(More on logs on Day 10.)

## 7. Scheduled tasks - `cron` (attackers use it for persistence!)
```bash
crontab -l
```
```
no crontab for student
```
Add a harmless job that writes the time every minute:
```bash
(crontab -l 2>/dev/null; echo "* * * * * date >> /tmp/cron_test.txt") | crontab -
crontab -l
```
```
* * * * * date >> /tmp/cron_test.txt
```
Wait 2 minutes, then:
```bash
cat /tmp/cron_test.txt
```
```
Fri Dec 25 10:50:01 UTC 2026
Fri Dec 25 10:51:01 UTC 2026
```
Remove it:
```bash
crontab -r
```
Format: `minute hour day-of-month month day-of-week command`. 
🔐 Investigators check `crontab -l`, `/etc/cron.d/` and `/etc/crontab` for **persistence** (malware that re-launches itself).

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `ps aux` | all processes |
| `ps aux \| grep NAME` / `pgrep -a NAME` | find a process |
| `top` / `htop` | live monitor |
| `kill PID` / `kill -9 PID` / `pkill NAME` | stop process |
| `CMD &` / `jobs` / `fg` / `bg` | background jobs |
| `systemctl status SVC` | service status |
| `sudo systemctl start/stop/restart SVC` | control a service |
| `sudo systemctl enable/disable SVC` | start at boot or not |
| `systemctl list-units --type=service --state=running` | running services |
| `crontab -l` | list scheduled jobs |

---

## ✅ Practice Challenge
1. Start `sleep 500 &` three times, then kill them all with one command.
2. Find the 3 processes using the most memory.
3. Is the `ssh` service installed and active on your machine? Is it enabled at boot?
4. List how many services are currently running.

<details><summary>Answers</summary>

```bash
sleep 500 & sleep 500 & sleep 500 &
pkill sleep
ps aux --sort=-%mem | head -n 4
systemctl is-active ssh; systemctl is-enabled ssh     # may say "inactive"/"not-found" if not installed
systemctl list-units --type=service --state=running --no-pager | grep -c "\.service"
```
</details>

## ❓ Quick Quiz
1. What does PID stand for?
2. What is the difference between `kill` and `kill -9`?
3. What does `enable` do for a service?
4. Why should unneeded services be disabled?

<details><summary>Answers</summary>

1. Process ID.
2. `kill` asks politely (lets the program clean up); `kill -9` forces it to stop immediately.
3. Makes it start automatically at boot.
4. Every running service is a potential entry point for attackers (larger attack surface).
</details>

⬅️ [Day 6](day-06-file-permissions.md) | ➡️ [Day 8 - Networking Basics](day-08-networking-basics.md)
