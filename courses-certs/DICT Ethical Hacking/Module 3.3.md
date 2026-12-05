# Art of Performing Vulnerability Scanning

## How a Scan Works
A scanner first discovers hosts and open ports (often with Nmap), then identifies the software and versions running on them (e.g., via banners). It then matches those against a database of known vulnerabilities and produces a report. Results often include false positives, so they need validation. The report is best used as a guide for where to look.

## Types of Scans
- **Unauthenticated:** Shows only network-exposed services. A "closed" port doesn't guarantee no vulnerability, since tricks like SSH port forwarding can reach hidden services.
- **Authenticated:** Uses privileged credentials to log in and run commands like `netstat` from inside the host, giving deeper visibility.
- **Discovery:** Maps the attack surface, mainly through port scanning.
- **Full:** Enables every scanning option in the policy.
- **Stealth:** Used on production environments to avoid alerting defenders.
- **Compliance:** Driven by regulations: PCI DSS (card data, quarterly scans), HIPAA (health data), SOC 2 (cloud/tech companies), GDPR/CCPA (consumer privacy).

## Tools

**Nmap Vulners script:** limits output to CVEs above a given CVSS score.

  ```bash
  nmap -sV --script vulners --script-args mincvss=4 10.6.6.23
  ```

 **GVM (Greenbone):** A GUI-based scanner.
  - Start it with `sudo gvm-start` (check setup with `sudo gvm-check-setup`, stop with `sudo gvm-stop`).
  - Open the web UI at https://127.0.0.1:9392.
  - Use Scans → Tasks → Task Wizard, enter the target, and click Start Scan.
  - View CVEs in the report's CVEs tab and download the report as PDF.
  - Update feeds with `sudo -u gvm greenbone-feed-sync --type SCAP`.

## Planning Considerations
- **Timing:** Matters mostly on production networks, where scans create noise and congestion. Clients may also restrict scanning to off-hours.
- **Protocols:** Scan both TCP and UDP, or you'll miss UDP service vulnerabilities.
- **Topology:** Scan as close to the target as possible (e.g., on the same screened subnet) to avoid impacting intermediate devices or having firewalls skew results. Avoid scanning across WANs.
- **Bandwidth:** On limited links like VPNs or WANs, adjust settings, particularly flooding and DoS-type checks.
- **Query throttling:** Reduce concurrent attack threads and limit plugins to relevant ones (e.g., disable Windows checks for a Linux server) to lower load and crash risk.
- **Fragile systems:** Printers and IoT devices may not tolerate scans. Exempting them lowers security, so throttling is preferred over exclusion.

## Choosing an Approach: Automated vs. Manual
Use both. They do different jobs, and the best results come from layering them.

**Automated scanners (GVM/OpenVAS, Nessus, etc.)** are best for breadth and repeatability.
- Cover thousands of checks across many hosts and can run authenticated for deeper visibility.
- Produce consistent reports that can be compared over time, which suits compliance scans (e.g., PCI DSS requires regular scans).
- Weaknesses: false positives, noise on production networks, and they only find what's in their vulnerability database.

**Manual Nmap-based work** is best for precision and context.
- Lighter and easier to throttle; lets you target specific ports and services (`-sV`, targeted NSE scripts, `vulners` with `mincvss`).
- Suits fragile systems, tightly scoped tests, and validating or following up on scanner findings.
- Weaknesses: doesn't scale well, depends on tester skill, and doesn't give a compliance-ready report on its own.

### Practical Workflow
1. **Recon and discovery first.** Use passive OSINT, then Nmap host and port discovery to confirm the real attack surface and what's in scope.
2. **Automated scan next.** Run an authenticated scan where possible for the best coverage, throttled and scheduled appropriately. Add an unauthenticated scan for the attacker's-eye view.
3. **Manual validation.** Check findings with targeted Nmap scripts or other tools, remove false positives, and test whether a finding is actually exploitable.
4. **Prioritize.** Rank by severity, affected systems, asset value, and available mitigations.

### Which to Lean On
| Situation | Lean toward |
| --- | --- |
| Compliance (PCI, HIPAA, SOC 2) | Automated, scheduled, with documented reports |
| Large or recurring coverage | Automated |
| Fragile systems (printers, IoT, legacy) | Manual, targeted, or a heavily throttled scan |
| Pentest scoping and attack-surface mapping | Manual Nmap recon, then a scanner |
| Confirming a scanner finding | Manual |
| Stealth or low-impact requirements | Manual and targeted |

**Bottom line:** Automation finds candidates, manual work confirms them, and compliance drives how often and how formally you scan. Relying on only one leaves gaps. Always keep scans within written scope and the agreed time windows.

## Analyzing Results
Useful reference sources include US-CERT, CERT/CC, NIST, JPCERT, CAPEC, CVE, CWE, and CVSS.

## Handling Vulnerabilities
Scan findings must be verified, and exploitation is the ultimate validation. Check for available exploits (e.g., Metasploit modules, which generally signal high severity). Prioritize findings by considering:

- Severity and how many systems are affected
- How it was found (automated vs. manual)
- Value and business criticality of the device
- Attack vector and whether it applies to your environment
- Available workarounds or mitigations