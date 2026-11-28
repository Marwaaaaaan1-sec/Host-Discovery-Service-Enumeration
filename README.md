### A- What's Port ?
Two types of Ports : 1- Physical , Logical
A **Port** is a logical number (from **0 to 65535**) used alongside an IP address to identify a **specific service or application** running on a device. { 0–1023 (Well-Known Ports)}
### B- What's Ping ?
It works using **ICMP** (Internet Control Message Protocol), primarily sending an **Echo Request** and waiting for an **Echo Reply**.

![[Ping-command.png]]

### C- What's ARP ?

**ARP** (Address Resolution Protocol) maps a known **IPv4 address** (Layer 3) to a **MAC address** (Layer 2) so frames can be delivered across a local Ethernet network.

----
### D- What's Host ?
1- A host is an endpoint connected to a network and capable of sending or receiving network traffic.
Examples: laptops, servers, routers, printers, virtual machines, IoT devices, and cloud instances
2- A host is commonly identified by IP address ; it may also have a hostname and MAC address.
3- A host can run many applications and expose multiple network services.
4- Important: a host is not the same thing as a service or a port.
( Host : Device itself , Service : The service that device support , Port : Logical port using to reach device )

----
### E- IP address and subnet

![[0_4CZXdRfQlJqSMLvk.png]]

1- An IP address is a logical Layer 3 address used to identify an interface for network communication.
2- IPv4 uses 32 bits (example: 192.168.56.101); IPv6 uses 128 bits.
3- A subnet/prefix describes which addresses belong to a network (example: 192.168.56.0/24).
-- A **subnet** is a smaller, divided section of a larger network that makes traffic faster, more organized, and easier to secure.
--  A **prefix** (often written as a **CIDR** notation like `/24`) is the leading part of an IP address that identifies the network itself rather than an individual device.
4- A /24 IPv4 network commonly contains 256 addresses, with network and broadcast addresses reserved in traditional subnetting.
5- CIDR notation helps define a scan scope precisely: 192.168.56.0/24.
( CIDR --> Classless Inter-Domain Routing --> Using to write IP adresses with Prefix no. instead of write it one by one )

**Why is CIDR important in Penetration Testing?**

CIDR lets penetration testers define exact IP ranges for reconnaissance and scanning so they stay strictly within authorized scope and avoid missing or over-scanning targets.

----

### F- Host, port, service: the relationship

1- Host: the machine or network endpoint (192.168.56.101).
2- Port: a numbered logical endpoint used by a transport protocol (TCP or UDP).
3- Service: the application function listening or responding (for example, SSH or HTTP).
4- Protocol: the agreed rules and message format used for communication (for example, TCP, UDP, HTTP, DNS).

•  Example: 192.168.56.101:22/TCP may expose an SSH service.

----
### G ) A- Common TCP protocols and ports

1- 20/21 TCP — FTP data/control (traditional active FTP uses TCP/20 for data).
2- 22 TCP — SSH remote administration
3- 23 TCP — Telnet (cleartext legacy remote terminal).
4- 25 TCP — SMTP mail transfer
5- 80 TCP — HTTP , 443 TCP — HTTPS.
6- 110 TCP — POP3 143 TCP — IMAP
7- 445 TCP — SMB
8- 3389 TCP — RDP.
9- 3306 TCP — MySQL
10- 5432 TCP — PostgreSQL
11- 8080 TCP — common alternate HTTP service.
-- Port mappings are common defaults only; verify the actual service.

### G) B- Common UDP protocols and ports

1- 53 UDP — DNS queries (DNS may also use TCP); 
2- 67/68 UDP — DHCP server/client.
3- 69 UDP — TFTP; 
4- 123 UDP — NTP; 
5- 161/162 UDP — SNMP queries/traps.
6- 500 UDP — IKE/IPsec key exchange
7- 514 UDP — Syslog (commonly).
8- 1434 UDP — Microsoft SQL Server Browser
9- 1900 UDP — SSDP/UPnP.

