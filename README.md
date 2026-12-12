# Task 1: Local Network Port Scan

## Objective
Discover open ports on devices in my local network using Nmap.

## Tools
Kali Linux, Nmap, Wireshark (optional)

## Method
1. Found my network range with `ip a`
2. Ran a TCP SYN scan: `sudo nmap -sS <network-range>/24`
3. Noted live hosts and open ports
4. Researched the services behind each port
5. Redacted IP and MAC addresses before publishing

## Findings
| Host | Open port | Service | Risk |
|---|---|---|---|
| x.x.x.1 | 80/tcp | HTTP | Router admin page, default credentials risk |
| x.x.x.1 | 53/tcp | DNS | Misconfiguration can allow abuse |
| x.x.x.20 | 22/tcp | SSH | Brute-force risk if password is weak |

## Recommendations
- Close unused ports
- Use a firewall
- Change default credentials
- Keep services updated

## Note
IP and MAC addresses are redacted for privacy.
