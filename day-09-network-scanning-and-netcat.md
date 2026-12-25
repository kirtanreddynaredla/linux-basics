# Day 9 - Network Scanning and Netcat (Ethical, Lab-Only)

**Time:** 60 minutes

## Goal
Use **nmap** to discover open ports and services on **your own** machine, and use **netcat** to understand how network connections work.

## ⚖️ Read this first: authorization

> Scanning computers you do **not** own, or do not have **written permission** to test, can be illegal (for example under the U.S. Computer Fraud and Abuse Act) and can get you banned by your school or internet provider.
>
> **Today you may scan only:**
> * `localhost` / `127.0.0.1` (your own lab machine), and
> * `scanme.nmap.org`: a server the Nmap project provides for **light, occasional** testing. Do not scan it repeatedly or aggressively.
>
> Not allowed: school/work networks, neighbours, websites, or other people's home Wi-Fi devices.

"Authorization" and "scope" are core ideas in professional cybersecurity (penetration testing rules of engagement).

🔐 **Why this matters for security:** Defenders scan their *own* systems to see what an attacker would see, then close what isn't needed.

---

## 1. Install the tools
```bash
sudo apt install -y nmap netcat-openbsd
nmap --version
```
```
Nmap version 7.94SVN ( https://nmap.org )
```
🧩 **RHEL/Fedora:** `sudo dnf install -y nmap nmap-ncat`.

## 2. Create something to scan

Open a **second terminal** (a new window/tab) and start a tiny web server on port 8080:
```bash
cd ~/lab
python3 -m http.server 8080
```
```
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```
Leave it running. Go back to your **first terminal**.

## 3. Your first scan

```bash
nmap localhost
```
Expected output:
```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-25 12:30 UTC
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00010s latency).
Other addresses for localhost (not scanned): ::1
Not shown: 998 closed tcp ports (conn-refused)
PORT     STATE SERVICE
22/tcp   open  ssh
8080/tcp open  http-proxy

Nmap done: 1 IP address (1 host up) scanned in 0.05 seconds
```
(`22/tcp open ssh` only appears if the SSH server is installed/running. Port 8080 should be there.)

**Explanation:**
* By default nmap checks the **1000 most common** ports.
* **STATE**: `open` (a program answers), `closed` (reachable but nothing listening), `filtered` (a firewall is blocking/hiding it).

## 4. Useful nmap options

| Command | Meaning |
|---|---|
| `nmap -p 8080 localhost` | scan one port |
| `nmap -p 1-1024 localhost` | scan a range |
| `nmap -p- localhost` | scan **all** 65535 ports (slower) |
| `nmap -sV localhost` | detect **service versions** |
| `nmap -O localhost` | guess the operating system (needs sudo) |
| `nmap -A localhost` | aggressive: version + OS + scripts |
| `nmap -v localhost` | verbose |
| `nmap -oN scan.txt localhost` | save results to a file |

### Version detection
```bash
nmap -sV -p 8080 localhost
```
Expected output:
```
PORT     STATE SERVICE VERSION
8080/tcp open  http    SimpleHTTPServer 0.6 (Python 3.12.3)
```
You just identified the **exact software and version**, which is what attackers use to look up known vulnerabilities (CVEs), and what defenders use to know what to patch.

### All ports
```bash
sudo nmap -p- localhost
```
(Takes a few seconds. Compare with `sudo ss -tulnp` from Day 8. They should agree!)

### Save a report
```bash
nmap -sV -oN ~/lab/my_scan.txt localhost
cat ~/lab/my_scan.txt
```

### Scan your own IP address as other machines see it
```bash
nmap $(hostname -I | awk '{print $1}')
```
Ports open here but **not** on `localhost` are the ones listening for the network (a service bound only to `127.0.0.1` will not appear).

### The permitted practice target (once only, lightly)
```bash
nmap -p 22,80,443 scanme.nmap.org
```
```
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.075s latency).

PORT    STATE  SERVICE
22/tcp  open   ssh
80/tcp  open   http
443/tcp closed https
```
(The real results may differ.)

## 5. Scanning your whole lab network (ONLY a network you own)

```bash
nmap -sn 192.168.1.0/24
```
`-sn` = "ping scan": lists which hosts are alive, nothing more. `/24` means addresses `.0` to `.255`. **Only run this on your own home network with the owner's permission, and never at school/work.** On a VirtualBox NAT, you will only see your own VM.

