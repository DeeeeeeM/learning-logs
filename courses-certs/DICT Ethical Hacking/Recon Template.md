# [Target Project/Client Name] - Reconnaissance Log

## 1. Engagement Metadata
*   **Target Scope:** `*.example.com`, `192.168.1.0/24`
*   **Assessment Date:** YYYY-MM-DD
*   **Operator Name:** [Your Name/Identifier]
*   **Operator Source IP(s):** `X.X.X.X` (For blue team correlation)
*   **Timezone:** UTC / [Local Timezone]

---

## 2. Passive Reconnaissance Log
*Passive recon involves gathering information from public third-party sources without directly interacting with the target network.*

### 2.1 OSINT & Domain Information
*   **Registrar & WHOIS:** [Notes on creation date, registration details, or redacted fields]
*   **Google Dorks Used:** 
    *   `site:example.com filetype:pdf`
    *   `site:example.com intitle:"index of"`
*   **Leaked Credentials / Pastebins:** [Links or summaries of found leaks]

### 2.2 Passive Source Discoveries

| Date/Time (UTC) | Source / Tool | Query / Target | Key Findings / Artifacts |
| :--- | :--- | :--- | :--- |
| YYYY-MM-DD 00:00 | crt.sh | `example.com` | Discovered staging subdomains (`://example.com`) |
| YYYY-MM-DD 00:00 | Shodan / Censys | `example.com` | Identified historical IP mappings and open SSH ports |
| YYYY-MM-DD 00:00 | BuiltWith | `example.com` | Target uses WordPress 6.x and Cloudflare WAF |

---

## 3. Active Reconnaissance Log
*Active recon involves direct interaction with target systems. Exact command syntax and timestamps are mandatory for blue team alignment.*

### 3.1 Host & Service Discovery
*   **Scope Live Hosts:** [Summary of verified live infrastructure]

#### Tool Output: Nmap Sweep
*   **Command Verbatim:** `sudo nmap -sV -sC -p- -oA nmap_full_scan 192.168.1.50`
*   **Execution Time:** Start: `00:00 UTC` | End: `00:30 UTC`
```text
[Insert raw or truncated .nmap file output here]
```

### 3.2 Directory & Web Enumeration
#### Tool Output: Gobuster / Dirsearch
*   **Command Verbatim:** `gobuster dir -u https://example.com -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -o gobuster_results.txt`
*   **Execution Time:** Start: `00:40 UTC` | End: `01:10 UTC`
```text
[Insert key HTTP 200/301/403 findings here]
```

### 3.3 Active Recon Infrastructure Map

| Target IP / Host | Domain / Subdomain | Open Ports | Discovered Services & Versions | Notes / Potential Entry Points |
| :--- | :--- | :--- | :--- | :--- |
| `192.168.1.50` | `example.com` | 80/tcp, 443/tcp | Apache httpd 2.4.41, OpenSSL 1.1.1d | Outdated Apache version, needs further vulnerability check |
| `192.168.1.51` | `://example.com` | 22/tcp, 8080/tcp | OpenSSH 8.2p1, Apache Tomcat 9.0.37 | Tomcat manager login page accessible |

---

## 4. Evidential Artifacts & Files
*   **Raw Outputs Folder:** `./recon/raw/`
    *   `nmap_full_scan.xml`
    *   `gobuster_results.txt`
*   **Screenshots Location:** `./recon/screenshots/`
    *   `dev_tomcat_login.png`
