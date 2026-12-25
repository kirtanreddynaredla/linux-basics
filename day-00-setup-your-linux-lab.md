# Day 0 - Set Up Your Linux Lab

**Time:** 30-60 minutes (mostly waiting for downloads)

## Goal
By the end of today you will have a working Ubuntu Linux terminal and know how to open it, type a command, and close it.

## What is Linux?
* **Linux** is a free, open-source operating system (like Windows or macOS).
* **Ubuntu** is a popular *distribution* ("distro") of Linux. Others: Debian, Fedora, Kali (used for security testing).
* The **terminal** (also "shell" or "command line") is a window where you type commands instead of clicking.
* The shell we use is **bash**.

🔐 **Why this matters for security:** Most web servers, cloud systems, routers and security tools run Linux. Security professionals spend much of their day in a terminal.

---

## Choose ONE option

### Option A - Virtual Machine with VirtualBox (recommended)

A virtual machine (VM) is a "computer inside your computer". If you break it, you just delete it. This is the safest way to practice security.

1. Download **VirtualBox**: https://www.virtualbox.org/wiki/Downloads → *Windows hosts*. Install with the default options.
2. Download **Ubuntu 24.04 LTS Desktop ISO**: https://ubuntu.com/download/desktop
3. Open VirtualBox → **New**:
   * Name: `ubuntu-lab`
   * ISO Image: choose the Ubuntu ISO you downloaded
   * Tick **Skip Unattended Installation** (so you choose your own username/password)
   * Memory: **4096 MB** (2048 MB minimum) • CPUs: **2** • Disk: **25 GB**
4. Click **Start** and follow the Ubuntu installer (*Install Ubuntu* → defaults are fine). Choose a username (for example `student`) and a password **you will remember**.
5. After installation, reboot, log in, and open the terminal: press **Ctrl + Alt + T**.

### Option B - WSL2 on Windows 11 (quickest)

WSL (Windows Subsystem for Linux) runs Ubuntu inside Windows.

1. Click Start, type **PowerShell**, right-click → **Run as administrator**.
2. Paste this and press Enter:

```powershell
wsl --install -d Ubuntu-24.04
```

3. **Restart** the computer if asked. After restart, an Ubuntu window opens and asks you to create a **username** and **password**. (Remember: typing a password shows nothing on screen.)
4. To open Linux later: Start → type **Ubuntu** → Enter, or open **Windows Terminal** and pick *Ubuntu*.

🪟 **WSL note:** Days 7 and 13 (services and firewall) work best in a real VM. They include workarounds, but if something does not work in WSL, switch to Option A.

---

## Your first commands

Type each command, then press **Enter**.

### 1. Who am I?
```bash
whoami
```
Expected output (your username will differ):
```
student
```
**Explanation:** Prints the name of the user you are logged in as.

### 2. What is this computer called?
```bash
hostname
```
Expected output:
```
ubuntu-lab
```

### 3. What is today's date and time?
```bash
date
```
Expected output:
```
Fri Dec 25 10:15:42 UTC 2026
```

### 4. What Linux version is this?
```bash
cat /etc/os-release
```
Expected output (shortened):
```
PRETTY_NAME="Ubuntu 24.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
...
```
**Explanation:** `cat` prints the contents of a file. `/etc/os-release` is a file that describes the operating system.

### 5. Print some text
```bash
echo "Hello, Linux! I am learning cybersecurity."
```
Expected output:
```
Hello, Linux! I am learning cybersecurity.
```
**Explanation:** `echo` prints whatever you give it. You will use it a lot.

### 6. Clear the screen
```bash
clear
```

---

## Understanding the prompt

When you open the terminal you will see something like:

```
student@ubuntu-lab:~$
```

| Part | Meaning |
|---|---|
| `student` | the user you are logged in as |
| `@` | "at" |
| `ubuntu-lab` | the computer's name |
| `:` | separator |
| `~` | the **current folder** (`~` means your *home* folder) |
| `$` | "ready for a command". (A `#` here means you are the all-powerful **root** user.) |

> In the guide, we write only the command (without the `student@ubuntu-lab:~$` part) so you can copy and paste easily.

---

## Your first `sudo` and update

`sudo` means "run this command as the administrator". It will ask for your password the first time.

```bash
sudo apt update
```
Expected output (shortened):
```
[sudo] password for student:
Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
...
Reading package lists... Done
Building dependency tree... Done
```
**Explanation:** This refreshes the list of available software. We will learn more on Day 11.

Install some tools we will use during the course:
```bash
sudo apt install -y nano curl wget tree net-tools dnsutils traceroute nmap netcat-openbsd zip unzip
```
Expected ending:
```
Setting up nmap (7.94SVN-1build1) ...
Processing triggers for man-db ...
```
(If a package is already installed it will say so; that's fine.)

---

## How to close the terminal
```bash
exit
```
Or press **Ctrl + D**.

---

## ✅ Practice Challenge
1. Open a terminal.
2. Run `whoami`, `hostname`, and `date`.
3. Use `echo` to print your name.
4. Write down the Ubuntu version number from `cat /etc/os-release`.

## ❓ Quick Quiz
1. What does `sudo` do?
2. If you type a password and nothing appears on the screen, is something wrong?
3. What does the `$` at the end of the prompt mean?

<details><summary>Answers</summary>

1. Runs one command with administrator (root) privileges.
2. No. Linux hides password typing for security.
3. The shell is ready and you are a normal (non-root) user.
</details>

➡️ **Next:** [Day 1 - Terminal Basics and Navigation](day-01-terminal-basics-and-navigation.md)