•  QUIC commonly uses UDP/443; application behavior depends on implementation.

-- UDP scans can be unclear because many services ignore empty messages.

![[images.jpg]]

----

### H- What is reconnaissance?

1- Reconnaissance is the information-gathering phase of a security assessment.
2- Goal: understand the target environment before deeper testing.
3- Typical outputs: live hosts, IP ranges, open ports, service names, versions, hostnames, and technology clues.
4- Host discovery answers: 'Which systems appear reachable?'
5- Port scanning answers: 'Which transport ports appear open, closed, or filtered?'
6- Service enumeration answers: 'What is actually running, and what useful details does it reveal?'

----

### I- Host Discovery :

![[image_750x_685278764f9bf.jpg]]

1- Host discovery identifies which IP addresses appear active or reachable within an authorized scope.
2- It reduces unnecessary work: scan discovered hosts instead of blindly performing intensive scans against every address.
3- Discovery methods include ARP on local Ethernet networks, ICMP probes, and TCP/UDP probes.
4- A host may be online but fail to respond because of firewalls, filtering, routing, or host configuration.
-- Therefore, 'no response' does not always mean 'the machine is powered off.'

1- First tool we can use to scan our network is : ==🟠[ netdiscover ]==
netdiscover --- > is an active/passive network reconnaissance tool that uses ARP requests to find live hosts and their MAC addresses on a local network. It helps penetration testers quickly map connected devices, especially when ICMP/ping is blocked. ( By using sudo )

    `sudo netdiscover -r [ IP ADDRESS ]   -r --> range`
-----

==🔴2- [Nmap]==
1- Nmap (Network Mapper) is an open-source tool for network discovery and security auditing.
2- It can discover hosts, scan TCP/UDP ports, identify service versions, estimate operating systems, and run NSE scripts.
3- Nmap is not an exploit framework; its primary role is discovery, scanning, and information gathering.
4- It uses network probes and analyzes responses to classify results.
5- Always interpret output in context: scan conditions and filtering affect accuracy.

==🔴**Nmap Command Structure :**==
A- Basic syntax: nmap ( Scan Type ) [Options] {target}

1- Target specification :

| Single Host     | nmap 192.168.56.101<br>                     |
| --------------- | ------------------------------------------- |
| Multiple hosts  | nmap 192.168.56.101 192.168.56.102          |
| CIDR range      | nmap 192.168.56.0/24<br>                    |
| Address range   | nmap 192.168.56.10-30                       |
| Input list      | nmap -iL targets.txt                        |
| Exclude targets | nmap --exclude 192.168.56.5 192.168.56.0/24 |

2- Scan Types :

| TCP SYN Scan     | -sS                              | Syn --> Syn-Ack ---> RST (Root , Default) |
| ---------------- | -------------------------------- | ----------------------------------------- |
| TCP Connect Scan | -sT                              | Syn --> Syn-Ack ---> Ack                  |
| UDP Scan         | -sU                              | Udp plain packges                         |
| TCP ACK Scan     | -sA                              | Ack --> RST (filtered , unfiltered )      |
| -sN / -sF / -sX  | Flags playing teq. for bypassing | (Null,Finish,Xmas)  Closed=RST            |
-sX is the Xmass Scan ---> attacker -- firewall -- vitcim { we use it to bypass firewall if the firewall wass configired well  }


3- Options :


