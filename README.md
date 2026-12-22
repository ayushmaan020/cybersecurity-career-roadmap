#### We welcome community contributions, 🤝 Join the community and help improve this project.


# 🛡️ Cybersecurity Career Roadmap
> A complete roadmap to learn Cybersecurity from beginner to advanced level with curated resources, practical labs, tools, career guidance, and hands-on learning paths.
<br>
<img width="1536" height="1024" alt="Cybersecurity Mastery Roadmap: network security, penetration testing, cloud security, SOC analyst, malware analysis and blue teaming" src="https://github.com/user-attachments/assets/0e0db030-915b-430e-a2ab-314e63bcd886" />

<br>
<br>

Hi, I'm Ayushmaan Bhatt, a student of Information Security and pursuing a Bachelor of Computer Applications (2023–2026). I created this repository to enhance my knowledge and help enthusiastic learners understand and explore the field of Information Security.
<br>

## 📌 Table of Contents

**Start here**

- [Introduction](#-introduction)
- [Who Is This For?](#-who-is-this-for)
- [Learning Philosophy](#-learning-philosophy)
- [Legal and Ethical Rules](#%EF%B8%8F-legal-and-ethical-rules)
- [Roadmap Overview](#%EF%B8%8F-roadmap-overview)

**Foundations (everyone)**

- [Prerequisites](#-prerequisites)
- [Networking Fundamentals](#-networking-fundamentals)
- [Linux Fundamentals](#-linux-fundamentals)
- [Programming Fundamentals](#-programming-fundamentals)
- [Web Fundamentals](#-web-fundamentals)
- [Cybersecurity Fundamentals](#-cybersecurity-fundamentals)
- [Choosing the Right Domain](#-choosing-the-right-domain)

**Specialisations (choose one first)**

- [Penetration Testing](#%EF%B8%8F-penetration-testing)
- [Web Application Security](#%EF%B8%8F-web-application-security)
- [Cloud Security](#%EF%B8%8F-cloud-security)
- [SOC & Blue Teaming](#-soc--blue-teaming)
- [Malware Analysis](#-malware-analysis)
- [Reverse Engineering](#-reverse-engineering)
- [Digital Forensics](#-digital-forensics)

**Getting the job**

- [CTF & Practice Platforms](#-ctf--practice-platforms)
- [Certifications](#-certifications)
- [Career Paths](#-career-paths)
- [Build Your Portfolio](#-build-your-portfolio)
- [Get Hired](#-get-hired)
- [Resources](#-resources)
- [Contribution Guidelines](#-contribution-guidelines)
- [License](#-license)

---

## 👋 Introduction

Welcome to the Cybersecurity Career Roadmap, where you can build your cybersecurity skills through a structured, guided learning path. Cybersecurity changes quickly, so you keep learning by studying new technologies and the methods real attackers use.

This roadmap is designed for students, including those from non-IT backgrounds, who want to start from scratch. You need no prior knowledge: everything mandatory is covered in [Prerequisites](#-prerequisites) and the foundation stages.

I believe in self-learning, so you can follow the whole roadmap **without paying for expensive certifications**. Nearly every resource listed here is free or has a useful free tier. The few paid ones are marked 💰.

---

# 🎯 Who Is This For?

- Beginners starting Cybersecurity
- Students pursuing IT / CS / BCA / MCA
- Self-taught learners
- Aspiring Penetration Testers
- SOC Analysts
- Malware Analysts
- Reverse Engineers
- Bug Bounty Hunters
- Security Researchers

---

# 🧠 Learning Philosophy

- **Fundamentals first.** You can't break or defend something you don't understand.
- **Practise more than you watch.** For every hour of video, spend two hours in a terminal or a lab.
- **Struggle before the walkthrough.** Try for 45 to 60 minutes. If you read a solution, redo the lab the next day without it.
- **Write everything down.** Your notes become write-ups, and your write-ups become your portfolio.
- **One domain at a time.** Depth in one area gets you hired faster than a little of everything.
- **Stay ethical and keep learning.** Both are part of the job.

---

# ⚖️ Legal and Ethical Rules

> [!WARNING]
> Only test systems that **you own** or have **clear written permission** to test. Scanning or attacking anything else can be a crime, even if you mean well and cause no damage. In India, for example, unauthorised access falls under Sections 43 and 66 of the Information Technology Act, 2000.

- ✅ Your own VMs, and platforms such as TryHackMe, Hack The Box and PortSwigger Academy
- ✅ Bug bounty programs, **inside their published scope and rules**
- ❌ Your college, your employer, a friend's account or a random website, unless you have written permission
- If you find a real vulnerability, report it privately and don't access more data than you need to prove it.

---

# 🗺️ Roadmap Overview

<img src="images/learning-path.svg" alt="Learning path: five foundation stages, then security fundamentals, then choose one domain out of seven, then portfolio and job applications" width="100%">

Times are rough estimates for 8 to 10 hours of study a week. Go by the **✅ Ready to move on?** checks, not by the calendar.

| Stage | Focus Area | Rough time |
|-------|------------|------------|
| 01 | [Prerequisites](#-prerequisites) | 1 week |
| 02 | [Networking Fundamentals](#-networking-fundamentals) | 4 weeks |
| 03 | [Linux Fundamentals](#-linux-fundamentals) | 3 weeks |
| 04 | [Programming Fundamentals](#-programming-fundamentals) | 6 to 8 weeks |
| 05 | [Web Fundamentals](#-web-fundamentals) | 3 to 4 weeks |
| 06 | [Cybersecurity Fundamentals](#-cybersecurity-fundamentals) | 3 weeks |
| 07 | [Choosing the Right Domain](#-choosing-the-right-domain) | 1 to 2 weeks |
| 08 | [Penetration Testing](#%EF%B8%8F-penetration-testing) | 4 to 6 months |
| 09 | [Web Application Security](#%EF%B8%8F-web-application-security) | 3 to 5 months |
| 10 | [Cloud Security](#%EF%B8%8F-cloud-security) | 3 to 5 months |
| 11 | [SOC & Blue Teaming](#-soc--blue-teaming) | 3 to 4 months |
| 12 | [Malware Analysis](#-malware-analysis) | 4 to 6 months |
| 13 | [Reverse Engineering](#-reverse-engineering) | 4 to 6 months |
| 14 | [Digital Forensics](#-digital-forensics) | 3 to 4 months |

Do stages 01 to 07 in order. After that, pick **one** of stages 08 to 14.

---

# 🧰 Prerequisites

**Stage 01 · Goal:** set up a safe place to practise and learn how a computer works.

## Topics Covered

- **Computer basics:** what the CPU, RAM, storage and operating system each do
- **Files and processes:** what happens when you run a program
- **Number systems:** binary and hexadecimal, because IP addresses, permissions and malware all use them
- **Virtual machines:** running a second computer safely inside your own
- **Git and GitHub:** where your notes and projects will live

## Build Your Home Lab

<img src="images/home-lab.svg" alt="Home lab: a Kali Linux attack VM, vulnerable web and Linux targets and a monitoring VM, all on an isolated host-only network" width="100%">

1. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads).
2. Download the ready-made [Kali Linux VM](https://www.kali.org/get-kali/) and import it.
3. Use NAT while you update Kali, then switch to a **host-only network** before you start any vulnerable machine.
4. Take a snapshot called `clean`.

> [!TIP]
> **Slow computer?** With 8 GB of RAM, give Kali 2 GB and run one target at a time. With less, use browser-based labs. You can finish most of this roadmap that way.

## Free Resources

- [Professor Messer: CompTIA A+ course](https://www.professormesser.com/free-a-plus-training/220-1201/220-1201-video/220-1201-training-course/) for hardware and OS basics
- [CS50x by Harvard](https://cs50.harvard.edu/x/), the first few weeks
- [Pro Git book](https://git-scm.com/book/en/v2) and [Learn Git Branching](https://learngitbranching.js.org/)

**✅ Ready to move on?**

- [ ] I can start, snapshot and restore a VM
- [ ] I can convert `192` to binary and `0xFF` to decimal
- [ ] I have a GitHub repository for my notes

---

# 🌐 Networking Fundamentals

**Stage 02 · Goal:** explain how data travels from one computer to another, and see it happen in Wireshark.

<img src="images/osi-vs-tcpip.svg" alt="The seven OSI layers with example protocols and attacks, mapped to the four TCP/IP layers" width="100%">

## Topics Covered

| Topic | What you should understand |
|-------|----------------------------|
| OSI Model | The seven layers, and which layer a problem or attack belongs to |
| TCP/IP Model | The four layers used in practice, and the TCP three-way handshake |
| IP Addressing | Public and private IPs, IPv4 and IPv6 |
| Subnetting | What `/24` means, and how many hosts fit in a subnet |
| DNS | How a name becomes an IP; A, AAAA, CNAME, MX, TXT and NS records |
| DHCP | How a device gets its IP address (Discover, Offer, Request, Acknowledge) |
| Routing & Switching | Switches use MAC addresses, routers use IP addresses; NAT, ARP, VLANs |
| VPN | What a tunnel protects, and what it doesn't |
| Firewalls | Allow and deny rules, stateful filtering |
| IDS/IPS | IDS alerts, IPS blocks; signatures and anomalies |
| Network Protocols | HTTP, HTTPS, SSH, FTP, SMTP, SMB, RDP, LDAP |
| Packet Analysis | Filters, following a stream, spotting cleartext passwords |

**Ports worth memorising:** `21` FTP · `22` SSH · `23` Telnet · `25` SMTP · `53` DNS · `80` HTTP · `88` Kerberos · `110` POP3 · `143` IMAP · `389` LDAP · `443` HTTPS · `445` SMB · `1433` MSSQL · `3306` MySQL · `3389` RDP

## Practical Skills

- **Wireshark Basics:** try the filters `dns`, `http`, `ip.addr == 10.0.0.5` and `tcp.flags.syn == 1`
- **Packet Capturing:** capture yourself opening a website, then find the DNS lookup and the TCP handshake
- **Network Troubleshooting:** `ping`, `traceroute`, `ip a`, `ss -tulpn`, `dig`
- **Network Scanning:** scan **your own lab** with Nmap

```bash
nmap -sn 192.168.56.0/24            # which hosts are up?
nmap -sC -sV -oN scan.txt <target>  # default scripts + service versions, saved to a file
nmap -p- <target>                   # all 65,535 TCP ports
```

## Free Resources

- [Professor Messer: Network+ N10-009](https://www.professormesser.com/network-plus/n10-009/n10-009-video/n10-009-training-course/), a full video course
- [Cisco Networking Basics](https://www.netacad.com/courses/networking-basics)
- [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab) for deeper routing and switching
- [Practical Networking](https://www.practicalnetworking.net/) and [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- [Subnetting practice](https://subnettingpractice.com/): 10 questions a day until it is easy
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) and [sample captures](https://wiki.wireshark.org/SampleCaptures)
- [Nmap book](https://nmap.org/book/toc.html), free online

**🔨 Mini project:** capture a web visit in Wireshark and write one page explaining every step, with screenshots.

**✅ Ready to move on?**

- [ ] I can explain what happens between typing a URL and seeing the page
- [ ] I can work out the network, broadcast and host range of `192.168.10.0/26`
- [ ] I can explain the difference between TCP and UDP with examples

---

# 🐧 Linux Fundamentals

**Stage 03 · Goal:** be comfortable living in the terminal.

## Topics Covered

| Topic | Commands and ideas |
|-------|--------------------|
| Linux File System | `/etc` settings, `/var/log` logs, `/home` users, `/tmp` temporary files, `/proc` processes |
| Basic Commands | `ls`, `cd`, `cat`, `less`, `cp`, `mv`, `rm`, `find`, `grep`, `man` |
| Users & Permissions | `chmod`, `chown`, `sudo`, `/etc/passwd`, `/etc/shadow`, SUID and SGID |
| Process Management | `ps aux`, `top`, `kill`, `systemctl`, `journalctl`, cron jobs |
| Package Management | `apt update`, `apt install`, `dpkg -l` |
| Bash Scripting | Variables, loops, `if`, pipes `\|`, redirects `>` `>>` `2>` |
| Networking Commands | `ip`, `ss`, `curl`, `wget`, `nc`, `dig` |
| SSH | Key-based login, `scp`, port forwarding |

<img src="images/linux-permissions.svg" alt="How to read rwxr-xr--: owner has read, write and execute (7), group has read and execute (5), others have read (4)" width="100%">

## Practical Skills

- **Terminal Usage:** use only the terminal for a week for file work
- **Shell Navigation:** Tab completion, `Ctrl+R` history search, `tmux`
- **Automation Basics:** turn anything you type three times into a script

```bash
# Who tried and failed to log in over SSH? (most frequent IPs first)
grep "Failed password" /var/log/auth.log | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' | sort | uniq -c | sort -rn | head
```

## Free Resources

- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/), **the best way to learn Linux for security**
- [Linux Journey](https://labex.io/linuxjourney)
- [The Linux Command Line](https://linuxcommand.org/tlcl.php), a free book
- [explainshell](https://explainshell.com/) to understand any command, and [ShellCheck](https://www.shellcheck.net/) to fix your scripts

**Don't skip Windows.** Most company networks run on it. Learn PowerShell with [PowerShell 101](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/00-introduction) and practise on [Under the Wire](https://underthewire.tech/wargames).

**🔨 Mini project:** a Bash script that reports disk space, logged-in users, listening ports and failed logins.

**✅ Ready to move on?**

- [ ] I finished Bandit up to at least level 20
- [ ] I can explain what `chmod 640 file` does without looking it up
- [ ] I can find every SUID file on a system and say why it matters

---

# 💻 Programming Fundamentals

**Stage 04 · Goal:** read other people's code and write your own small security tools.

## Languages Recommended

| Language | Why you need it | When |
|----------|-----------------|------|
| **Python** | Automation, tools, exploits, parsing logs | First |
| **Bash** | Joining Linux tools together | With Stage 03 |
| **JavaScript** | Understanding XSS and modern websites | With Stage 05 |
| **C** | Memory, exploits, malware, reverse engineering | Before stages 12 and 13 |

## Topics Covered

- **Variables, loops, functions:** the core of every language
- **File handling:** reading logs and wordlists, writing reports
- **APIs:** sending requests and reading JSON with `requests`
- **Networking in Python:** the `socket` module
- **Automation:** `argparse`, `subprocess`, error handling
- **For C:** pointers, arrays, the stack and the heap, and why `strcpy` is dangerous

```python
# A tiny TCP port checker. Run it only against your own lab.
import socket, sys

host = sys.argv[1]
for port in (21, 22, 80, 443, 445, 3306, 3389):
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.settimeout(1)
        if s.connect_ex((host, port)) == 0:
            print(f"{port}/tcp open")
```

## Free Resources

- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/), free to read online
- [CS50P: Programming with Python](https://cs50.harvard.edu/python/)
- [Official Python tutorial](https://docs.python.org/3/tutorial/)
- [The Modern JavaScript Tutorial](https://javascript.info/)
- [Beej's Guide to C](https://beej.us/guide/bgc/) and [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)

**🔨 Mini projects (choose two):**

1. A port scanner with threads and service banners
2. A log analyser that flags brute-force attempts
3. A file integrity checker that uses SHA-256
4. A subdomain finder that reads names from a wordlist

**✅ Ready to move on?**

- [ ] I can write a 100-line Python tool without copying a tutorial
- [ ] I can read an unfamiliar script and explain it line by line
- [ ] Two of my tools are on GitHub with a README

---

# 🌍 Web Fundamentals

**Stage 05 · Goal:** understand how a website works before you try to break one.

<img src="images/web-request-flow.svg" alt="Opening a website: DNS lookup, TCP and TLS connection, HTTP request, database query and response, with the bugs that appear at each point" width="100%">

## Topics Covered

| Topic | What you should understand |
|-------|----------------------------|
| HTTP / HTTPS | Requests and responses, GET and POST, headers, status codes, what TLS protects |
| Cookies & Sessions | How a site remembers you; `HttpOnly`, `Secure` and `SameSite` flags |
| APIs | REST, JSON, GraphQL basics, API keys and tokens |
| Authentication | Passwords, sessions, JWT, OAuth, multi-factor authentication |
| DNS | Subdomains and records, from the website owner's side |
| Frontend Basics | HTML, CSS, JavaScript, the DOM, same-origin policy, CORS |
| Backend Basics | Routes, templates, SQL queries, file uploads |

**Status codes:** `200` OK · `301`/`302` redirect · `400` bad request · `401` not logged in · `403` not allowed · `404` not found · `500` server error

## Free Resources

- [MDN: HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) and [MDN: Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
- [freeCodeCamp](https://www.freecodecamp.org/learn/) or [The Odin Project](https://www.theodinproject.com/)
- [SQLBolt](https://sqlbolt.com/) for SQL in a few hours
- [Flask tutorial](https://flask.palletsprojects.com/en/stable/tutorial/) for building a small app with login
- [OverTheWire: Natas](https://overthewire.org/wargames/natas/) for your first web challenges

**🔨 Mini project:** build a small notes app with sign-up, login and a database. **Keep it.** You will attack and fix it in Stage 09.

**✅ Ready to move on?**

- [ ] I can read a raw HTTP request and explain each header
- [ ] I can write a SQL query with `WHERE` and `JOIN`
- [ ] I can explain the difference between authentication and authorisation

---

# 🔐 Cybersecurity Fundamentals

**Stage 06 · Goal:** learn the language and the thinking that every security role shares.

<img src="images/security-basics.svg" alt="The CIA triad of confidentiality, integrity and availability, and the difference between encoding, encryption and hashing" width="100%">

## Core Concepts

| Concept | In plain words |
|---------|----------------|
| CIA Triad | Confidentiality, integrity, availability: what we protect |
| Threat Modeling | What are we building, what can go wrong, what will we do about it? |
| Risk Management | Risk = how likely × how bad. Fix, accept, transfer or avoid it |
| Encryption Basics | Symmetric (AES, one key) and asymmetric (RSA/ECC, a key pair); TLS uses both |
| Hashing | One-way fingerprints. Store passwords with a slow, salted hash such as Argon2id or bcrypt |
| Authentication | Proving **who you are** |
| Authorization | Deciding **what you may do** |
| Defence in Depth | Several layers, so one failure isn't a disaster |
| Least Privilege | Give only the access that is needed |
| Zero Trust | Verify every request, even from inside the network |

**Terms people mix up:** a *vulnerability* is a weakness, a *threat* is who or what could use it, an *exploit* is the method, and *risk* is the likely damage.

## Frameworks to Recognise

- [MITRE ATT&CK](https://attack.mitre.org/): real attacker techniques, used by both red and blue teams
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework): how organisations manage security
- [CVE](https://www.cve.org/), [NVD](https://nvd.nist.gov/) and [CVSS](https://www.first.org/cvss/): naming and scoring vulnerabilities
- [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog): what is being attacked right now

## Free Resources

- [Professor Messer: Security+ SY0-701](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/), a great overview even if you never take the exam
- [CS50's Introduction to Cybersecurity](https://cs50.harvard.edu/cybersecurity/)
- [Cisco Introduction to Cybersecurity](https://www.netacad.com/courses/introduction-to-cybersecurity)
- [CryptoHack](https://cryptohack.org/) to learn cryptography by solving puzzles

**🔨 Mini project:** choose one recent breach. Write one page: what happened, which ATT&CK techniques were used, and which control would have stopped it.

**✅ Ready to move on?**

- [ ] I can explain why Base64 is not encryption
- [ ] I can draw a simple threat model for my notes app
- [ ] I can look up a CVE and explain its CVSS score

---

# 🧭 Choosing the Right Domain

**Stage 07 · Goal:** pick one direction and commit to it for at least three months.

<img src="images/choose-your-domain.svg" alt="Match what you enjoy to a domain: breaking in, websites, alerts, infrastructure, taking programs apart, or reconstructing events" width="100%">

**Try before you choose.** Spend one evening on each of these:

| Domain | One-evening test |
|--------|------------------|
| Penetration Testing | One easy machine on [Hack The Box Starting Point](https://app.hackthebox.com/starting-point) |
| Web Security | Three "Apprentice" labs on [PortSwigger Academy](https://portswigger.net/web-security) |
| Cloud | Level 1 to 3 of [flAWS](http://flaws.cloud/) |
| SOC & Blue Team | One case on [KC7](https://kc7cyber.com/) or an alert on [LetsDefend](https://letsdefend.io/) |
| Malware / Reversing | One very easy program from [crackmes.one](https://crackmes.one/) |
| Forensics | One easy lab on [CyberDefenders](https://cyberdefenders.org/) |

Which one made you lose track of time? Start there.

> [!NOTE]
> **Thinking about your first job?** Look at job posts in your city before you decide. Defensive roles such as SOC analyst are a common way into the field, and the experience helps if you move to offensive security later.

---

# 🛠️ Penetration Testing

**Stage 08 · Goal:** find and prove weaknesses in networks and systems, then explain how to fix them.

<img src="images/pentest-phases.svg" alt="Penetration testing phases from written scope through recon, enumeration, analysis, exploitation, privilege escalation and post-exploitation to the report" width="100%">

## Phases

| Phase | What you do |
|-------|-------------|
| Reconnaissance | Collect information: domains, subdomains, technologies, people |
| Enumeration | List ports, services, versions, shares and users. **Most stuck moments are missed enumeration** |
| Vulnerability Analysis | Match what you found to known weaknesses and misconfigurations |
| Exploitation | Prove access in a controlled way |
| Privilege Escalation | Go from a normal user to root or administrator |
| Post Exploitation | Show the real impact, pivot if the scope allows it, then clean up |
| Reporting | Clear findings, evidence, risk rating and fixes |

**Learn Active Directory too.** Most internal tests involve it: users and groups, Kerberos, NTLM, Kerberoasting, AS-REP roasting, delegation and attack paths.

## Tools

| Tool | Used for |
|------|----------|
| Nmap | Port and service scanning |
| Burp Suite | Intercepting and testing web traffic |
| Metasploit | Exploits and payloads; learn to do it by hand as well |
| Gobuster / [ffuf](https://github.com/ffuf/ffuf) | Finding hidden files, folders and subdomains |
| Hydra | Testing login passwords where the scope allows it |
| [NetExec](https://www.netexec.wiki/) and [BloodHound](https://bloodhound.specterops.io/) | Active Directory enumeration and attack paths |
| [PEASS-ng](https://github.com/peass-ng/PEASS-ng) | Finding privilege escalation options (LinPEAS, WinPEAS) |
| [SecLists](https://github.com/danielmiessler/SecLists) | Wordlists |

## Free Resources

- [Hack The Box Starting Point](https://app.hackthebox.com/starting-point), [TryHackMe](https://tryhackme.com/) and [VulnHub](https://www.vulnhub.com/) for practice machines
- [HTB Academy](https://academy.hackthebox.com/), where the entry-level modules are free
- [IppSec](https://www.youtube.com/@ippsec) videos, searchable at [ippsec.rocks](https://ippsec.rocks/), and [0xdf's write-ups](https://0xdf.gitlab.io/)
- [Metasploit Unleashed](https://www.offsec.com/metasploit-unleashed/)
- [GTFOBins](https://gtfobins.org/) (Linux), [LOLBAS](https://lolbas-project.github.io/) (Windows) and [HackTricks](https://hacktricks.wiki/en/index.html)
- [GOAD](https://github.com/Orange-Cyberdefense/GOAD), a vulnerable Active Directory lab (needs a powerful PC)
- [Public pentest reports](https://github.com/juliocesarfort/public-pentesting-reports) to learn how professionals write

**🔨 Portfolio project:** solve 20 machines, publish 5 write-ups of **retired** machines, and write one full professional report with an executive summary, findings, CVSS scores and fixes.

**✅ Job-ready check:**

- [ ] I can solve easy machines without a walkthrough
- [ ] I can escalate privileges on both Linux and Windows
- [ ] I can explain a finding to someone who isn't technical

---

# 🕸️ Web Application Security

**Stage 09 · Goal:** find, prove and fix the vulnerabilities that affect real websites and APIs.

<img src="images/sql-injection.svg" alt="SQL injection: a normal login query, an injected query that removes the password check, and the parameterised query that fixes it" width="100%">

## Vulnerabilities

| Vulnerability | In one line | Main fix |
|---------------|-------------|----------|
| SQL Injection | User input becomes part of a database query | Parameterised queries |
| XSS | Attacker's JavaScript runs in a victim's browser | Context-aware output encoding, CSP |
| CSRF | A victim's browser sends a request they didn't intend | CSRF tokens, `SameSite` cookies |
| SSRF | The server is tricked into requesting an internal address | Allow-lists, network restrictions |
| IDOR | Changing an ID shows someone else's data | Check ownership on the server for every request |
| RCE | Attacker runs commands on the server | Never pass input to a shell, patch, sandbox |
| Authentication Bypass | Getting in without valid credentials | Proven auth libraries, MFA, rate limits |
| Business Logic Flaws | Using features in an order nobody expected | Check rules and state on the server |

## Topics Covered

**OWASP Top 10.** The current edition is [2025](https://top10.owasp.org/2025/), and many older guides still show the 2021 list:

| # | Category | # | Category |
|---|----------|---|----------|
| A01 | Broken Access Control | A06 | Insecure Design |
| A02 | Security Misconfiguration | A07 | Authentication Failures |
| A03 | Software Supply Chain Failures | A08 | Software or Data Integrity Failures |
| A04 | Cryptographic Failures | A09 | Security Logging and Alerting Failures |
| A05 | Injection | A10 | Mishandling of Exceptional Conditions |

- **Secure Coding:** use the [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), and learn to spot bugs by reading source code
- **API Security:** study the [OWASP API Security Top 10](https://api-security.owasp.org/) and practise on [crAPI](https://github.com/OWASP/crAPI)
- **AI applications:** read the [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/), including prompt injection

## Free Resources

- [PortSwigger Web Security Academy](https://portswigger.net/web-security), **the main resource for this stage**. Suggested order: SQL injection → authentication → access control → XSS → CSRF → SSRF → file upload → business logic → API testing
- [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)
- [OWASP Juice Shop](https://owasp.org/projects/juice-shop) and [DVWA](https://github.com/digininja/DVWA) to run in your own lab
- [OWASP Web Security Testing Guide](https://owasp.org/projects/web-security-testing-guide), a professional checklist
- [Hacker101](https://www.hacker101.com/) and the [Hacker101 CTF](https://ctf.hacker101.com/)
- [PayloadsAllTheThings](https://swisskyrepo.github.io/PayloadsAllTheThings/) for reference
- [PentesterLab](https://pentesterlab.com/exercises), some exercises free

## Moving into Bug Bounty

1. Finish the PortSwigger Apprentice labs and most of the Practitioner labs.
2. Read disclosed reports on [HackerOne Hacktivity](https://hackerone.com/hacktivity/overview), five a week.
3. Choose **one** program with a wide scope, read its rules twice, and stay on it for a month.
4. Look for access control and logic bugs. Scanners often miss them.
5. Write short reports: steps to reproduce, impact, fix.

Expect duplicates and quiet weeks at the start. It is normal, so don't rely on bug bounty for income while you are learning.

**🔨 Portfolio project:** attack the notes app you built in Stage 05. Document each bug, fix it, and publish the before and after code.

**✅ Job-ready check:**

- [ ] I can find the main vulnerability types by hand, not only with a scanner
- [ ] I can explain the fix for each one in code
- [ ] I can test a web app from start to finish with a checklist

---

# ☁️ Cloud Security

**Stage 10 · Goal:** secure cloud accounts, where one wrong setting can expose everything.

<img src="images/cloud-shared-responsibility.svg" alt="Shared responsibility in IaaS, PaaS and SaaS: your data and access control are always your responsibility" width="100%">

## Platforms

- **AWS:** a good first choice because it has plenty of free security labs
- **Azure:** common in companies that already use Microsoft
- **GCP:** easier to pick up once you know one of the others

Learn one platform well. The ideas carry over.

## Topics Covered

| Topic | What to learn |
|-------|---------------|
| IAM | Users, roles, policies, least privilege, MFA, temporary credentials. **Start here** |
| S3 Security | Block Public Access, bucket policies, encryption, versioning |
| Cloud Misconfigurations | Public storage, open security groups, leaked keys, roles with too much access |
| Cloud Monitoring | GuardDuty, Security Hub, Microsoft Defender for Cloud |
| Logging | CloudTrail, VPC Flow Logs, Azure Activity Log |
| Containers & IaC | Docker, Kubernetes basics, scanning Terraform |

## Free Resources

- [flAWS](http://flaws.cloud/) and [flAWS2](http://flaws2.cloud/): learn AWS mistakes by exploiting them legally
- [The Big IAM Challenge](https://bigiamchallenge.com/)
- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat): a vulnerable AWS setup for your own account
- [AWS Skill Builder](https://skillbuilder.aws/), [Microsoft Learn](https://learn.microsoft.com/en-us/training/) and [Google Skills](https://www.skills.google/)
- [Hacking the Cloud](https://hackingthe.cloud/) and [HackTricks Cloud](https://cloud.hacktricks.wiki/)
- [Prowler](https://github.com/prowler-cloud/prowler) to audit an account

> [!CAUTION]
> Cloud labs can cost real money. Turn on MFA, set a **budget alert** first, and delete everything when you finish.

**🔨 Portfolio project:** build a small AWS setup with Terraform, scan it with Prowler, fix the findings and publish the before and after report.

**✅ Job-ready check:**

- [ ] I can read an IAM policy and say exactly what it allows
- [ ] I can investigate "who deleted this bucket?" with CloudTrail
- [ ] I can explain the shared responsibility model with examples

---

# 🔵 SOC & Blue Teaming

**Stage 11 · Goal:** detect attacks, investigate them and respond calmly.

<img src="images/soc-alert-flow.svg" alt="Life of a SOC alert: logs go into a SIEM, a rule fires, the analyst triages it as a false positive or a real incident, and tuning improves the rules" width="100%">

## Topics Covered

| Topic | What to learn |
|-------|---------------|
| SIEM | Collecting logs, writing searches (SPL, KQL), building dashboards |
| Log Analysis | Windows Event Logs, Sysmon, Linux auth logs, web and firewall logs |
| Incident Response | Prepare, identify, contain, eradicate, recover, learn |
| Threat Hunting | Starting with "what if an attacker did X?" and searching for proof |
| Detection Engineering | Writing and tuning rules, for example in [Sigma](https://sigmahq.io/docs/), mapped to ATT&CK |
| Phishing Analysis | Headers, links, attachments, SPF, DKIM and DMARC |

**Windows event IDs to know:** `4624` logon · `4625` failed logon · `4688` new process · `4672` special privileges · `4720` user created · `7045` new service · `1102` audit log cleared

```spl
index=windows EventCode=4625
| stats count by src_ip, user
| where count > 20
| sort - count
```

*Splunk search: which IPs are failing to log in again and again? Field names depend on your setup.*

## Tools

- **Splunk:** widely used; try the [free courses](https://www.splunk.com/en_us/training/free-courses/overview.html) and [Boss of the SOC](https://bots.splunk.com/)
- **ELK Stack:** Elasticsearch, Logstash and Kibana; [getting started](https://www.elastic.co/getting-started)
- **Wazuh:** free and open source, ideal for a home lab; [quickstart](https://documentation.wazuh.com/current/quickstart.html)
- **[Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon):** detailed Windows logging, with a [good starter config](https://github.com/SwiftOnSecurity/sysmon-config)

## Free Resources

- [LetsDefend](https://letsdefend.io/), [CyberDefenders](https://cyberdefenders.org/) and [Blue Team Labs Online](https://blueteamlabs.online/), all with free content
- [KC7](https://kc7cyber.com/), a detective-style game that teaches KQL
- [Malware-Traffic-Analysis.net](https://www.malware-traffic-analysis.net/training-exercises.html) for real traffic exercises
- [The DFIR Report](https://thedfirreport.com/) for real intrusions explained step by step
- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) and the [SANS Incident Handler's Handbook](https://www.sans.org/white-papers/33901)

**🔨 Portfolio project:** a home SOC. Install Wazuh, connect a Windows VM with Sysmon, run a few [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) tests in that VM, write rules that catch them, and publish your detection notes.

**✅ Job-ready check:**

- [ ] I can triage an alert and write a clear closing note
- [ ] I can tell a brute force from a user who forgot a password
- [ ] I have written and tuned at least five detection rules

---

# 🦠 Malware Analysis

**Stage 12 · Goal:** work out what a malicious file does, and turn that into detections.

**Learn first:** C basics, Windows basics and Stage 13's assembly introduction.

<img src="images/malware-analysis-flow.svg" alt="Malware analysis: triage, static analysis, dynamic analysis in an isolated VM, reverse engineering, then indicators and YARA rules" width="100%">

> [!CAUTION]
> Handle samples **only in an isolated VM**: no shared folders, no shared clipboard, host-only network, snapshot first. Keep samples in password-protected archives. Never upload confidential work files to public sandboxes, because other people may be able to see them.

## Topics Covered

| Topic | What to learn |
|-------|---------------|
| Static Analysis | Hashes, strings, imports, entropy, signs of packing. Nothing runs |
| Dynamic Analysis | Run it in the lab and watch processes, files, registry and network |
| Malware Behavior | Persistence, process injection, command and control, encryption |
| PE Structure | Headers, sections and the import table; see Microsoft's [PE format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format) |
| Sandboxing | Automated reports, and how malware tries to detect a sandbox |

## Tools

- **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)** and **[IDA Free](https://hex-rays.com/ida-free):** disassemblers and decompilers
- **Procmon:** live file, registry and process activity
- **Wireshark:** network traffic
- **[FLARE-VM](https://github.com/mandiant/flare-vm)** (Windows) and **[REMnux](https://remnux.org/)** (Linux): ready-made analysis systems
- **[capa](https://github.com/mandiant/capa)** and **[YARA](https://yara.readthedocs.io/en/latest/):** find capabilities, write detection rules

## Free Resources

- [Malware Unicorn RE101](https://malwareunicorn.org/workshops/re101.html)
- [University of Cincinnati malware analysis course](https://class.malware.re/)
- [ANY.RUN](https://any.run/) and [VirusTotal](https://www.virustotal.com/) for reading existing reports
- [MalwareBazaar](https://bazaar.abuse.ch/): **live samples**, for your isolated lab only
- [OALabs](https://www.youtube.com/@OALABS) on YouTube
- 💰 Book: [Practical Malware Analysis](https://nostarch.com/malware), older but still the classic

**🔨 Portfolio project:** analyse three known, well-documented samples. For each one publish a report with a summary, behaviour, indicators (hashes, domains) and a YARA rule. Don't publish the sample itself.

**✅ Job-ready check:**

- [ ] I can say in 15 minutes whether a file looks suspicious, and why
- [ ] I can recognise a packed file
- [ ] I can write a YARA rule that catches a family without false alarms on clean files

---

# 🔬 Reverse Engineering

**Stage 13 · Goal:** understand a program without its source code.

<img src="images/reverse-engineering.svg" alt="C source compiled to assembly and machine code, and the reverse engineer working back from machine code to meaning" width="100%">

## Topics Covered

| Topic | What to learn |
|-------|---------------|
| Assembly Basics | x86-64 registers, `mov`, `cmp`, `jmp`, `call`, the stack, calling conventions |
| Debugging | Breakpoints, stepping, reading memory and registers |
| Binary Analysis | ELF and PE files, strings, imports, recognising loops and conditions |
| Windows Internals | Processes, threads, DLLs, the Windows API, virtual memory |
| Exploit basics | Buffer overflows, and protections such as ASLR, DEP and stack canaries |

## Tools

- **[x64dbg](https://x64dbg.com/):** Windows debugger
- **[Ghidra](https://github.com/NationalSecurityAgency/ghidra):** free disassembler and decompiler
- **[IDA](https://hex-rays.com/ida-free):** the free version is enough to learn with
- **GDB:** Linux debugger
- **[Compiler Explorer](https://godbolt.org/):** write C, see the assembly instantly. **Use it every day**

## Free Resources

- [OpenSecurityTraining2](https://p.ost2.fyi/), full free courses on assembly and debugging
- [Reverse Engineering for Beginners](https://beginners.re/), a free book
- [pwn.college](https://pwn.college/) for assembly, reversing and exploitation in the browser
- [crackmes.one](https://crackmes.one/) for practice programs, easiest first
- [Microcorruption](https://microcorruption.com/), [Exploit Education](https://exploit.education/) and [ROP Emporium](https://ropemporium.com/)
- [LiveOverflow](https://www.youtube.com/@LiveOverflow) on YouTube

**🔨 Portfolio project:** write 10 small C programs, compile them, and document what each looks like in Ghidra. Then publish write-ups for 5 crackmes.

**✅ Job-ready check:**

- [ ] I can recognise `if`, `for` and a function call in assembly
- [ ] I can follow a program's input through a debugger
- [ ] I can rename functions and variables in Ghidra until the code makes sense

---

# 🧾 Digital Forensics

**Stage 14 · Goal:** find out what happened, prove it, and explain it clearly.

<img src="images/forensics-order.svg" alt="Order of volatility: memory first, then live system state, then disk, then remote logs; followed by collect, hash, copy, analyse, timeline, report" width="100%">

## Topics Covered

| Topic | What to learn |
|-------|---------------|
| Memory Analysis | Processes, network connections and injected code from a RAM image |
| Disk Analysis | File systems, deleted files, registry, browser history, prefetch |
| Log Investigation | Joining events from several systems into one story |
| Timeline Analysis | Putting every artefact in order of time, always in UTC |
| Chain of Custody | Who handled the evidence and when; hashing before and after |

## Tools

- **[Autopsy](https://www.autopsy.com/):** free disk forensics with a GUI
- **[Volatility 3](https://volatility3.readthedocs.io/en/stable/):** memory forensics
- **[Eric Zimmerman's Tools](https://ericzimmerman.github.io/):** Windows artefacts
- **[Plaso](https://plaso.readthedocs.io/en/latest/):** building timelines
- **[SIFT Workstation](https://www.sans.org/tools/sift-workstation/):** a free forensic Linux system

```bash
vol -f memory.raw windows.pslist    # what was running?
vol -f memory.raw windows.netscan   # who was it talking to?
vol -f memory.raw windows.malfind   # any sign of injected code?
```

## Free Resources

- [13Cubed](https://www.youtube.com/@13Cubed) on YouTube, excellent Windows forensics
- [Digital Corpora](https://digitalcorpora.org/) for free disk and memory images
- [CyberDefenders](https://cyberdefenders.org/) for DFIR labs
- [DFIR Training](https://www.dfir.training/), [AboutDFIR](https://aboutdfir.com/) and [SANS posters](https://www.sans.org/posters/)

**🔨 Portfolio project:** investigate one public disk or memory image. Publish a report with a timeline, the evidence, and a conclusion that separates facts from opinions.

**✅ Job-ready check:**

- [ ] I can collect memory and prove the image wasn't changed
- [ ] I can show which program ran, when, and by which user
- [ ] I can build a timeline from three different sources

---

# 🚩 CTF & Practice Platforms

## Recommended Platforms

| Platform | Best for | Level | Cost |
|----------|----------|-------|------|
| [OverTheWire](https://overthewire.org/wargames/bandit/) | Linux and basic web | Beginner | Free |
| [CyLab Security Academy](https://picoctf.org/) (formerly PicoCTF) | First CTF challenges | Beginner | Free |
| [TryHackMe](https://tryhackme.com/) | Guided learning in every area | Beginner | Free tier |
| [PortSwigger Labs](https://portswigger.net/web-security) | Web security | Beginner to expert | Free |
| [Hack The Box](https://www.hackthebox.com/) | Realistic machines | Intermediate | Free tier |
| [Root-Me](https://www.root-me.org/) | Wide range of challenges | All levels | Free tier |
| [CyberDefenders](https://cyberdefenders.org/) | Blue team and forensics | Intermediate | Free tier |
| [pwn.college](https://pwn.college/) | Binary exploitation | Beginner to advanced | Free |
| [CryptoHack](https://cryptohack.org/) | Cryptography | All levels | Free |

**Live events:** [CTFtime](https://ctftime.org/) lists upcoming CTFs. Join as a team, and read other teams' write-ups afterwards. That is where most of the learning happens.

---

# 📜 Certifications

**Certifications are optional.** They can help with HR filters, but labs, projects and write-ups prove skill for free. If you pay for one, choose it by looking at job posts you want, and prefer **practical exams**.

*Details checked in December 2026. Prices and formats change, so confirm on the official page before you pay.*

## Beginner

| Certification | Area | Good to know |
|---------------|------|--------------|
| [CompTIA Security+](https://www.comptia.org/en/certifications/security/v8/) | General | Version SY0-801 launched in November 2026. The older SY0-701 can be taken in English until 11 June 2027 |
| [Google Cybersecurity Certificate](https://grow.google/certificates/cybersecurity/) | General / SOC | A course certificate, not a proctored exam |
| [ISC2 CC](https://www.isc2.org/certifications/cc) | General | The free "One Million" offer closed to new people in May 2026, so ignore older posts that call it free |
| [Microsoft SC-900](https://learn.microsoft.com/en-us/credentials/certifications/security-compliance-and-identity-fundamentals/) | Microsoft security | Concepts only |

## Intermediate

| Certification | Area | Good to know |
|---------------|------|--------------|
| [eJPT](https://ine.com/security/certifications/ejpt-certification) | Pentesting | Entry-level practical exam, valid for 3 years |
| [PJPT](https://certifications.tcm-sec.com/pjpt/) | Internal pentesting | 2 days of testing plus 2 days for the report, one free retake |
| [PNPT](https://certifications.tcm-sec.com/pnpt/) | Network pentesting | 5 days of testing, 2 days for the report, then a live debrief |
| [HTB CPTS](https://academy.hackthebox.com/preview/certifications/htb-certified-penetration-testing-specialist) | Pentesting | Demanding practical exam with a professional report |
| [BSCP](https://portswigger.net/web-security/certification) | Web | Prepared for with PortSwigger's free labs; the exam needs Burp Suite Professional |
| [BTL1](https://www.centri.org/certifications/blue-team-level-1) | SOC | 24-hour incident response exam. Security Blue Team is now called Centri |
| [CEH](https://www.eccouncil.org/train-certify/certified-ethical-hacker-ceh/) | General offensive | Mostly theory in the main exam, but still named in many job posts |

## Advanced

| Certification | Area | Good to know |
|---------------|------|--------------|
| [OSCP / OSCP+](https://www.offsec.com/courses/pen-200/) | Pentesting | 24-hour proctored exam plus report. OSCP doesn't expire; OSCP+ lasts 3 years |
| [CRTO](https://www.zeropointsecurity.co.uk/course/red-team-ops) | Red teaming | Focus on command and control, and Active Directory |
| [OSEP](https://www.offsec.com/courses/pen-300/) | Advanced offensive | 48-hour proctored exam. Take it after OSCP |
| [AWS Security Specialty](https://aws.amazon.com/certification/certified-security-specialty/) | Cloud | Best after real AWS experience |

> [!NOTE]
> Microsoft's Azure Security Engineer certification (AZ-500) retired on 31 August 2026. Its replacement is SC-500, Cloud and AI Security Engineer Associate.

---

# 💼 Career Paths

| Role | What you do all day | Follow stages | Entry level? |
|------|---------------------|---------------|--------------|
| SOC Analyst | Triage alerts, investigate, escalate | 11 | Yes, very common |
| Penetration Tester / VAPT Analyst | Test systems and apps, write reports | 08, 09 | Yes, but competitive |
| Security Engineer | Build and run security tools | 10, 11 | Sometimes |
| Incident Responder | Contain and investigate attacks | 11, 14 | Usually after SOC |
| Cloud Security Engineer | Secure cloud accounts and pipelines | 10 | Usually after cloud or IT work |
| Threat Hunter | Search for attackers that tools missed | 11, 14 | Later |
| Malware Analyst | Take apart malicious files | 12, 13 | Later |
| Reverse Engineer | Study software without source code | 13 | Later |

Explore more roles with the [CyberSeek career pathway](https://www.cyberseek.org/pathway.html) (US data) and the [NICE Framework](https://niccs.cisa.gov/tools/nice-framework).

---

# 📂 Build Your Portfolio

If you don't have certifications or experience, this is your proof.

1. **A clean GitHub profile:** 2 or 3 finished projects are better than 20 empty repositories.
2. **A README for every project:** what it does, why you built it, how to run it, screenshots, what you learned.
3. **Write-ups:** explain *how you thought*, including what failed. Follow each platform's rules on spoilers.
4. **One professional report:** it shows that you can do the part of the job most beginners ignore.
5. **A simple blog or LinkedIn posts:** one useful post every two weeks.

## A Weekly Plan if You Work or Study Full Time

| Day | Plan | Time |
|-----|------|------|
| Monday to Thursday | Learn one topic, then do a small lab on it | 1 hour a day |
| Friday | Rest | – |
| Saturday | A machine, challenge or your project | 3 hours |
| Sunday | Finish, write notes, plan next week | 2 hours |

That is about 9 hours a week. Being regular matters more than long sessions.

---

# 🎤 Get Hired

- **Resume:** one page, projects near the top, links that work. Write results: "Built a Python log analyser that flags brute-force attempts", not "Knows Python".
- **Apply early.** If you meet about 60% of the requirements, apply.
- **Search for more than one title:** SOC Analyst L1, Security Analyst, VAPT Analyst, Junior Penetration Tester, Security Intern, IT Support with security tasks.
- **Meet people:** local OWASP, null or BSides events, Discord groups, CTF teams.

**Questions to practise out loud:**

1. What happens when you type a URL and press Enter?
2. What is the difference between encryption, hashing and encoding?
3. Explain the TCP handshake. What is a SYN flood?
4. What is the difference between stored, reflected and DOM XSS? How do you fix each one?
5. You see 500 failed logins and then one success. What do you do?
6. How would you test a login page?
7. Tell me about a machine or project where you got stuck. How did you get past it?

---

# 📚 Resources

## Learning Resources

**Books**

- [The Linux Command Line](https://linuxcommand.org/tlcl.php) and [Automate the Boring Stuff](https://automatetheboringstuff.com/), both free online
- [Security Engineering](https://www.cl.cam.ac.uk/archive/rja14/book.html) by Ross Anderson, with chapters free on the author's site
- 💰 [Penetration Testing](https://nostarch.com/pentesting) by Georgia Weidman
- 💰 [Bug Bounty Bootcamp](https://nostarch.com/bug-bounty-bootcamp) by Vickie Li
- 💰 [Practical Malware Analysis](https://nostarch.com/malware) by Michael Sikorski and Andrew Honig

**Documentation**

- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP), [Kali Docs](https://www.kali.org/docs/), [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/), [MITRE ATT&CK](https://attack.mitre.org/)

**Labs**

- See [CTF & Practice Platforms](#-ctf--practice-platforms)

**YouTube Channels**

- Beginner: [Professor Messer](https://www.youtube.com/@professormesser), [NetworkChuck](https://www.youtube.com/@NetworkChuck), [David Bombal](https://www.youtube.com/@davidbombal)
- Offensive: [The Cyber Mentor](https://www.youtube.com/@TCMSecurityAcademy), [IppSec](https://www.youtube.com/@ippsec), [NahamSec](https://www.youtube.com/@NahamSec), [PwnFunction](https://www.youtube.com/@PwnFunction)
- Malware, forensics and CTF: [John Hammond](https://www.youtube.com/@_JohnHammond), [OALabs](https://www.youtube.com/@OALABS), [13Cubed](https://www.youtube.com/@13Cubed), [LiveOverflow](https://www.youtube.com/@LiveOverflow)

**Blogs and News**

- [Krebs on Security](https://krebsonsecurity.com/), [BleepingComputer](https://www.bleepingcomputer.com/), [The Hacker News](https://thehackernews.com/), [SANS Internet Storm Center](https://isc.sans.edu/)
- [PortSwigger Research](https://portswigger.net/research), [Google Project Zero](https://projectzero.google/), [The DFIR Report](https://thedfirreport.com/)
- [CERT-In](https://www.cert-in.org.in/) for advisories in India

**Research Papers**

- [arXiv: Cryptography and Security](https://arxiv.org/list/cs.CR/recent), [USENIX Security](https://www.usenix.org/conferences/byname/108), [Phrack](https://phrack.org/)

**Useful Tools**

- [CyberChef](https://gchq.github.io/CyberChef/) to decode almost anything, and [explainshell](https://explainshell.com/) to understand commands

---

# 🤝 Contribution Guidelines

Contributions are welcome and appreciated.

You can contribute by:

- Improving documentation
- Adding resources
- Fixing errors
- Updating outdated content
- Adding labs and tools

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open a pull request. Found a broken link? [Open an issue](https://github.com/ayushmaan020/cybersecurity-career-roadmap/issues).

---

# ⭐ Support The Project

If you found this repository helpful, consider giving it a star ⭐

---

# 📄 License

This project is licensed under the [MIT License](LICENSE).
