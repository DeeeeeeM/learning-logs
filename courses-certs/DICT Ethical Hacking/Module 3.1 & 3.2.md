# Reconnaissance & Footprinting

> **Purpose:** Build a profile of a target before deeper security
> testing. Only scan systems you own or are explicitly authorized to
> test.

## 1. Reconnaissance Basics

| Concept                | Meaning                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------- |
| Active reconnaissance  | Directly probes or interacts with a target; e.g., port scans and service enumeration. |
| Passive reconnaissance | Uses public or third-party information without directly probing the target.           |
| OSINT                  | Open-Source Intelligence: information collected from publicly available sources.      |
| Enumeration            | Extracting details about hosts, users, groups, shares, applications, or services.     |


**Common enumeration types:** host, network, user, group, network share,
web page, application, service, and packet-level inspection/crafting.

## 2. OSINT Sources & Tools

| Tool/source | Purpose |
| --- | --- |
| WhatsMyName | Checks whether a username appears on supported websites. |
| SpiderFoot | Automated OSINT/recon; accepts domains, IPs, subnets, ASNs, emails, phone numbers, and names. Can export CSV/JSON/GEXF. |
| Recon-ng | Modular reconnaissance framework using workspaces and modules. |
| Shodan | Search engine for Internet-connected devices and exposed services. |
| WHOIS | Domain/IP registration information. |
| crt.sh / Certificate Transparency | Discover publicly logged TLS certificates and associated domains/subdomains. |
| Wayback Machine | View historical versions of websites. |
| GitHub / GitLab | Public source-code and configuration research. |
| Search engines / social media / job | May reveal public documents, staff |
| posts | roles, technology stacks, and organizational information. |
| EXIF metadata | Image metadata may include device, date, software, or location details. |


Resources: - OSINT tools:
https://www.osinttechniques.com/osint-tools.html - Shodan:
https://www.shodan.io/ - crt.sh: https://crt.sh/ - Google Hacking
Database: https://www.exploit-db.com/google-hacking-database/ - Wayback
Machine: https://web.archive.org/ - Kali Linux: https://www.kali.org/ -
Parrot OS: https://www.parrotsec.org/ - WebSploit Labs:
https://websploit.org/

## 3. SpiderFoot Commands & Profiles

Start the local web interface:

``` bash
spiderfoot -l 127.0.0.1:5001
```

| Tool/source | Purpose |
| --- | --- |
| Passive | Focuses on information gathering without direct target interaction. |
| Footprint | Finds external-facing assets and relationships. |
| Investigate | Investigates entities or indicators. |
| All | Broad scan using the selected available modules. |
Activate API keys to unlock more tools for recon.

## 4. Recon-ng Workflow

Commands are entered inside the Recon-ng console unless otherwise noted.

``` text
recon-ng
workspaces create test
marketplace refresh
marketplace search bing
marketplace install recon/domains-hosts/bing_domain_web
modules load recon/domains-hosts/bing_domain_web
options set source example.com
run
dashboard
show hosts
```

**Key values:** A *workspace* organizes a task; a *module* performs a
specific type of reconnaissance. Replace `example.com` with an
authorized target.

## 5. DNS, WHOIS & Domain Enumeration

| Tool/source | Purpose |
| --- | --- |
| `nslookup example.com` | Basic DNS lookup. |
| `nslookup` then `set type=ns` and | Interactive query for name-server |
| enter a domain | records. |
| `nslookup example.com 8.8.8.8` | Query a specified DNS resolver. |
| `dig example.com` | Detailed DNS query. |
| `dig example.com AAAA` | Query IPv6 address records. |
| `dig example.com NS` | Query name-server records. |
| `dig -x 72.163.5.201` | Reverse DNS lookup. |
| `host 72.163.5.201` | Reverse lookup using `host`. |
| `whois example.com` | Domain registration information. |
| `whois 72.163.5.201` | IP registration information, where supported. |


**Key terms** - **DNS:** Resolves names and records to support network
services. - **NS record:** Identifies authoritative name servers. -
**AAAA record:** Maps a name to an IPv6 address. - **Reverse DNS
(rDNS):** Looks up a hostname associated with an IP address. -
**FCrDNS:** Forward-confirmed reverse DNS; compares forward and reverse
DNS results, commonly relevant to email checks. - **Split-horizon DNS:**
The same name can resolve differently depending on the network or
resolver. - **Domain ownership ≠ hosting location:** A company can own a
domain while its application is hosted by a cloud provider.

