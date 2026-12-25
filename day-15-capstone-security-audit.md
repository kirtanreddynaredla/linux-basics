# Day 15 - Capstone: Mini Security Audit and Next Steps

**Time:** 90 minutes

## Goal
Combine everything from Days 1-14 to audit your own Linux machine, write a findings report, and fix at least three issues. Then plan what to learn next.

🔐 A **security audit** answers: *"What is the current state of this system, what is risky, and what should be fixed first?"* This is exactly what junior security analysts do.

> Only audit **your own lab machine**.

---

## Part 1 - Manual audit checklist (do these by hand first)

Create a notes file as you go:
```bash
mkdir -p ~/lab/audit && cd ~/lab/audit
echo "AUDIT NOTES - $(date)" > notes.txt
```

### 1. System identity and patch level (Days 1, 11)
```bash
hostnamectl 2>/dev/null | head -n 8 || uname -a
apt list --upgradable 2>/dev/null | grep -c "upgradable from"
```
Expected:
```
 Static hostname: ubuntu-lab
       Icon name: computer-vm
Operating System: Ubuntu 24.04.1 LTS
          Kernel: Linux 6.8.0-45-generic
12
```
The last number = **pending updates** (should be 0).
🧩 RHEL/Fedora: `dnf -q list --upgrades | tail -n +2 | wc -l`

### 2. Accounts (Day 5)
```bash
awk -F: '$3 == 0 {print "UID 0 account: " $1}' /etc/passwd
grep -E "/bin/(bash|sh|zsh)$" /etc/passwd | cut -d: -f1
getent group sudo        # 🧩 RHEL/Fedora: getent group wheel
sudo awk -F: '($2 == "" || $2 == "!!") {print "No/blocked password: " $1}' /etc/shadow | head
```
Questions to answer: Is `root` the only UID-0 account? Do you recognize every login-capable user? Who has sudo?

### 3. Permissions (Day 6)
```bash
find /etc -type f -perm -0002 2>/dev/null          # world-writable files in /etc (want: none)
find / -xdev -type f -perm -4000 2>/dev/null | wc -l   # how many SUID files (note the number)
ls -l /etc/shadow /etc/passwd /etc/sudoers
find ~ -maxdepth 3 -name "id_*" -type f ! -name "*.pub" -exec ls -l {} \; 2>/dev/null   # private keys must be -rw-------
```

### 4. Services and ports (Days 7, 8, 9)
```bash
sudo ss -tulnp
systemctl list-units --type=service --state=running --no-pager | head -n 30
```
For **each** listening port ask: *What is it? Do I need it? Is it listening on `0.0.0.0` (exposed) or `127.0.0.1` (local only)?*
```bash
nmap -sV localhost
```

### 5. SSH and firewall (Day 13)
```bash
sudo sshd -T 2>/dev/null | grep -E "^(permitrootlogin|passwordauthentication|maxauthtries|x11forwarding)"
sudo ufw status verbose        # 🧩 RHEL/Fedora: sudo firewall-cmd --list-all
```

### 6. Logs and recent activity (Day 10)
```bash
last -n 10
sudo lastb -n 10 2>/dev/null
journalctl _COMM=sudo --since "24 hours ago" --no-pager | tail -n 5
crontab -l 2>/dev/null; ls /etc/cron.d
```

Write your observations into `notes.txt` with `nano notes.txt`.

---

## Part 2 - Automate it with a script (Day 14)

Run it **with sudo** so it can read `/etc/shadow` and SSH settings.