| Port Specification                          | -p , -p- , -p 1-1000, --top-ports 100                                                                         |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Service Detection                           | -sV                                                                                                           |
| OS Detection                                | -O                                                                                                            |
| Aggressive Scan                             | -A ( -sV + -O + NSE 'all types' )                                                                             |
| Timing & Performance                        | -T <1-5>                                                                                                      |
| Output                                      | 1) -oN --> output.txt<br>2) -oX --> output.xml<br>3) -oG --> output.gnmap<br>4) -oA --> ( txt , xml , gnmap ) |
| Host Discovery ( Ping )                     | -Pn                                                                                                           |
| No Port Scan                                | -sn                                                                                                           |
| `--packet-trace`                            | Show packets                                                                                                  |
| `--reason`                                  | reasons for results                                                                                           |
| Idle Scan                                   | -sI ( Zombie Mode )                                                                                           |
| IP Changes                                  | -D RND:5                                                                                                      |
| Check the list of hosts that Nmap will scan | -sL                                                                                                           |
| --min-parallelism=                          | Parallel Probe                                                                                                |

==🔴**Understanding Nmap port states  ( Results )  **==


| Open               | The target ACCEPT the connection or responding on port                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| Closed             | The target is REACHABLE , but no ( app , service ) listen on port                                      |
| Filtered           | A firewall or filter is blocking packets, so Nmap cannot tell if the port is open or closed.           |
| UnFiltered         | Nmap can reach the port without firewall blocks, but cannot tell if it is open or closed. [ ACK SCAN ] |
| open \| Filtered   | Nmap gets no reply and cannot tell if the port is open or blocked by a filter. [ No-Response ]         |
| closed \| Filtered | Nmap cannot tell if the port is closed or blocked by a filter. ( Idle Scan )                           |

==🔴**Nmap Scripting Engine (NSE)**==  [ /usr/share/nmap/scripts ]

A) NSE extends Nmap with scripts written in Lua for discovery, enumeration, and selected security checks
B)  `-sC` ---> Run The default script for nmap
C) --script= `<script name>`

Most Used Scripts Categories :

| Category      | Brief Function                                                                            | Practical Note                                            |
| :------------ | :---------------------------------------------------------------------------------------- | :-------------------------------------------------------- |
| **default**   | Common, useful scripts for quick basic info gathering.                                    | Run using `-sC`.                                          |
| **discovery** | Collects extra details about the target and network (like hostnames or network devices).  | Helpful during enumeration.                               |
| **safe**      | Scripts designed not to harm the target or disrupt services.                              | Best choice when system stability is critical.            |
| **auth**      | Tests authentication mechanisms or checks login-related access/data.                      | May trigger alerts in monitoring systems.                 |
| **vuln**      | Checks for known, specific vulnerabilities in detected services.                          | Gives leads, but doesn't replace manual verification.     |
| **intrusive** | Heavy or "intrusive" scripts that may alter service state, add load, or cause disruption. | Avoid running blindly on sensitive or production systems. |

D)  Review script behavior and impact before running it; categories are not a substitute for reading documentation.  (( `--script-help= <script name> ` ))

E) NSE scripts can reveal details that a basic port scan cannot.

==🔴**Reading Nmap Results**==

-- Example: 22/tcp open ssh OpenSSH 8.x

22 = port number
/tcp = transport
open = observed state.
ssh = service identification
OpenSSH 8.x = detected product/version fingerprint.

==🔴**A practical Nmap workflow**==

1- Confirm scope and identify the lab subnet.
2- Discover hosts: nmap -sn 192.168.X.X/24
3- Scan common TCP ports on a confirmed lab host: nmap -sS --top-ports 1000 <LAB_IP>
4- Enumerate service versions on discovered ports: nmap -sV -p {PORTS} {LAB_IP}
5- Run selected NSE checks: nmap -sC -sV -p {PORTS} {LAB_IP}
6- Save and interpret results; validate important findings manually.

---

==🟢**LEGION is a GUI tool that automates Nmap scans and speeds up the workflow**==

---
==🔵**Metasploit Framework: { Start it on Kali with: msfconsole } overview**==

1- Metasploit Framework is a modular penetration-testing platform written primarily in Ruby.
2- It includes modules for information gathering, vulnerability validation, exploitation, and post-exploitation.
3- It is not a replacement for understanding networking or manually validating scan results.
4- The framework is commonly accessed through MSFconsole, its interactive command-line interface.
5- Use only in authorized labs and assessments.
6- The console is a workflow interface; module behavior depends on the selected module and its options