## 6. Nmap: Scan Types & Options

Use Nmap only against authorized targets. Replace `<target>` with an
approved IP, hostname, or subnet.

| Tool/source    | Purpose                                                                                                   |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| `-sn`          | Host discovery; skips port scanning.                                                                      |
| `-sT`          | TCP connect scan; completes a normal TCP connection.                                                      |
| `-sS`          | TCP SYN scan; sends SYN probes without completing the full TCP handshake when possible.                   |
| `-sU`          | UDP scan; useful for UDP-based services such as DNS, SNMP, and DHCP.                                      |
| `-sF`          | TCP FIN scan; sends FIN probes. Responses can be affected by OS and firewall behavior.                    |
| `-sN`          | TCP Null scan; sends TCP probes with no flags set.                                                        |
| `-sV`          | Probes open ports to identify services and versions.                                                      |
| `-O`           | Attempts operating-system detection.                                                                      |
| `-A`           | Enables several advanced features, including OS/version detection, scripts, and traceroute; can be noisy. |
| `-p <ports>`   | Selects ports, e.g. `-p 80,443` or `-p-` for all TCP ports.                                               |
| `-T0` to `-T5` | Timing templates from very slow to very aggressive.                                                       |
| `-v`           | Increases output detail.                                                                                  |
| `--open`       | Shows open (or potentially open) ports in results.                                                        |
| `-sC`          | Runs Nmap's default NSE script set.                                                                       |
| `-oN file.txt` | Saves normal output to a file.                                                                            |
| `-oX file.xml` | Saves XML output.                                                                                         |
| `-oA basename` | Saves output in multiple common formats.                                                                  |


### Nmap Timing Templates

| Option | Description | Notes |
| --- | --- | --- |
| `-T0` | Paranoid | Extremely slow. |
| `-T1` | Sneaky | Very slow. |
| `-T2` | Polite | Slows scanning to reduce network load. |
| `-T3` | Normal | Default timing behavior. |
| `-T4` | Aggressive | Assumes a fast, reliable network. |
| `-T5` | Insane | Very aggressive; may overload targets or reduce reliability. |


### TCP vs UDP scan interpretation

| Tool/source | Purpose |
| --- | --- |
| TCP SYN/ACK | Port is open/listening. |
| TCP RST | Port is closed. |
| No TCP response / ICMP filtering | May be filtered; exact Nmap state |
| response | depends on probe and response. |
| UDP ICMP port-unreachable | UDP port is closed. |
| UDP no response | Often `open\|filtered`; the scan may not distinguish an open service from filtering. |


Example commands:

``` bash
nmap -sn <authorized-subnet>
nmap -sT <target>
nmap -sS -p 22,80,443 <target>
nmap -sU -p 53,67,161 <target>
nmap -sV -p 80,443 <target>
nmap -O <target>
nmap -A <target>
nmap -sC <target>
nmap -sV -p- <target>
```

**Scan analogy:** TCP is like a phone call with connection setup; UDP is
like sending a letter and waiting for a reply. UDP silence is ambiguous,
so UDP scanning can be slower and less conclusive.

## 7. Enumeration: Hosts, Users, Groups, Shares & Services

| Tool/source | Purpose |
| --- | --- |
| Host enumeration | Live systems in the authorized scope. |
| User enumeration | User/account names. |
| Group enumeration | Groups and membership/role structure. |
| Network share enumeration | Shared folders, drives, and filesystems. |
| Web enumeration | Web pages, paths, and exposed web resources. |
| Application enumeration | Applications and their exposed details. |
| Service enumeration | Services running on a remote system, including versions/configuration where available. |


### SMB / Windows enumeration

SMB is commonly associated with TCP port **445**. SMB enumeration may
reveal users, groups, shares, and other configuration information,
depending on permissions and target configuration.

``` bash
nmap --script smb-enum-users.nse <target>
nmap --script smb-enum-groups.nse <target>
nmap --script smb-enum-shares.nse -p 445 <target>
nmap -sV --script=http-enum <target>
```

