# Day 11 - Packages and Patching

**Time:** 45-60 minutes

## Goal
Install, update and remove software with `apt`, check what is installed, and set up automatic security updates.

🔐 **Why this matters for security:** Most successful attacks use **known vulnerabilities** for which a fix already exists. **Patching** (installing updates) is one of the most effective defences there is. Also, every installed program is potential attack surface, so remove what you don't need.

---

## 1. Concepts

* A **package** = software bundled with instructions to install it.
* A **repository** (repo) = an online library of packages maintained by Ubuntu.
* `apt` is the tool that downloads and installs packages and their dependencies. Packages are verified with **cryptographic signatures**, so you know they weren't tampered with.
* A **CVE** (Common Vulnerabilities and Exposures) is a public ID for a known security flaw, e.g. `CVE-2024-3094`.

🧩 **RHEL/Fedora:** the tool is `dnf` (and `rpm`). See the translation table in the [README](README.md#1-packages-and-updates-day-0-day-11).

---

## 2. Update the package list and upgrade

Two steps, and the difference matters:

```bash
sudo apt update
```
Refreshes the **list** of available packages/versions (installs nothing).
```
Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Fetched 1,500 kB in 2s (800 kB/s)
Reading package lists... Done
23 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

See what can be upgraded:
```bash
apt list --upgradable
```
```
Listing... Done
openssl/noble-updates,noble-security 3.0.13-0ubuntu3.4 amd64 [upgradable from: 3.0.13-0ubuntu3.2]
curl/noble-updates,noble-security 8.5.0-2ubuntu10.5 amd64 [upgradable from: 8.5.0-2ubuntu10.2]
...
```
Entries tagged `-security` are **security fixes**.

Install the upgrades:
```bash
sudo apt upgrade -y
```
```
The following packages will be upgraded:
  curl libcurl4t64 openssl ...
23 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
...
```
(Sometimes a restart is needed: `ls /var/run/reboot-required` and `cat /var/run/reboot-required` tell you.)

## 3. Install and remove software

```bash
sudo apt install -y cowsay
cowsay "I patched my system"
```
```
 _____________________
< I patched my system >
 ---------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```
(🧩 on Ubuntu 24.04 `cowsay` lives in `/usr/games`. If `command not found`, run `/usr/games/cowsay "hi"`.)

Remove:
```bash
sudo apt remove -y cowsay           # removes program, keeps config files
sudo apt purge -y cowsay            # removes program AND config files
sudo apt autoremove -y              # removes leftover unneeded dependencies
```

## 4. Search and inspect packages

```bash
apt search "network scanner" 2>/dev/null | head -n 6
apt show nmap
```
Expected `apt show nmap` (shortened):
```
Package: nmap
Version: 7.94+git20230807.3be01efb1+dfsg-3build2
Priority: optional
Section: net
Installed-Size: 4,300 kB
Depends: libc6, libpcre2-8-0, ...
Description: The Network Mapper
```
Is it installed, and which version?
```bash
apt policy nmap
```
```
nmap:
  Installed: 7.94+git20230807...
  Candidate: 7.94+git20230807...
  Version table:
 *** 7.94+git20230807... 500
```
`Installed` vs `Candidate` different? → an update is available.

## 5. What is installed on my system? - `dpkg`

```bash
dpkg -l | wc -l
dpkg -l | grep -i openssh
```
```
... 
ii  openssh-client  1:9.6p1-3ubuntu13  amd64  secure shell (SSH) client, for secure access to remote machines
```
`ii` = installed OK.

Which files did a package install?
```bash
dpkg -L cowsay | head        # (install cowsay again first if you removed it)
```
Which package owns this file?
```bash
dpkg -S /usr/bin/ssh
```
```
openssh-client: /usr/bin/ssh
```
How many packages did I add manually?
```bash
apt-mark showmanual | wc -l
```

📜 **History of installs/updates** (great for forensics: "what changed?"):
```bash
grep -E "Start-Date|Commandline" /var/log/apt/history.log | tail -n 6
```
```
Start-Date: 2026-12-25  12:40:11
Commandline: apt install -y cowsay
Start-Date: 2026-12-25  12:41:30
Commandline: apt remove -y cowsay
```

## 6. Automatic security updates

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```
Choose **Yes** in the dialog. Check that it's enabled:
```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```
Expected output:
```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```
(`"1"` = once a day.)
Do a practice run that changes nothing:
```bash
sudo unattended-upgrade --dry-run --debug 2>&1 | tail -n 5
```
```
Allowed origins are: o=Ubuntu,a=noble, o=Ubuntu,a=noble-security, ...
No packages found that can be upgraded unattended and no pending auto-removals
```
🧩 **RHEL/Fedora:**
```bash
sudo dnf install -y dnf-automatic
sudo systemctl enable --now dnf-automatic.timer
```

## 7. Is my Ubuntu version still supported?
```bash
lsb_release -a
```
```
Distributor ID:	Ubuntu
Description:	Ubuntu 24.04.1 LTS
Release:	24.04
Codename:	noble
```
**LTS** = Long Term Support (5 years of security updates). Running an **end-of-life** version means **no more security fixes**, a serious risk.

Check the kernel and whether a reboot is pending:
```bash
uname -r
[ -f /var/run/reboot-required ] && echo "REBOOT NEEDED" || echo "No reboot needed"
```

## 8. Installing from other sources (be careful)

| Source | Risk |
|---|---|
| Official Ubuntu repos (`apt`) | lowest; signed and reviewed |
| PPAs / third-party repos | medium; you trust the maintainer |
| `snap`, `flatpak` | sandboxed; check the publisher |
| Downloading `.deb` files by hand | verify the checksum (Day 12) |
| `curl ... \| bash` scripts | **highest**; runs unknown code as you |

⚠️ **Slopsquatting / typosquatting**: attackers publish malicious packages with names that look almost right (e.g., `reqeusts` instead of `requests`). Double-check names before installing.

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `sudo apt update` | refresh package list |
| `apt list --upgradable` | what can be upgraded |
| `sudo apt upgrade -y` | install upgrades |
| `sudo apt install PKG` | install |
| `sudo apt remove PKG` / `purge PKG` | remove |
| `sudo apt autoremove` | clean unused dependencies |
| `apt search WORD` / `apt show PKG` / `apt policy PKG` | find / inspect |
| `dpkg -l` / `dpkg -L PKG` / `dpkg -S FILE` | installed / files / owner |
| `/var/log/apt/history.log` | install history |

---

## ✅ Practice Challenge
1. How many packages are installed on your machine?
2. Is `telnet` installed? (It sends passwords in plain text; it shouldn't be.)
3. Install `tree`... then find out which version you got and what files it installed.
4. Find the exact command that installed the last package, using the apt history log.

<details><summary>Answers</summary>

```bash
dpkg -l | grep -c "^ii"
dpkg -l | grep -i telnet || echo "telnet not installed"
sudo apt install -y tree; apt policy tree; dpkg -L tree
grep Commandline /var/log/apt/history.log | tail -n 1
```
</details>

## ❓ Quick Quiz
1. What is the difference between `apt update` and `apt upgrade`?
2. Why remove software you don't use?
3. What does LTS mean?
4. What is a CVE?

<details><summary>Answers</summary>

1. `update` refreshes the list of what's available; `upgrade` installs newer versions.
2. Less software = fewer vulnerabilities = smaller attack surface.
3. Long Term Support: several years of security updates.
4. A public identifier for a known security vulnerability.
</details>

⬅️ [Day 10](day-10-logs-and-monitoring.md) | ➡️ [Day 12 - Hashing, Encoding and Encryption](day-12-hashing-encoding-and-encryption.md)