## 6. Netcat - the "Swiss Army knife" of networking

### A. Make two terminals talk to each other
**Terminal A (stop the python server first with Ctrl + C):** listen on port 4444
```bash
nc -l 4444
```
**Terminal B:** connect to it
```bash
nc localhost 4444
```
Type `hello from B` in terminal B → it appears in terminal A. Type back in A. Press **Ctrl + C** to end both.

**Explanation:** `-l` means **l**isten. You've just built a text chat over TCP, and learned what a "connection" is.

🔐 Attackers use the same idea for **reverse shells**, so unexpected `nc` processes (or listeners in `ss -tulnp`) are suspicious.

### B. Test whether a port is open
```bash
nc -zv localhost 22
nc -zv localhost 4444
```
Expected output:
```
Connection to localhost (127.0.0.1) 22 port [tcp/ssh] succeeded!
nc: connect to localhost (127.0.0.1) port 4444 (tcp) failed: Connection refused
```
(`-z` = just check, don't send data; `-v` = verbose.)

### C. Banner grabbing (what is this service?)
Restart the web server in Terminal A: `python3 -m http.server 8080`. In Terminal B:
```bash
printf 'HEAD / HTTP/1.0\r\n\r\n' | nc localhost 8080
```
Expected output:
```
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Date: Fri, 25 Dec 2026 12:45:00 GMT
Content-type: text/html; charset=utf-8
Content-Length: 1234
```
You asked the server to introduce itself with a manual HTTP request. The `Server:` line is a "banner". Hardening tip: configure servers to hide version details.

### D. Send a file between terminals
Terminal A:
```bash
nc -l 5555 > received.txt
```
Terminal B:
```bash
echo "this file travelled over TCP" | nc localhost 5555
```
Press **Ctrl + C** in A, then:
```bash
cat received.txt
```
```
this file travelled over TCP
```
⚠️ Note that **netcat sends everything unencrypted**. Anyone on the network could read it. That's why SSH/HTTPS exist.

## 7. Clean up
Stop the Python server (**Ctrl + C** in its terminal) and confirm nothing is left listening on those ports:
```bash
ss -tuln | grep -E "8080|4444|5555" || echo "all clean"
```
```
all clean
```

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `nmap HOST` | scan top 1000 ports |
| `nmap -p 80,443 HOST` | specific ports |
| `nmap -p- HOST` | all ports |
| `nmap -sV HOST` | service versions |
| `nmap -sn NET/24` | find live hosts only |
| `nmap -oN file HOST` | save output |
| `nc -l PORT` | listen |
| `nc HOST PORT` | connect |
| `nc -zv HOST PORT` | test port |

---

## ✅ Practice Challenge
1. Start a web server on port 9000 (`python3 -m http.server 9000`). Use nmap to confirm it's open and identify its version.
2. Close the server and scan again. What changed in the `STATE`?
3. Use `ss` to find which program owns port 9000 *before* you close it.
4. Write one sentence on why you must have permission before scanning.

<details><summary>Answers</summary>

```bash
python3 -m http.server 9000          # in terminal A
nmap -sV -p 9000 localhost           # open ... SimpleHTTPServer
sudo ss -tlnp | grep 9000            # users:(("python3",pid=...))
# Ctrl+C in terminal A, then:
nmap -p 9000 localhost               # closed
```
4. Scanning can be illegal and disruptive; permission defines what is "in scope" and protects both you and the owner.
</details>

## ❓ Quick Quiz
1. What does `filtered` mean in an nmap result?
2. Why is service version information valuable to an attacker *and* a defender?
3. What does `nc -l 4444` do?
4. Name two places you are allowed to scan in this course.

<details><summary>Answers</summary>

1. A firewall or filter is blocking/hiding the port, so nmap can't tell if it's open.
2. It reveals which known vulnerabilities may apply; defenders use it to find software that needs patching.
3. Listens for a TCP connection on port 4444.
4. `localhost` (your own lab machine) and `scanme.nmap.org` (lightly).
</details>

⬅️ [Day 8](day-08-networking-basics.md) | ➡️ [Day 10 - Logs and Monitoring](day-10-logs-and-monitoring.md)