`enum4linux` / `enum4linux-ng` are tools for enumerating
SMB/Samba/Windows information.

``` bash
enum4linux <target>
```

Resource: https://github.com/cddmp/enum4linux-ng

**SMB message concepts** - `SMB_COM_NEGOTIATE`: Client and server
negotiate supported protocol options. - `SMB_COM_SESSION_SETUP_ANDX`:
Session setup/authentication in older SMB terminology. - `TREE_CONNECT`:
Client connects to a share or named resource. - **MSRPC / SAMR / LSA:**
Protocol/interface families used in Windows account and
security-information queries; results may include SIDs/RIDs that require
resolution to names.

Other web/service tools mentioned: - **Nikto:** Web server scanner; can
be noisy. - **Nmap NSE:** Nmap Scripting Engine; `-sC` runs the default
script set. - **Service enumeration:** Identifies what services are
running and may attempt to identify versions or configuration.

## 8. Packet Crafting: Scapy

**Scapy** is a Python-based framework for creating, sending, capturing,
and inspecting packets.

Start Scapy:

``` bash
sudo scapy
```

Examples for a controlled lab:

``` python
# Send an ICMP packet
send(IP(dst="10.6.6.23")/ICMP()/"This is a test")

# Send a TCP SYN to SMB port 445
send(IP(dst="10.6.6.23")/TCP(dport=445, flags="S"))
```

**Interpretation:** A SYN/ACK response to a TCP SYN suggests the port is
listening. No response is not proof that a port is closed; filtering and
packet loss can affect results.

### Packet sniffing in Scapy

``` python
# Capture packets
sniff()

# Capture on a specified interface
sniff(iface="br-internal")

# Capture up to 10 ICMP packets
sniff(iface="br-internal", filter="icmp", count=10)

# Inspect the most recent captured packet list
a = _
a.summary()
a.nsummary()
```

Typical lab flow: 1. Start a capture in Scapy. 2. Generate traffic from
a second terminal or browser. 3. Stop capture with `Ctrl+C`. 4. Review
packet summaries.

Use the actual interface name from your lab. `br-internal` and
`10.6.6.23` are examples from the course lab, not universal values.

**Safety note:** Do not send spoofed or high-volume traffic to systems
you do not own or have explicit authorization to test. Spoofing a source
IP can redirect replies to the spoofed address; large-scale spoofed
traffic can contribute to denial-of-service attacks.

## 9. IPv4 Packet Header

A basic IPv4 header is **20 bytes**; options can make it longer. The
maximum IPv4 packet size represented by the 16-bit Total Length field is
**65,535 bytes**.

| Option | Description | Notes |
| --- | --- | --- |
| Version | 4 bits | IP version; IPv4 is binary `0100` (decimal 4). |
| IHL | 4 bits | Internet Header Length, measured in 32-bit words. Minimum value 5 = 20 bytes. |
| DSCP | 6 bits | Traffic classification / differentiated service handling. |
| ECN | 2 bits | Explicit Congestion Notification. |
| Total Length | 16 bits | Total IPv4 packet length, header plus payload; maximum 65,535 bytes. |
| Identification | 16 bits | Helps identify fragments belonging to the same original packet. |
| Flags | 3 bits | Includes fragmentation-control flags. |
| Fragment Offset | 13 bits | Indicates fragment position for reassembly. |
| TTL | 8 bits | Limits packet lifetime/hops to help prevent routing loops. |
| Protocol | 8 bits | Identifies the next-layer payload, e.g. ICMP (1), TCP (6), UDP (17). |
| Header Checksum | 16 bits | Checks IPv4 header integrity; routers recalculate it when relevant header fields change. |
| Source IP | 32 bits / 4 bytes | Claimed sender address. |
| Destination IP | 32 bits / 4 bytes | Destination address. |
| Options + padding | Variable | Optional additional header functionality. |


**Layer reminder** - **Frame:** Layer 2 (data link). - **Packet:** Layer
3 (network). - **TCP segment / UDP datagram:** Layer 4 (transport).

### IP spoofing

IP spoofing changes the source IP field so a packet appears to come from
another address. A reply may be sent to that claimed source address.
Spoofing does not by itself prove that the sender can receive replies
from the spoofed address.

