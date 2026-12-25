# Day 8 - Networking Basics

**Time:** 60 minutes

## Goal
Find your IP address, test connectivity, see which ports are open on your machine, look up DNS names, and make web requests from the terminal.

🔐 **Why this matters for security:** Almost every attack travels over a network. To defend a system you must know its addresses, which ports are listening, and who it is talking to.

> If missing, install the tools (see Day 0): `sudo apt install -y net-tools dnsutils traceroute curl wget`
> 🧩 **RHEL/Fedora:** `sudo dnf install -y net-tools bind-utils traceroute curl wget`

---

## 1. Key concepts (read once)

| Term | Meaning | Example |
|---|---|---|
| **IP address** | the address of a device on a network | `192.168.1.25` |
| **Private IP** | used inside homes/offices (not routable on the internet): `10.x.x.x`, `172.16-31.x.x`, `192.168.x.x` | `192.168.1.25` |
| **Loopback** | the machine talking to itself | `127.0.0.1` (`localhost`) |
| **MAC address** | hardware address of a network card | `08:00:27:ab:cd:ef` |
| **Gateway / router** | the door to other networks | `192.168.1.1` |
| **DNS** | the "phone book" that turns names into IPs | `example.com → 93.184.x.x` |
| **Port** | a numbered "door" on a machine (0-65535) for a service | `22` |
| **TCP** | reliable, connection-based protocol (web, SSH) | |
| **UDP** | fast, connectionless protocol (DNS, video) | |

### Common ports to memorize

| Port | Service | Notes |
|---|---|---|
| 20/21 | FTP | insecure, plain text |
| 22 | SSH | secure remote login |
| 23 | Telnet | insecure, plain text |
| 25 | SMTP | email sending |
| 53 | DNS | name lookups |
| 80 | HTTP | web (unencrypted) |
| 110 / 143 | POP3 / IMAP | email |
| 443 | HTTPS | web (encrypted) |
| 445 | SMB | Windows file sharing |
| 3306 | MySQL | database |
| 3389 | RDP | Windows remote desktop |

---

## 2. Your network settings - `ip`

```bash
ip a
```
Expected output (shortened):
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 ...
    inet 127.0.0.1/8 scope host lo
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    link/ether 08:00:27:ab:cd:ef brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3
```
**Explanation:**
* `lo` = loopback.
* `enp0s3` (or `eth0`, `ens33`) = your network card.
* `inet 10.0.2.15/24` = your IP address. The `/24` is the **subnet mask** (means the first 24 bits are the network: `255.255.255.0`).
* `link/ether` = MAC address.
  (VirtualBox NAT gives `10.0.2.15`. A home network usually gives `192.168.x.x`.)

Just the IP:
```bash
hostname -I
```
```
10.0.2.15
```

Routing table / default gateway:
```bash
ip route
```
```
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
```
`default via ...` is your **gateway**.

DNS server in use:
```bash
resolvectl status | grep "DNS Servers"
```
```
Current DNS Server: 10.0.2.3
       DNS Servers: 10.0.2.3
```
(Older style: `cat /etc/resolv.conf`.)

The older `ifconfig` command (from `net-tools`) still works:
```bash
ifconfig
```

## 3. Is it reachable? - `ping`

```bash
ping -c 4 127.0.0.1
```
```
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.040 ms
...
--- 127.0.0.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3050ms
```
`-c 4` = send 4 pings (otherwise it never stops; press **Ctrl + C**).

Test the gateway, then the internet:
```bash
ping -c 4 $(ip route | awk '/default/ {print $3}')
ping -c 4 8.8.8.8
ping -c 4 example.com
```
Troubleshooting ladder:

| Result | Meaning |
|---|---|
| 127.0.0.1 fails | network software broken |
| gateway fails | problem on your local network / cable / Wi-Fi |
| `8.8.8.8` works but `example.com` fails | **DNS** problem |
| everything works | network is fine |

Some firewalls block ping (ICMP), so "no reply" doesn't always mean "down".

## 4. What ports are open on MY machine? - `ss`

```bash
ss -tuln
```
Expected output (example):
```
Netid State  Recv-Q Send-Q  Local Address:Port   Peer Address:Port
udp   UNCONN 0      0       127.0.0.53%lo:53          0.0.0.0:*
tcp   LISTEN 0      4096    127.0.0.53%lo:53          0.0.0.0:*
tcp   LISTEN 0      128           0.0.0.0:22          0.0.0.0:*
tcp   LISTEN 0      128              [::]:22             [::]:*
```
Options: `-t` TCP, `-u` UDP, `-l` **l**istening, `-n` show **n**umbers, not names.

Add the **program** using each port (needs sudo):
```bash
sudo ss -tulnp
```
```
tcp   LISTEN 0   128   0.0.0.0:22   0.0.0.0:*   users:(("sshd",pid=812,fd=3))
```

How to read **Local Address**:
* `127.0.0.1:631` → only **this computer** can connect (safe).
* `0.0.0.0:22` or `[::]:22` → **anyone on the network** can connect (exposed).

Active connections right now:
```bash
ss -tn
```
```
State  Recv-Q Send-Q  Local Address:Port    Peer Address:Port
ESTAB  0      0         10.0.2.15:43210   142.250.80.46:443
```

🔐 Run `sudo ss -tulnp` regularly. Any port you don't recognize needs an explanation.

## 5. DNS lookups - `dig`, `nslookup`, `host`

```bash
nslookup example.com
```
```
Server:		127.0.0.53
Address:	127.0.0.53#53

