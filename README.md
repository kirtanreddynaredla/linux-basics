# Linux for Cybersecurity: A 16-Day Beginner Guide

A step-by-step Linux course for a student starting **AP Cybersecurity** with **no Linux experience**.
Every day is one Markdown file. Each file has commands you can **copy and paste**, the **expected output**, and a **plain-English explanation**.

> Linux is the operating system behind most servers, firewalls, routers, and security tools. Knowing the command line is one of the most useful skills in cybersecurity.

---

## How to use this guide

1. Do **one day at a time** (about 45-60 minutes each). Don't rush; typing the commands yourself builds the skill.
2. Open the day's file and read the **Goal** first.
3. Copy each command from the grey code block, paste it into the terminal, and press **Enter**.
4. Compare your result with **Expected output**. It will not match exactly. Your username, dates, IP addresses and numbers will differ. That is normal.
5. Finish the **Practice Challenge** at the end of the day *without* looking at the answer.
6. Check yourself with the **Quick Quiz**.

### Conventions used in the files

| Symbol | Meaning |
|---|---|
| `student` | A sample username. You will see **your own** username instead. |
| `ubuntu-lab` | A sample computer name. Yours will differ. |
| 🔐 **Why this matters for security** | Connects the command to real cybersecurity work |
| ⚠️ **Careful** | A command that can delete data or break things |
| 🪟 **WSL note** | Something that behaves differently if using Windows Subsystem for Linux |
| `<something>` | A placeholder: replace it with your own value (don't type the `<` `>`) |

---

## The 16-day plan

| Day | File | Topic | Key commands |
|---|---|---|---|
| 0 | [day-00-setup-your-linux-lab.md](day-00-setup-your-linux-lab.md) | Build a safe Linux lab | `wsl --install`, first login |
| 1 | [day-01-terminal-basics-and-navigation.md](day-01-terminal-basics-and-navigation.md) | Terminal and filesystem navigation | `pwd` `ls` `cd` `man` `history` |
| 2 | [day-02-working-with-files-and-folders.md](day-02-working-with-files-and-folders.md) | Create, copy, move, delete, read files | `mkdir` `touch` `cp` `mv` `rm` `cat` `nano` |
| 3 | [day-03-pipes-redirection-and-text-processing.md](day-03-pipes-redirection-and-text-processing.md) | Combine commands, search and filter text | `grep` `sort` `uniq` `awk` `\|` `>` |
| 4 | [day-04-finding-files-and-archives.md](day-04-finding-files-and-archives.md) | Search the system, compress and archive | `find` `which` `tar` `zip` |
| 5 | [day-05-users-groups-and-sudo.md](day-05-users-groups-and-sudo.md) | Accounts and privilege | `id` `sudo` `adduser` `passwd` |
| 6 | [day-06-file-permissions.md](day-06-file-permissions.md) | Who can read / write / run what | `chmod` `chown` `umask` |
| 7 | [day-07-processes-and-services.md](day-07-processes-and-services.md) | What is running on the machine | `ps` `top` `kill` `systemctl` |
| 8 | [day-08-networking-basics.md](day-08-networking-basics.md) | IPs, ports, DNS, connectivity | `ip` `ping` `ss` `dig` `curl` |
| 9 | [day-09-network-scanning-and-netcat.md](day-09-network-scanning-and-netcat.md) | Ethical scanning of your own lab | `nmap` `nc` |
| 10 | [day-10-logs-and-monitoring.md](day-10-logs-and-monitoring.md) | Reading logs and spotting attacks | `journalctl` `last` `tail -f` `awk` |
| 11 | [day-11-packages-and-patching.md](day-11-packages-and-patching.md) | Installing software and patching | `apt` `dpkg` |
| 12 | [day-12-hashing-encoding-and-encryption.md](day-12-hashing-encoding-and-encryption.md) | Hashes, Base64, encryption | `sha256sum` `base64` `openssl` |
| 13 | [day-13-ssh-and-firewalls.md](day-13-ssh-and-firewalls.md) | Remote access and hardening | `ssh` `ssh-keygen` `ufw` |
| 14 | [day-14-bash-scripting-basics.md](day-14-bash-scripting-basics.md) | Automate security tasks | `#!/bin/bash` `if` `for` `while` |
| 15 | [day-15-capstone-security-audit.md](day-15-capstone-security-audit.md) | Mini security audit and next steps | everything together |
| ★ | [cheatsheet.md](cheatsheet.md) | One-page command reference | all commands |

---

## Which Linux should he use?

All examples use **Ubuntu 24.04 LTS** (works the same on 22.04 and on Debian/Kali for almost everything).
Day 0 walks through two ways to get it:

* **Option A - Virtual machine (VirtualBox)**: *recommended*. It behaves like a real server, works for every day, and is completely safe to break.
* **Option B - WSL2 on Windows 11**: quick, no VM needed. About 90% of the course works; the few differences are marked with 🪟.

> **This guide is written for Ubuntu.** If you ever use RHEL, Fedora, Rocky Linux or AlmaLinux, see the next section; only a handful of commands differ.

---

## Ubuntu vs RHEL / Fedora: command variations

Ubuntu is **Debian-family**. RHEL, Fedora, Rocky Linux and AlmaLinux are **Red Hat-family**. Almost everything in this course (`ls`, `cd`, `grep`, `chmod`, `ps`, `ss`, `ssh`, `systemctl`, `openssl` ...) is **identical**. The differences are mostly **package management, service names, the firewall, and log file names**.

> **Which free system matches RHEL?** RHEL itself needs a subscription (a free developer one exists). **Rocky Linux** and **AlmaLinux** are free and work like RHEL. **Fedora** is the free, newer "upstream" version. All of them use `dnf`.
> 🪟 These are best run in a VirtualBox VM (Day 0, Option A).

### 1. Packages and updates (Day 0, Day 11)

| Task | Ubuntu / Debian | RHEL / Fedora / Rocky / Alma |
|---|---|---|
| Refresh package info | `sudo apt update` | `sudo dnf check-update` (dnf refreshes automatically) |
| Upgrade everything | `sudo apt upgrade` | `sudo dnf upgrade` |
| Security updates only | `sudo unattended-upgrade` (auto) | `sudo dnf upgrade --security` (RHEL, Rocky, Alma) |
| List available updates | `apt list --upgradable` | `dnf check-update` or `dnf list --upgrades` |
| Install | `sudo apt install nmap` | `sudo dnf install nmap` |
| Remove | `sudo apt remove nmap` | `sudo dnf remove nmap` |
| Remove + config files | `sudo apt purge nmap` | `sudo dnf remove nmap` (config files are kept only if modified) |
| Remove unused dependencies | `sudo apt autoremove` | `sudo dnf autoremove` |
| Search | `apt search word` | `dnf search word` |
| Package details | `apt show nmap` | `dnf info nmap` |
| List installed packages | `dpkg -l` or `apt list --installed` | `rpm -qa` or `dnf list --installed` |
| Is a package installed? | `dpkg -l \| grep nmap` | `rpm -qa \| grep nmap` |
| Files in a package | `dpkg -L nmap` | `rpm -ql nmap` |
| Which package owns a file? | `dpkg -S /usr/bin/nmap` | `rpm -qf /usr/bin/nmap` |
| Which package gives me a command? | `apt-file search` | `dnf provides '*/bin/nmap'` |
| Automatic security patching | `unattended-upgrades` | `dnf-automatic` (`sudo dnf install dnf-automatic`, then `sudo systemctl enable --now dnf-automatic.timer`) |
| OS version | `lsb_release -a` or `cat /etc/os-release` | `cat /etc/os-release` or `hostnamectl` |

### 2. Package names that differ (Day 0 tool install, Days 8, 9, 13)

| Tool | Ubuntu package | RHEL / Fedora package |
|---|---|---|
| `dig`, `nslookup` | `dnsutils` | `bind-utils` |
| `nc` (netcat) | `netcat-openbsd` | `nmap-ncat` |
| `nmap`, `tree`, `zip`, `unzip`, `curl`, `wget`, `traceroute`, `net-tools`, `nano` | same name | same name (`tree`/`traceroute` come from the standard repos; on RHEL some need EPEL: `sudo dnf install epel-release`) |
| SSH server | `openssh-server` | `openssh-server` |
| Web server (Apache) | `apache2` | `httpd` |
| Compiler tools | `build-essential` | `sudo dnf groupinstall "Development Tools"` |

Day 0 tool install for Fedora/RHEL:
```bash
sudo dnf install -y nano curl wget tree net-tools bind-utils traceroute nmap nmap-ncat zip unzip
```

### 3. Service names (Day 7, Day 13)

`systemctl` works exactly the same; only the **service names** differ.

| Service | Ubuntu | RHEL / Fedora |
|---|---|---|
| SSH server | `ssh` (also `sshd` alias) | `sshd` |
| Cron (scheduler) | `cron` | `crond` |
| Web server | `apache2` | `httpd` |
| Firewall | `ufw` | `firewalld` |
| Logging daemon | `rsyslog` | `rsyslog` (not always installed on Fedora) |

Example: `sudo systemctl status ssh` (Ubuntu) → `sudo systemctl status sshd` (RHEL/Fedora).

### 4. Users and groups (Day 5)

| Task | Ubuntu | RHEL / Fedora |
|---|---|---|
| Admin group name | `sudo` | **`wheel`** |
| Create user (friendly) | `sudo adduser labuser` | `sudo useradd -m labuser` then `sudo passwd labuser` |
| Delete user | `sudo deluser --remove-home labuser` | `sudo userdel -r labuser` |
| Create group | `sudo addgroup team` | `sudo groupadd team` |
| Give admin rights | `sudo usermod -aG sudo labuser` | `sudo usermod -aG wheel labuser` |
| See admins | `getent group sudo` | `getent group wheel` |

### 5. Firewall (Day 13)

Ubuntu uses **UFW**; RHEL/Fedora use **firewalld** (`firewall-cmd`). Both are friendly front-ends to the kernel firewall.

| Task | Ubuntu (UFW) | RHEL / Fedora (firewalld) |
|---|---|---|
| Status | `sudo ufw status verbose` | `sudo firewall-cmd --state` and `sudo firewall-cmd --list-all` |
| Turn on | `sudo ufw enable` | `sudo systemctl enable --now firewalld` |
| Allow SSH | `sudo ufw allow ssh` | `sudo firewall-cmd --permanent --add-service=ssh` |
| Allow a port | `sudo ufw allow 8080/tcp` | `sudo firewall-cmd --permanent --add-port=8080/tcp` |
| Remove a rule | `sudo ufw delete allow 8080/tcp` | `sudo firewall-cmd --permanent --remove-port=8080/tcp` |
| Apply changes | (immediate) | `sudo firewall-cmd --reload` |
| Default stance | `sudo ufw default deny incoming` | the default `public` zone already blocks incoming except allowed services |

### 6. Log files (Day 3, Day 10)

| Purpose | Ubuntu | RHEL / Fedora |
|---|---|---|
| Logins, `sudo`, SSH | `/var/log/auth.log` | `/var/log/secure` |
| General system log | `/var/log/syslog` | `/var/log/messages` |
| Package history | `/var/log/apt/history.log` | `sudo dnf history` |
| Failed logins database | `/var/log/btmp` (`sudo lastb`) | same |
| Login history | `/var/log/wtmp` (`last`) | same |

> **Fedora:** recent releases often have **no** `/var/log/secure` because they log only to the journal. Use `sudo journalctl -t sshd` / `sudo journalctl _COMM=sudo` instead; those work on every distro.

### 7. Security frameworks (extra for AP Cyber)

| | Ubuntu | RHEL / Fedora |
|---|---|---|
| Mandatory access control | **AppArmor** (`sudo aa-status`) | **SELinux** (`getenforce`, `sestatus`) |
| Show security labels | - | `ls -Z`, `ps -eZ`, `id -Z` |
| Temporarily set permissive (testing only!) | - | `sudo setenforce 0` (back to enforcing: `sudo setenforce 1`) |

On RHEL/Fedora, "Permission denied" can sometimes come from **SELinux** even when normal `rwx` permissions look correct. Check with `sudo journalctl -t setroubleshoot` or `sudo ausearch -m avc -ts recent`.

### 8. Networking configuration

| | Ubuntu | RHEL / Fedora |
|---|---|---|
| Config tool | Netplan (`/etc/netplan/`) + NetworkManager on Desktop | NetworkManager (`nmcli`) |
| Show connections | `nmcli connection show` (Desktop) | `nmcli connection show` |
| `ip`, `ss`, `ping`, `dig`, `curl` | same | same |

### Quick "translation" rule

> If an Ubuntu command in this guide fails on RHEL/Fedora, check the 4 usual suspects: **`apt` → `dnf`**, **`sudo` group → `wheel`**, **`ufw` → `firewalld`**, and **log path `auth.log` → `secure`** (or use `journalctl`). Each day's file also has a short "🧩 RHEL/Fedora" note wherever commands differ.

---

## Golden rules (read these once, remember forever)

1. **Only practice on systems you own or have written permission to test.** Scanning or attacking other people's computers is illegal, even "just to see". In this guide you only scan your **own lab machine** (and `scanme.nmap.org`, which the Nmap project explicitly allows for light testing).
2. **Read a command before you run it.** Especially anything with `sudo` or `rm`.
3. **Linux is case-sensitive.** `File.txt` and `file.txt` are different files.
4. **There is no Recycle Bin.** Deleted with `rm` means gone.
5. **Take notes.** Keep a notebook of commands you learned and what they do.
6. **Use `man <command>` or `<command> --help`** when stuck. Professionals do this daily.

---

## Tips for typing in the terminal

* **Tab** auto-completes file and command names. Press it often.
* **Up / Down arrows** scroll through previous commands.
* **Ctrl + C** stops a running command.
* **Ctrl + L** (or `clear`) clears the screen.
* **Pasting**: In the Ubuntu terminal use **Ctrl + Shift + V**. In Windows Terminal, **Ctrl + V** or right-click works.
* When you type a **password** in Linux, **nothing appears on screen** (no dots, no stars). This is normal: type it and press Enter.

---

## Where to practice after the 16 days (all free)

* **OverTheWire - Bandit**: a game that teaches Linux commands level by level. https://overthewire.org/wargames/bandit/
* **TryHackMe - Pre-Security / Linux Fundamentals** (guided rooms). https://tryhackme.com
* **picoCTF**: beginner-friendly cybersecurity competitions for students. https://picoctf.org
* **Linux Journey**: a gentle Linux tutorial. https://linuxjourney.com

---

## A note on the AP Cybersecurity course

This guide teaches the **Linux skills underneath** cybersecurity: navigating a system, managing users and permissions, reading logs, networking, encryption, and hardening. Keep the official College Board AP Cybersecurity course description handy and, as each day connects to a topic in class, jot the link in your notes (for example, *Day 6 permissions → access control*; *Day 12 hashing → data integrity*).