## 10. Packet Capture: tcpdump & Wireshark

### Gather network configuration

``` bash
ifconfig eth0
ip route
cat /etc/resolv.conf
```

-   `ifconfig eth0`: interface details (if `ifconfig` is installed).
-   `ip route`: routes and default gateway.
-   `/etc/resolv.conf`: configured DNS resolver information.

### Capture traffic to a file

``` bash
sudo tcpdump -i eth0 -s 0 -w packetdump.pcap
```

| Tool/source | Purpose |
| --- | --- |
| `sudo` | Runs with elevated privileges. |
| `tcpdump` | Command-line packet capture/analyzer. |
| `-i eth0` | Capture on interface `eth0`; change to the correct interface. |
| `-s 0` | Capture the full packet rather than truncating it to a smaller snap length. |
| `-w packetdump.pcap` | Write raw capture to a PCAP file. |


Open the resulting `.pcap` in Wireshark for analysis.

### Wireshark filters & observations

  Filter / item            Purpose
  ------------------------ ------------------------------------------------
  `dns`                    Display DNS packets.
  `http`                   Display HTTP packets.
  `tcp.port == 80`         Display TCP traffic on port 80.
  `ip.addr == 10.6.6.23`   Display packets involving the specified IP.
  `POST` (Find)            Search packet contents for HTTP POST requests.

Course lab observations: - DNS queries and responses can show requested
domain names and resolved IPs. - Ethernet II headers show
source/destination MAC addresses for the local Layer 2 hop. - HTTP POST
requests may contain submitted form data. **Plain HTTP does not encrypt
this data.** - HTTP responses can include `Set-Cookie`; later requests
may send a `Cookie` header. - Session cookies are sensitive; capturing
them can create session-hijacking risk. Use HTTPS and protect captures.

**Lab-only example:** The course material uses a DVWA instance at
`10.6.6.13` with a sample login. Use only the isolated lab and do not
reuse lab credentials on real systems.

## 11. SSL/TLS, Breach Data & Other Sources

| Tool/source | Purpose |
| --- | --- |
| `sslscan example.com` | Lists TLS protocols, ciphers, and certificate details supported by the target. |
| `sslyze` | Analyzes TLS configuration. |
| `ssldump` | Analyzes captured SSL/TLS traffic. |
| `sslh` | Multiplexes services on the same port in supported configurations. |
| `sslsplit` | Tool for authorized TLS interception testing. |
| crt.sh | Search public Certificate Transparency records. |
| Breach-search tools | May reveal exposed usernames/emails or breach references; handle sensitive data lawfully and carefully. |
| Search operators | Find publicly indexed files/pages. |
| Archive.org | Historical website content. |
| Public code repositories | May reveal code, configuration, internal URLs, or accidentally committed secrets. |


Example from the material:

``` bash
sslscan example.com
sslscan example.com | aha > report.html
```

`aha` converts terminal output to HTML when installed.

### Search operators

| Tool/source | Purpose |
| --- | --- |
| `filetype:xls` | Search for a particular file extension/type. |
| `inurl:term` | Match a term in the URL. |
| `intitle:term` | Match a term in the page title. |
| `link:example.com` | Legacy/limited search operator; behavior varies by search engine. |


Google Hacking Database:
https://www.exploit-db.com/google-hacking-database/

## 12. Quick Reference

``` bash
# DNS and registration
nslookup <domain>
nslookup <domain> 8.8.8.8
dig <domain>
dig <domain> AAAA
dig <domain> NS
dig -x <IP>
host <IP>
whois <domain>

# Nmap
nmap -sn <authorized-subnet>
nmap -sT <target>
nmap -sS <target>
nmap -sU <target>
nmap -sV <target>
nmap -O <target>
nmap -A <target>
nmap -sC <target>
nmap --open <target>
nmap -p 80,443 <target>

# SMB/web enumeration
nmap --script smb-enum-users.nse <target>
nmap --script smb-enum-groups.nse <target>
nmap --script smb-enum-shares.nse -p 445 <target>
nmap -sV --script=http-enum <target>
enum4linux <target>

# Packet capture
ip route
cat /etc/resolv.conf
sudo tcpdump -i <interface> -s 0 -w packetdump.pcap
wireshark packetdump.pcap

# TLS
sslscan <domain>
```

