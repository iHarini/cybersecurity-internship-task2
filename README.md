# Task 2: Network Security and Scanning

**Harini M**, ApexPlanet Cybersecurity and Ethical Hacking Internship

## Objective
Practise reconnaissance, port and vulnerability scanning, traffic analysis and basic firewall rules.

## Lab
| Role | System | IP |
| --- | --- | --- |
| Scanner | Kali Linux | 192.168.56.104 |
| Target | Metasploitable2 | 192.168.56.103 |

VirtualBox host-only network. All scanning was done on my own lab machines.

**Tools:** Nmap 7.99, Netcat, Nessus Essentials, Wireshark, hping3, iptables

## Reconnaissance
- Passive: Whois, Nslookup, Google dorking and Shodan on `example.com`
- Ping sweep of 192.168.56.0/24: 4 live hosts
- Banner on port 21: `220 (vsFTPd 2.3.4)`

## Scan analysis

### TCP
23 open ports out of the 1,000 default ports scanned.

| Group | Ports | Why it matters |
| --- | --- | --- |
| Root shell | 1524 | Gives direct root access |
| Cleartext and legacy login | 21, 23, 512, 513, 514, 2121 | FTP, Telnet and r-services are unsafe on untrusted networks |
| File sharing | 139, 445, 2049 | Samba and NFS can expose files |
| Databases | 3306, 5432 | Should not be open to the whole network |
| Remote display | 5900, 6000 | VNC and X11 should be restricted (X11 denied access) |
| Web and application | 80, 8009, 8180 | Old Apache, AJP and Tomcat services |
| Other | 22, 25, 53, 111, 1099, 6667 | SSH, mail, DNS, RPC, Java RMI and IRC |

### UDP (top 100 ports)
- Open: 53, 111, 137, 2049
- Open or filtered: 68, 69, 138

### Vulnerability scan (Nessus, unauthenticated)
| Critical | High | Medium | Low | Info |
| --- | --- | --- | --- | --- |
| 9 | 6 | 24 | 8 | 136 |

Nessus Essentials was used because the OpenVAS feed import did not complete.

## Traffic analysis
- HTTP request and reply captured
- FTP username and password visible in plain text
- DNS queries and a capped SYN burst generated for capture

## Firewall (iptables on the target)
| Rule | Packets matched |
| --- | --- |
| Allow TCP 22 | 2 |
| Drop TCP 23 | 2 |
| Drop repeated SYNs from one source | 1,749 |

## Recommendations
1. Remove the root shell on port 1524
2. Disable Telnet, FTP and r-services; use SSH and SFTP
3. Upgrade the operating system and old services
4. Restrict databases, NFS, VNC and X11 with a default-deny firewall
5. Scan again after each fix

## Repository contents
- `report.pdf`: full report
- `scans/`: Nmap output
- `screenshots/`: evidence
- `captures/`: Wireshark capture