```bash
cat > ~/lab/audit/audit.sh << 'EOF'
#!/bin/bash
# Simple Linux security audit. Run with: sudo ./audit.sh
# Works on Ubuntu/Debian and RHEL/Fedora. Read-only: it changes nothing.

if [ "$(id -u)" -ne 0 ]; then
    echo "Please run with sudo:  sudo $0"
    exit 1
fi

OK="[ OK ]"; WARN="[WARN]"; INFO="[INFO]"

section() { echo; echo "=== $1 ==="; }

section "SYSTEM"
. /etc/os-release
echo "$INFO Host:   $(hostname)"
echo "$INFO OS:     $PRETTY_NAME"
echo "$INFO Kernel: $(uname -r)"
echo "$INFO Date:   $(date)"

section "PATCHES"
if command -v apt >/dev/null 2>&1; then
    UPD=$(apt list --upgradable 2>/dev/null | grep -c "upgradable from")
elif command -v dnf >/dev/null 2>&1; then
    UPD=$(dnf -q list --upgrades 2>/dev/null | tail -n +2 | wc -l)
else
    UPD="unknown"
fi
if [ "$UPD" = "0" ]; then echo "$OK No pending updates"; else echo "$WARN Pending updates: $UPD"; fi

section "ACCOUNTS"
EXTRA=$(awk -F: '$3==0 && $1!="root" {print $1}' /etc/passwd)
if [ -z "$EXTRA" ]; then echo "$OK Only root has UID 0"; else echo "$WARN Extra UID 0 account(s): $EXTRA"; fi
EMPTY=$(awk -F: '($2=="") {print $1}' /etc/shadow)
if [ -z "$EMPTY" ]; then echo "$OK No accounts with empty passwords"; else echo "$WARN Empty password: $EMPTY"; fi
echo "$INFO Login-capable accounts: $(grep -E '/bin/(bash|sh|zsh)$' /etc/passwd | cut -d: -f1 | tr '\n' ' ')"
echo "$INFO Admin group members:    $(getent group sudo wheel | cut -d: -f4 | tr '\n' ',' )"

section "PERMISSIONS"
WW=$(find /etc -type f -perm -0002 2>/dev/null | wc -l)
if [ "$WW" -eq 0 ]; then echo "$OK No world-writable files in /etc"; else echo "$WARN World-writable files in /etc: $WW"; fi
echo "$INFO SUID files on system: $(find / -xdev -type f -perm -4000 2>/dev/null | wc -l)"
SHADOW_PERM=$(stat -c '%a' /etc/shadow)
case "$SHADOW_PERM" in
    640|600|000|0) echo "$OK /etc/shadow permissions are $SHADOW_PERM" ;;
    *) echo "$WARN /etc/shadow permissions are $SHADOW_PERM (expected 640 or stricter)" ;;
esac

section "NETWORK"
echo "$INFO Listening TCP/UDP ports (exposed to the network):"
ss -tuln | awk 'NR>1 && $5 !~ /^127\./ && $5 !~ /^\[::1\]/ {print "        " $1, $5}'

section "FIREWALL"
if command -v ufw >/dev/null 2>&1; then
    if ufw status | grep -q "Status: active"; then echo "$OK UFW is active"; else echo "$WARN UFW is NOT active"; fi
elif command -v firewall-cmd >/dev/null 2>&1; then
    if firewall-cmd --state 2>/dev/null | grep -q running; then echo "$OK firewalld is running"; else echo "$WARN firewalld is NOT running"; fi
else
    echo "$WARN No firewall tool found (ufw / firewalld)"
fi

section "SSH"
if command -v sshd >/dev/null 2>&1; then
    CFG=$(sshd -T 2>/dev/null)
    echo "$CFG" | grep -q "^permitrootlogin no" && echo "$OK Root login over SSH is disabled" || echo "$WARN Root login over SSH may be allowed"
    echo "$CFG" | grep -q "^passwordauthentication no" && echo "$OK SSH password login is disabled" || echo "$WARN SSH password login is enabled"
else
    echo "$INFO SSH server not installed (good if you don't need it)"
fi

section "LOGIN ACTIVITY"
FAILS=$(journalctl --since "24 hours ago" --no-pager 2>/dev/null | grep -c "Failed password")
echo "$INFO Failed password messages in last 24h: $FAILS"
echo "$INFO Last 3 logins:"
last -n 3 | head -n 3 | sed 's/^/        /'

echo
echo "Audit complete. Fix every [WARN] item, then run this script again."
EOF
chmod +x ~/lab/audit/audit.sh
sudo ~/lab/audit/audit.sh | tee ~/lab/audit/report_before.txt
```
Example output (yours will differ; **[WARN]** lines are your to-do list):
```
=== SYSTEM ===
[INFO] Host:   ubuntu-lab
[INFO] OS:     Ubuntu 24.04.1 LTS
[INFO] Kernel: 6.8.0-45-generic
[INFO] Date:   Fri Dec 25 15:00:00 UTC 2026

=== PATCHES ===
[WARN] Pending updates: 12

=== ACCOUNTS ===
[ OK ] Only root has UID 0
[ OK ] No accounts with empty passwords
[INFO] Login-capable accounts: root student
[INFO] Admin group members:    student,

=== PERMISSIONS ===
[ OK ] No world-writable files in /etc
[INFO] SUID files on system: 32
[ OK ] /etc/shadow permissions are 640

=== NETWORK ===
[INFO] Listening TCP/UDP ports (exposed to the network):
        tcp 0.0.0.0:22
        tcp [::]:22

=== FIREWALL ===
[WARN] UFW is NOT active

=== SSH ===
[OK] Root login over SSH is disabled
[WARN] SSH password login is enabled

=== LOGIN ACTIVITY ===
[INFO] Failed password messages in last 24h: 0
[INFO] Last 3 logins:
        student  pts/0  10.0.2.2  Fri Dec 25 14:55   still logged in
...
Audit complete. Fix every [WARN] item, then run this script again.
```
(🪟 WSL: some sections, such as the firewall or journal, may say "not found/inactive". That's normal.)

---

## Part 3 - Fix and re-test

Pick **at least three** `[WARN]` items and fix them using earlier days:

| Finding | Fix | Day |
|---|---|---|
| Pending updates | `sudo apt update && sudo apt upgrade -y` | 11 |
| Firewall off | `sudo ufw default deny incoming && sudo ufw allow ssh && sudo ufw enable` | 13 |
| SSH password login on | key login + `/etc/ssh/sshd_config.d/00-hardening.conf` | 13 |
| Unneeded service listening | `sudo systemctl disable --now SERVICE` | 7 |
| Extra UID 0 / unknown user | investigate, `sudo passwd -l USER` or `deluser` | 5 |
| World-writable files | `sudo chmod o-w FILE` | 6 |

Re-run and compare "before" and "after":
```bash
sudo ~/lab/audit/audit.sh > ~/lab/audit/report_after.txt
diff ~/lab/audit/report_before.txt ~/lab/audit/report_after.txt
```
```
< [WARN] Pending updates: 12
> [ OK ] No pending updates
< [WARN] UFW is NOT active
> [ OK ] UFW is active
```
(`diff` shows `<` lines only in the first file and `>` lines only in the second.)

---

## Part 4 - Write your audit report

Create `~/lab/audit/REPORT.md` with this template (`nano ~/lab/audit/REPORT.md`):
```markdown
# Security Audit Report
**System:** ubuntu-lab (Ubuntu 24.04)   **Date:** 2026-12-25   **Auditor:** <your name>
**Scope:** My own lab VM only.

## Summary
(2-3 sentences: overall condition, biggest risk)

## Findings
| # | Finding | Risk (High/Med/Low) | Evidence (command) | Recommendation | Fixed? |
|---|---------|---------------------|--------------------|----------------|--------|
| 1 | Firewall disabled | High | `sudo ufw status` → inactive | Enable UFW, allow only SSH | Yes |
| 2 | 12 pending updates | Medium | `apt list --upgradable` | Run apt upgrade, enable unattended-upgrades | Yes |
| 3 | SSH password login | Medium | `sshd -T` | Use key authentication | Yes |

## What I learned
(Write one thing for each: confidentiality, integrity, availability.)
```
**Risk rating tip:** *High* = attacker can easily take over or steal data; *Medium* = increases the chance/impact of an attack; *Low* = best-practice improvement.

---

## Part 5 - Final challenge: "Investigate the intruder" (log-detective game)

Re-read the log you created on Day 3, and without looking at the earlier answers, write the pipeline commands that answer these **six questions**:

1. How many total failed logins?
2. Which IP attacked the most?
3. Which usernames were attacked?
4. Did any attacker succeed?
5. What privileged command did a user run with `sudo`?
6. What three actions would you recommend?

<details><summary>Answers</summary>

```bash
cd ~/lab
grep -c "Failed password" sample_auth.log                                           # 1) 9
grep "Failed password" sample_auth.log | awk '{print $11}' | sort | uniq -c | sort -nr | head -n 1   # 2) 5 203.0.113.5
grep "Failed password" sample_auth.log | awk '{print $9}' | sort -u                  # 3) admin root test
grep "Accepted" sample_auth.log | awk '{print $9, $11}' | sort -u                   # 4) only student from 192.168.1.20 (internal), no attacker
grep "sudo" sample_auth.log                                                         # 5) apt update as root
# 6) Block/rate-limit 203.0.113.5 (ufw), disable root SSH + use keys, install fail2ban
```
</details>

---

# 🎓 What's next?

## Practice sites (free, legal and beginner-friendly)
| Site | What you'll do |
|---|---|
| **OverTheWire: Bandit** (overthewire.org/wargames/bandit) | Linux command-line game. Start here. Fits Days 1-6. |
| **TryHackMe: Pre-Security, Intro to Cyber, Linux Fundamentals 1-3** | guided rooms in a browser |
| **picoCTF** (picoctf.org) | student capture-the-flag, with a General Skills category |
| **Hack The Box Academy** (free tiers) | more advanced modules |
| **CyberPatriot** (US high-school competition) | secure Linux/Windows images, closely related to today's audit |
| **Linux Journey** (linuxjourney.com) | more Linux basics |

## Skills to explore next
1. **Wireshark**: capture and analyze packets (graphical `tcpdump`).
2. **Kali Linux** in a VM: a distro with security tools (`nmap`, `wireshark`, `john`, `hashcat`), used only on your own lab.
3. **Python** for security scripting.
4. **Web security basics** (OWASP Top 10), using practice apps like **OWASP Juice Shop** or **DVWA** in your VM.
5. **Docker**: run vulnerable practice labs safely in containers.
6. **Certifications** later in high school/college: CompTIA ITF+ → Network+ → **Security+**.

## Habits of a good security person
* Ask permission (scope!), document what you do, and report responsibly.
* Learn by building your own lab, then breaking and fixing it.
* Keep a notebook or GitHub repo of commands and scripts you have written.

---

## 🏁 Course complete!

| Days | You can now... |
|---|---|
| 0-2 | navigate and manage files |
| 3-4 | search text, find files, handle archives |
| 5-6 | manage users, groups and permissions |
| 7 | monitor processes and services |
| 8-9 | inspect networks and ethically scan your own system |
| 10 | read logs and detect brute-force attacks |
| 11 | patch and manage software |
| 12 | hash, encode and encrypt |
| 13 | secure SSH and configure firewalls |
| 14-15 | automate checks and run a security audit |

Keep the [cheatsheet.md](cheatsheet.md) handy, and keep practicing 20 minutes a day.

⬅️ [Day 14](day-14-bash-scripting-basics.md) | 🏠 [Back to the README](README.md)