## Key Values to Memorize

-   IPv4 address: **32 bits / 4 bytes**.
-   Basic IPv4 header: **20 bytes**; can be longer with options.
-   IPv4 Total Length field: **16 bits**, maximum **65,535 bytes**.
-   IPv4 IHL: measured in **32-bit words**; minimum **5 words = 20
    bytes**.
-   Common IP protocol numbers: **ICMP = 1, TCP = 6, UDP = 17**.
-   SMB: commonly uses TCP **445**.
-   DNS: commonly uses port **53** (UDP and TCP).
-   HTTP: commonly uses TCP **80**; HTTPS: commonly uses TCP **443**.
-   Nmap timing: **T0 slowest → T5 most aggressive**.
-   TCP open response: typically **SYN/ACK**; closed response: typically
    **RST**.
-   UDP no response: often **open\|filtered**, not definite proof of an
    open port.
-   `-sV`: service/version detection; `-O`: OS detection; `-A`: advanced
    combined scan features; `-sn`: host discovery only.

## Recon Workflow: Pentester Strategy & Checklists

> **Use only within written scope.** Confirm permitted domains/IP ranges, test window, rate limits, prohibited techniques, data-handling rules, and emergency contact before active testing. Start passive; use active probes only when authorized. Do not attempt credential guessing, exploitation, denial-of-service, or access to private data unless explicitly included in the rules of engagement.

### Phase 1 — Scope and prepare

- [ ] Record client-approved domains, IP/CIDR ranges, subsidiaries, cloud tenants, and exclusions.
- [ ] Confirm whether third-party hosting/CDNs, SaaS, and shared infrastructure may be tested.
- [ ] Set the allowed time window, source IP, scan intensity, rate limits, and stop conditions.
- [ ] Create a target inventory and evidence log: timestamp, source, command/tool settings, result, confidence, and follow-up.

### Phase 2 — Passive reconnaissance (no direct probing of target systems)

1. **Organization and people**
   - [ ] Review official websites, public documents, job listings, public social profiles, and press releases.
   - [ ] Note technologies, departments, naming patterns, public contact addresses, and likely business-critical systems.
   - [ ] Avoid contacting employees or using pretexting unless social engineering is explicitly authorized.
2. **Domains, DNS, and registration**
   - [ ] Check WHOIS/RDAP, public DNS records, name servers, MX records, SPF/DMARC, and certificate-transparency logs.
   - [ ] Collect discovered domains/subdomains, IPs, ASNs, mail providers, and third-party services; mark each as *unverified* until validated.
   - [ ] Tools/options: `whois`, `dig`, `nslookup`, `host`, `crt.sh`, passive DNS services. Example: `dig example.com MX` or `dig example.com NS`.
3. **Internet-exposed assets and technology clues**
   - [ ] Search Shodan/Censys and public scan indexes for known assets; confirm the asset belongs to scope before active testing.
   - [ ] Inspect public code repositories for accidentally exposed configuration, dependency names, and infrastructure clues. Do not use discovered secrets; report them through the agreed process.
   - [ ] Check web archives and public metadata (e.g., EXIF) for historical paths, document authors, and software clues.
4. **Build a passive-recon output**
   - [ ] Produce a list of candidate domains, hosts, IPs, technologies, public-facing services, people-related exposure, and source links.
   - [ ] Label findings with source, date, confidence, and whether they require validation.

### Phase 3 — Active discovery and scanning (only when authorized)

1. **Validate live hosts**
   - [ ] Start with a low-impact host-discovery check appropriate to the network and rules of engagement.
   - [ ] Example option: `nmap -sn <authorized-range>` (host discovery; it does not perform a port scan).
   - [ ] Account for firewalls and ICMP blocking: no response does not prove a host is offline.
2. **Map ports and services**
   - [ ] Begin with an approved, rate-limited TCP scan; add UDP checks only when relevant and permitted.
   - [ ] Identify versions after open ports are found; use OS detection only when useful and allowed.
   - [ ] Common options: `-sT` TCP connect scan; `-sU` UDP scan; `-sV` service/version detection; `-O` OS detection; `-p <ports>` selected ports; `-T0`–`-T5` timing (higher is more aggressive); `-oA <basename>` save output in common formats.
   - [ ] Prefer a cautious timing profile first; avoid `-T5` or broad `-A` scans unless the scope and impact are understood.