==🔵**Metasploit module families**==

| Module Type       | Simple Explanation                                                                  | Key Note                                                                                                             |
| :---------------- | :---------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------- |
| **Auxiliary**     | Scanners and info-gathering tools that do not execute payloads.                     | بيفحص منغير ما ينفذ                                                                                                  |
| **Exploit**       | Code that takes advantage of a specific vulnerability.                              | بيضرب "نقطة ضعف" معينة في نظام أو خدمة عشان يفتحلك ثغرة الدخول                                                       |
| **Payload**       | Code or action that runs after a successful exploit.                                | للي بيحصل **بعد** نجاح الـ Exploit؛ زي فتح شيل (Shell) أو تنفيذ أمر معين على الجهاز الهدف.                           |
| **Post**          | Modules run after getting an active session to gather info or run authorized tasks. | أدوات بتشتغل **بعد ما يكون عندك (Session) مفتوحة** بالفعل، عشان تجمع معلومات أكتر أو تعمل مهام مصرح بيها جوه النظام. |
| **Encoder / NOP** | Supporting modules used in some exploit workflows.                                  | Helper modules for encoding or padding.                                                                              |

==🔵msfconsole: essential commands==

| Command                                         | Simple Function                                                                                                                       |
| :---------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ |
| `help`                                          | Displays available console commands.                                                                                                  |
| `search `                                       | Searches for modules.                                                                                                                 |
| `info <module>`                                 | Shows the module's description, references, and options.                                                                              |
| `use <module>`                                  | Selects a specific module to work with.                                                                                               |
| `show options`                                  | Displays required and optional settings for the selected module.                                                                      |
| `set RHOSTS <LAB_IP>`<br>`set LHOSTS <Your_IP>` | Sets the target IP address (also use `set RPORT <PORT>` if needed).<br>Sets Your Machine IP ( also use `set LPORT <PORT>` if needed ) |
| `run` / `exploit`                               | Executes the selected module.                                                                                                         |
| `back`                                          | Exits the current module context.                                                                                                     |
| `exit`                                          | Closes the console completely.                                                                                                        |

----
### J- 1- What is service enumeration?

1- Service enumeration is the process of interacting with discovered network services to collect detailed information about them.
2- It goes beyond identifying that a port is open or guessing a service from its port number.
3- It may reveal product/version, supported features, hostnames, domain/workgroup details, shares, users, banners, methods, and configuration clues.
4- The goal is to understand the service's exposure and security posture—not to exploit it automatically.
5- Enumeration is evidence gathering; every result should be validated and documented.

### 2- Scanning vs enumeration

- **Scanning:** Finds live devices, open ports, and guesses which services are running.
    
- **Version Detection:** Checks a service closely to find its exact name and version number.
    
- **Enumeration:** Interacts deeply with a service to see its settings and what information it exposes.

 **Simple Example:**

- Seeing that **TCP port 445** is open = **Scanning**.
    
- Knowing that **SMB** is running on it = **Service Detection**.
    
- Finding the **SMB version, domain name, or shared folders** = **Enumeration**.

### 3- Service enumeration workflow

- **Find the target:** Identify the active host and its open ports (using Nmap).
    
- **Confirm the service:** Check the exact protocol, service name, and version (via version detection or banners).
    
- **Pick the right tool:** Choose a tool built for that specific service (like `smbclient` for SMB or `snmpwalk` for SNMP).
    
- **Gather safe details:** Collect settings and metadata while staying strictly within your authorized scope.
    
- **Check for known issues:** Compare the versions and settings against official vendor docs and security advisories.
    
- **Document everything:** Write down your proof, confidence level, any limits you faced, and how to fix the issues.
  