Non-authoritative answer:
Name:	example.com
Address: 93.184.215.14
```
(The real IP may differ.)

```bash
dig example.com +short
```
```
93.184.215.14
```
More record types:
```bash
dig example.com MX +short       # mail servers
dig example.com NS +short       # name servers
dig example.com TXT +short      # text records (SPF, verification)
dig -x 8.8.8.8 +short           # reverse lookup
```
```
dns.google.
```

The local "phone book" (checked before DNS):
```bash
cat /etc/hosts
```
```
127.0.0.1 localhost
127.0.1.1 ubuntu-lab
```
🔐 Malware sometimes edits `/etc/hosts` to redirect a bank's name to a fake server.

## 6. Following the path - `traceroute`

```bash
traceroute -m 8 example.com
```
```
traceroute to example.com (93.184.215.14), 8 hops max, 60 byte packets
 1  _gateway (10.0.2.2)  0.5 ms  0.4 ms  0.4 ms
 2  192.168.1.1 (192.168.1.1)  2.1 ms  2.0 ms  2.0 ms
 3  * * *
```
`* * *` = that router didn't reply (common).

## 7. Web requests from the terminal - `curl` and `wget`

```bash
curl https://example.com
```
```
<!doctype html>
<html>
<head>
    <title>Example Domain</title>
...
```
Only the headers:
```bash
curl -I https://example.com
```
```
HTTP/2 200
content-type: text/html; charset=UTF-8
server: ECS (...)
...
```
Common HTTP status codes: **200** OK • **301/302** redirect • **403** forbidden • **404** not found • **500** server error.

Download a file:
```bash
wget https://example.com -O example.html
ls -l example.html
```
```
-rw-rw-r-- 1 student student 1256 Dec 25 12:10 example.html
```
```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```
```
200
```

🔐 **Never** run `curl ... | sudo bash` from a site you don't fully trust: it executes whatever the server sends with root power.

## 8. Bonus: peek at network traffic - `tcpdump`

```bash
sudo apt install -y tcpdump
sudo tcpdump -i any -c 5 port 53
```
In **another terminal**, run `dig example.com`. You will see something like:
```
10:55:01.123 IP ubuntu-lab.45123 > _gateway.domain: 12345+ A? example.com. (29)
10:55:01.140 IP _gateway.domain > ubuntu-lab.45123: 12345 1/0/1 A 93.184.215.14 (45)
```
You are literally watching your computer ask DNS where `example.com` is. Only capture traffic on networks you own.

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `ip a` / `hostname -I` | my IP address |
| `ip route` | gateway/routes |
| `ping -c 4 HOST` | test connectivity |
| `ss -tuln` / `sudo ss -tulnp` | listening ports (+ programs) |
| `ss -tn` | active connections |
| `dig NAME +short` / `nslookup NAME` | DNS lookup |
| `traceroute HOST` | path to a host |
| `curl -I URL` | HTTP headers |
| `wget URL` | download |
| `cat /etc/hosts` | local name overrides |

---

## ✅ Practice Challenge
1. Find your IP address and your default gateway.
2. Prove your DNS is working by looking up `wikipedia.org`.
3. List all TCP ports your machine is listening on, and which are reachable from *outside* (not `127.0.0.1`).
4. Use `curl` to print only the HTTP status code of `https://example.com`.

<details><summary>Answers</summary>

```bash
hostname -I; ip route | grep default
dig wikipedia.org +short
sudo ss -tlnp
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```
</details>

## ❓ Quick Quiz
1. What is `127.0.0.1`?
2. What port does HTTPS use? SSH?
3. What is the risk of a service listening on `0.0.0.0`?
4. If `ping 8.8.8.8` works but `ping example.com` fails, what is broken?

<details><summary>Answers</summary>

1. The loopback address, meaning "this computer".
2. 443; 22.
3. It accepts connections from any network interface, so other machines can reach it.
4. DNS.
</details>

⬅️ [Day 7](day-07-processes-and-services.md) | ➡️ [Day 9 - Network Scanning and Netcat](day-09-network-scanning-and-netcat.md)