3. **Enumerate only relevant services**
   - [ ] Choose the service-specific checklist below based on the observed ports and evidence.
   - [ ] Use targeted scripts/options, preserve raw output, and stop if the service becomes unstable or the scan exceeds scope.
4. **Validate and document**
   - [ ] Distinguish confirmed facts from guesses; cross-check versions and ownership.
   - [ ] Record false positives, filtered/unknown states, limitations, and suggested next steps.

### Service/device-specific checklist

| Target/service                                     | What to identify                                                                | Suggested tools/options (authorized scope only)                                                                                                                                  | Checklist / cautions                                                                                                                                                                                                                                 |
| -------------------------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Domain / DNS**                                   | A/AAAA, NS, MX, TXT, CNAME, zone-transfer exposure                              | `dig`, `host`, `nslookup`; `dig <domain> A`, `dig <domain> MX`, `dig <domain> TXT`; `dig AXFR <domain> @<authoritative-ns>` only when permitted                                  | [ ] Record authoritative DNS and mail providers. [ ] Check SPF/DMARC and certificate names. [ ] Treat failed lookups as inconclusive if split-horizon DNS may exist.                                                                                 |
| **Public website / web app (80/443)**              | Server/framework clues, headers, TLS, common paths, authentication boundary     | Browser/devtools, `curl -I https://<host>`, `nmap -sV -p 80,443 <host>`, `nmap --script http-title,http-headers -p 80,443 <host>`; `nikto -host https://<host>` only if approved | [ ] Record redirects, titles, headers, TLS certificate names, and visible login flows. [ ] Check robots.txt/sitemap and public routes. [ ] Avoid destructive tests, form submissions, brute force, and intrusive scanners unless explicitly allowed. |
| **TLS / certificates**                             | Certificate SANs, issuer, validity, protocol/cipher support                     | Browser certificate viewer, `openssl s_client -connect <host>:443 -servername <host>`, `sslscan <host>`                                                                          | [ ] Record expiry and hostname mismatch. [ ] Treat certificate-transparency names as candidate assets, not proof that each host is live or in scope.                                                                                                 |
| **SMB / Windows file sharing (445)**               | Host/workgroup, SMB dialect/signing, visible shares, access controls            | `nmap -sV -p 445 <host>`; approved NSE scripts such as `smb-protocols`, `smb-security-mode`, `smb-enum-shares`; `enum4linux-ng <host>` where permitted                           | [ ] Check whether guest/anonymous access is allowed. [ ] Record share names and permissions without opening or copying sensitive files. [ ] Do not attempt passwords unless expressly authorized.                                                    |
| **SSH (22)**                                       | Version/banner, host key, authentication methods                                | `nmap -sV -p 22 <host>`; `ssh-keyscan <host>` for public host-key collection where permitted                                                                                     | [ ] Record version and host-key fingerprints. [ ] Do not guess credentials or change configuration. Banner strings may be incomplete or misleading.                                                                                                  |
| **Mail (25/465/587/110/143/993/995)**              | SMTP/IMAP/POP service versions, STARTTLS/TLS, mail DNS records                  | `nmap -sV -p <approved-mail-ports> <host>`; `openssl s_client` with the appropriate port and STARTTLS mode                                                                       | [ ] Verify MX records and TLS behavior. [ ] Do not send test mail or enumerate mailboxes unless included in scope.                                                                                                                                   |
| **SNMP (161/UDP)**                                 | SNMP version, exposed device/system/interface metadata                          | `nmap -sU -sV -p 161 <host>`; approved SNMP query tools with client-provided community/credentials                                                                               | [ ] Start with non-invasive checks. [ ] Do not guess community strings or query sensitive tables without explicit permission. UDP silence is inconclusive.                                                                                           |
| **RDP / remote access (3389 and related)**         | Service version, TLS/NLA indicators, exposure                                   | `nmap -sV -p 3389 <host>`; relevant safe Nmap scripts only if approved                                                                                                           | [ ] Record whether it is internet-facing and what authentication protections are indicated. [ ] No password spraying or login attempts unless explicitly authorized.                                                                                 |
| **Database (e.g., 1433, 1521, 3306, 5432, 27017)** | Service/version, network exposure, TLS, authentication boundary                 | `nmap -sV -p <approved-ports> <host>`; vendor client only with approved test credentials                                                                                         | [ ] Confirm whether the service should be network-reachable. [ ] Do not query or export real records; use a designated test account and minimal test data if authorized.                                                                             |
| **Network device / router / firewall / VPN**       | Management interfaces, firmware/banner, exposed protocols, admin-plane exposure | Passive asset inventory first; targeted `nmap -sV -p <approved-ports> <device>`; vendor-supported read-only methods                                                              | [ ] Confirm device ownership and explicit scope. [ ] Avoid configuration changes, failover tests, firmware actions, or high-rate scans.                                                                                                              |
| **Linux / Unix host**                              | Open services, SSH, web, DNS, NFS, SNMP; OS clues                               | `nmap -sV -O <host>` only if approved; targeted port list preferred                                                                                                              | [ ] Correlate services with inventory. [ ] OS guesses can be wrong; do not infer patch status from a banner alone.                                                                                                                                   |
| **Cloud / CDN / SaaS**                             | Public asset ownership, DNS aliases, storage endpoints, identity/login portals  | Passive DNS/CT/search-engine review; provider-native inventory when client-authorized                                                                                            | [ ] Verify ownership and scope before probing shared provider infrastructure. [ ] Do not test neighboring tenants, shared CDN addresses, or cloud control planes without written authorization.                                                      |
| **Packet capture / local network**                 | DNS, protocols, connection metadata, cleartext exposure                         | `tcpdump -i <interface> -nn -s 0 -w capture.pcap`; Wireshark display filters such as `dns`, `http`, `tls`                                                                        | [ ] Capture only on an approved interface and time window. [ ] Minimize capture duration and protect files; packet captures may contain credentials, cookies, and personal data.                                                                     |

