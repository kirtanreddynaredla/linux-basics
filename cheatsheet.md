# Linux Cheat Sheet for Cybersecurity (Ubuntu)

> RHEL/Fedora differences: see the [README](README.md#ubuntu-vs-rhel--fedora-command-variations).

## Navigation and help
| Command | Meaning |
|---|---|
| `pwd` | print current folder |
| `ls -lah` | list all files, long format, human sizes |
| `cd DIR` / `cd ..` / `cd ~` / `cd -` | change folder |
| `man CMD` / `CMD --help` | help |
| `history` / `Ctrl+R` | past commands / search |
| `clear` / `Ctrl+L` | clear screen |
| `Tab` / `Ctrl+C` | autocomplete / stop command |

## Files and folders
| Command | Meaning |
|---|---|
| `mkdir -p a/b` | make folders |
| `touch f` | create empty file |
| `cp a b` / `cp -r d1 d2` | copy |
| `mv a b` | move / rename |
| `rm f` / `rm -r d` / `rm -i f` | delete (**no undo!**) |
| `cat f` / `less f` / `head -n 5 f` / `tail -n 5 f` / `tail -f f` | view files |
| `nano f` | edit |
| `file f` / `stat f` | info about a file |
| `wc -l f` | count lines |
| `ln -s target link` | symbolic link |

## Searching and text
| Command | Meaning |
|---|---|
| `grep "txt" f` | search (`-i` `-v` `-c` `-n` `-r` `-E`) |
| `grep -oE '[0-9.]+\.[0-9]+' f` | print only the matching part |
| `find / -name "x" 2>/dev/null` | find by name |
| `find DIR -type f -mtime -1` | modified in last day |
| `find / -perm -4000 2>/dev/null` | SUID files |
| `cut -d: -f1 f` | pick column |
| `awk '{print $3}' f` | print 3rd word |
| `sort` / `sort -nr` / `sort -u` | sort |
| `uniq -c` | count duplicates (after sort) |
| `cmd1 \| cmd2` | pipe |
| `> f` / `>> f` / `2>/dev/null` | redirect |
| `diff a b` | compare files |

**Top-attacker pipeline:**
```bash
grep "Failed password" LOG | awk '{print $11}' | sort | uniq -c | sort -nr
```

## Users, groups, privileges
| Command | Meaning |
|---|---|
| `whoami` / `id` / `groups` | who am I |
| `who` / `w` / `last` / `sudo lastb` | login info |
| `sudo CMD` / `sudo -i` / `su - USER` | privilege |
| `sudo adduser U` / `sudo deluser --remove-home U` | create / delete user |
| `sudo usermod -aG G U` | add to group |
| `sudo passwd -l U` / `-u U` / `-S U` | lock / unlock / status |
| `getent group sudo` | members of sudo |
| `/etc/passwd` `/etc/shadow` `/etc/group` `/etc/sudoers` | account files |

## Permissions
| Command | Meaning |
|---|---|
| `ls -l` | show permissions |
| `chmod 600 f` / `chmod u+x f` | change mode |
| `chown user:group f` / `chown -R` | change owner |
| `umask` | default mask |
| r=4 w=2 x=1 | `755` = rwxr-xr-x, `644` = rw-r--r--, `600` = rw------- |

## Processes and services
| Command | Meaning |
|---|---|
| `ps aux` / `pgrep -a NAME` | list processes |
| `top` / `htop` | live monitor |
| `kill PID` / `kill -9 PID` / `pkill NAME` | stop |
| `CMD &` / `jobs` / `fg` / `bg` | background jobs |
| `systemctl status SVC` | status |
| `sudo systemctl start/stop/restart/enable/disable SVC` | control |
| `systemctl list-units --type=service --state=running` | running services |
| `crontab -l` / `crontab -e` | scheduled jobs |

## Networking
| Command | Meaning |
|---|---|
| `ip a` / `hostname -I` | my IP |
| `ip route` | gateway |
| `ping -c 4 HOST` | reachability |
| `sudo ss -tulnp` | listening ports + programs |
| `ss -tn` | active connections |
| `dig NAME +short` / `nslookup NAME` | DNS |
| `traceroute HOST` | path |
| `curl -I URL` | HTTP headers |
| `wget URL` | download |
| `nmap -sV HOST` | scan (**only your own systems!**) |
| `nc -l 4444` / `nc HOST 4444` / `nc -zv HOST PORT` | netcat |
| `sudo tcpdump -i any -c 10` | capture packets |

**Ports:** 21 FTP • 22 SSH • 23 Telnet • 25 SMTP • 53 DNS • 80 HTTP • 110 POP3 • 143 IMAP • 443 HTTPS • 445 SMB • 3306 MySQL • 3389 RDP

## Logs
| Command | Meaning |
|---|---|
| `sudo tail -f /var/log/auth.log` | live auth log (🧩 `/var/log/secure`) |
| `journalctl -u SVC` / `-p err` / `-f` / `--since "1 hour ago"` | journal |
| `journalctl _COMM=sudo` | sudo usage |
| `logger -t TAG "msg"` | write a log line |
| `zcat file.gz` | read rotated logs |

## Packages (Ubuntu)
| Command | Meaning |
|---|---|
| `sudo apt update` | refresh list |
| `sudo apt upgrade -y` | install updates |
| `apt list --upgradable` | pending updates |
| `sudo apt install P` / `remove P` / `purge P` / `autoremove` | manage |
| `apt search W` / `apt show P` / `apt policy P` | inspect |
| `dpkg -l` / `dpkg -L P` / `dpkg -S FILE` | installed / files / owner |
| 🧩 RHEL/Fedora | `dnf upgrade`, `dnf install P`, `dnf remove P`, `rpm -qa` |

## Crypto and integrity
| Command | Meaning |
|---|---|
| `sha256sum f` / `sha256sum -c f.sha256` | hash / verify |
| `echo -n "x" \| sha256sum` | hash text |
| `base64` / `base64 -d` | encode / decode (not encryption!) |
| `openssl enc -aes-256-cbc -pbkdf2 -salt -in f -out f.enc` | encrypt |
| `openssl enc -d -aes-256-cbc -pbkdf2 -in f.enc -out f` | decrypt |
| `openssl rand -hex 16` | random key |
| `openssl genpkey -algorithm RSA -out private.pem -pkeyopt rsa_keygen_bits:2048` | RSA key |

## SSH and firewall
| Command | Meaning |
|---|---|
| `ssh user@host` | remote login |
| `ssh-keygen -t ed25519` / `ssh-copy-id user@host` | key auth |
| `scp f user@host:/path` | secure copy |
| `sudo sshd -t` / `sudo sshd -T` | test / show SSH config |
| `sudo ufw status verbose` | firewall status |
| `sudo ufw default deny incoming` / `sudo ufw allow ssh` / `sudo ufw enable` | basic setup |
| `sudo ufw allow 80/tcp` / `sudo ufw deny from IP` / `sudo ufw limit ssh` | rules |
| 🧩 RHEL/Fedora | `sudo firewall-cmd --list-all`, `--add-service=ssh --permanent`, `--reload` |

## Archives
| Command | Meaning |
|---|---|
| `tar -czvf a.tar.gz DIR` | create |
| `tar -xzvf a.tar.gz -C DEST` | extract |
| `tar -tzvf a.tar.gz` | list |
| `zip -r a.zip DIR` / `unzip a.zip` | zip |

## Bash scripting
```bash
#!/bin/bash
NAME="$1"
if [ -z "$NAME" ]; then echo "Usage: $0 name"; exit 1; fi
for i in 1 2 3; do echo "$NAME $i"; done
```
`chmod +x script.sh && ./script.sh Alex`

## Security mindset
* **CIA triad:** Confidentiality, Integrity, Availability
* **Least privilege:** give only the access needed
* **Defence in depth:** many layers (updates + firewall + strong auth + logging)
* **Default deny:** block everything, allow what's needed
* **Always have authorization before you test or scan**