| Service / Port                   | Common Tools                                                               | What It Reveals (الشرح)                                                                                                             |
| :------------------------------- | :------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| **SMB (139, 445)**               | `smbclient`, `enum4linux-ng`, `crackmapexec` / `netexec` (`nxc`), `smbmap` | أسماء الـ Shares المفتوحة، صلاحيات القراءة/الكتابة، أسماء المستخدمين، ونوع نظام التشغيل والدومين.                                   |
| **HTTP / HTTPS (80, 443, 8080)** | `gobuster`, `ffuf`, `feroxbuster`, `nikto`, `whatweb`, `curl`              | المسارات المخفية (Directories/Files)، الـ Subdomains، نوع السيرفر والتقنيات المستخدمة (CMS، لغات البرمجة)، والـ Headers.            |
| **SNMP (UDP 161)**               | `snmpwalk`, `onesixtyone`                                                  | معلومات حساسة جداً عن الشبكة، الأجهزة، البرامج المثبتة، المستخدمين، والـ Routing tables (لو الـ Community String ضعيف زي `public`). |
| **DNS (53)**                     | `dig`, `nslookup`, `dnsrecon`, `fierce`                                    | سجلات النطاق (A, MX, TXT, NS)، ومحاولة عمل Zone Transfer (`axfr`) لسحب كل الـ Subdomains مرة واحدة.                                 |
| **FTP (21)**                     | `ftp` (العميل العادي), `nmap --script=ftp-anon`                            | فحص لو الدخول المجهول (Anonymous Login) مفتوح، وتصفح الملفات المرفوعة.                                                              |
| **SSH (22)**                     | `ssh` (مع `-v`), `nmap --script=ssh2-enum-algos`                           | إصدار الـ OpenSSH، طرق التشفير، وطرق تسجيل الدخول المسموحة (باسورد ولا Key بس).                                                     |
| **SMTP (25, 465, 587)**          | `nc`, `telnet`, `smtp-user-enum`                                           | التأكد من وجود أسماء مستخدمين معينين على السيرفر باستخدام أوامر زي `VRFY` و `EXPN` و `RCPT TO`.                                     |
| **LDAP (389, 636)**              | `ldapsearch`, `windapsearch`                                               | استخراج هيكل الـ Active Directory، المستخدمين، المجموعات، وسياسات الباسورد.                                                         |
| **NFS (2049)**                   | `showmount -e <IP>`                                                        | معرفة المجلدات المشاركة على الشبكة (Exports) ومين مسموحله يعملها Mount.                                                             |
| **Databases (3306, 1433, 5432)** | `mysql`, `impacket-mssqlclient`, `psql`                                    | فحص إمكانية الدخول الافتراضي أو بدون باسورد، وقراءة قواعد البيانات والجداول المتاحة.                                                |

----

*==🟣**Double-check results before jumping to conclusions**==*

1- An open port is not automatically a vulnerability.
2- An **old version number** does not always mean the system is unpatched (vendors often apply **backported fixes**).
3- A filtered port does not prove that a service is absent.
4- Always check **multiple sources of evidence**, and be honest in your report when you are **not 100% sure**.
5- **Prioritize** your findings based on **exposure, business impact, exploitability, and confidence**.
6- Host discovery identifies systems that appear reachable.
7- Port scanning identifies transport endpoints and their observed states.
8- Service/version detection helps identify what may be listening.
6- Service enumeration collects deeper, protocol-specific information.
7- Nmap and Metasploit serve different but complementary roles.
8- Good penetration testing depends on scope, evidence, interpretation, and clear reporting.

----------
Practice During Session & Labs :
1- Pinging
2- scan network ( netdiscover )
3- nmap
4- Exploiting smb on windows 7
5- Exploiting ftp on metasploite 2 ( anonymous + msfconsole )
6- https://tryhackme.com/room/nmap02/
7- https://app.hackthebox.com/machines/Fawn