### Tool-option selection guide

| Goal                      | Common option/tool                                       | Meaning and caveat                                                                                        |
| ------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Discover live hosts       | `nmap -sn <range>`                                       | Host discovery only; filtered hosts may not respond.                                                      |
| TCP connect scan          | `nmap -sT -p <ports> <host>`                             | Completes TCP connections; may be more visible in logs.                                                   |
| UDP scan                  | `nmap -sU -p <ports> <host>`                             | Often slower and ambiguous; no response can mean `open filtered`                                          |
| Identify service versions | `nmap -sV -p <ports> <host>`                             | Uses service probes; keep probe intensity within scope.                                                   |
| OS fingerprinting         | `nmap -O <host>`                                         | Best-effort inference; may need suitable privileges and responses.                                        |
| Save reproducible output  | `nmap -oA <basename> ...`                                | Saves normal, XML, and grepable output. Protect results as client data.                                   |
| Targeted HTTP checks      | `nmap --script http-title,http-headers -p 80,443 <host>` | Focused HTTP metadata; use only against approved hosts.                                                   |
| Passive DNS query         | `dig <domain> <type>`                                    | Queries a DNS resolver; the query is sent to the resolver, not usually directly to the target web server. |
| Capture traffic           | `tcpdump -i <interface> -nn -s 0 -w <file>.pcap`         | Requires permission to monitor the interface; captures may include sensitive data.                        |

### Finish and report

- [ ] Reconcile each discovered asset against the approved scope; exclude or flag uncertain ownership.
- [ ] Save raw outputs, screenshots, timestamps, tool versions/options, and a short interpretation.
- [ ] Rank follow-up items by exposure and potential impact, not by banner/version alone.
- [ ] Separate confirmed observations, likely inferences, and unverified leads.
- [ ] Report exposed sensitive information through the agreed secure channel; do not retain or redistribute it unnecessarily.
- [ ] Clean up temporary files and packet captures according to the engagement's data-retention rules.

**Workflow summary:** Authorization & scope → Passive OSINT → Candidate asset list → Validate ownership/scope → Approved host discovery → Targeted port/service scan → Service-specific enumeration → Evidence validation → Risk-based report → Secure cleanup.
