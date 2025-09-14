# Nikto Web Vulnerability Scan — README

## Overview
This repository contains the results and documentation for **Nikto Web Vulnerability Scanning** performed as part of the internship tasks.  
The objective was to run a vulnerability scan on a target web application using **Nikto v2.5.0** and analyze the findings.  
The results are based on the provided screenshot readings of the Nikto scan output.

---

## Contents
- `nikto_scan_results.txt` — Raw Nikto scan results (to be saved from terminal or screenshot).  
- `nikto_detailed_report_final.pdf` — Detailed PDF report with objectives, steps, findings, significance, and recommendations.  
- `screenshots/` — Folder containing screenshot evidence of the Nikto scan.  
- `README.md` — This documentation file.  

---

## Environment
- **OS:** Kali Linux (VirtualBox VM)  
- **Tool:** Nikto v2.5.0  
- **Target Hostname:** `example.com`  
- **Target IP (one of several):** `23.215.0.138`  
- **Target Port:** 80 (HTTP)  
- **Command Executed:**  
```bash
nikto -h http://93.184.216.34 --host example.com
```

---

## Findings (from screenshot)
- Multiple IPs detected — domain resolves to several IPv4 and IPv6 addresses (possibly load balancing or CDN).  
- No server banner retrieved — reduces server fingerprinting.  
- Missing security headers:  
  - `X-Frame-Options` header not present → vulnerable to clickjacking.  
  - `X-Content-Type-Options` header not set → vulnerable to MIME-type sniffing attacks.  
- Scan started: 2025-09-14 21:33:10 (GMT+5.5).  

---

## Security Significance
- **Clickjacking:** Without `X-Frame-Options`, the site can be embedded into iframes on malicious sites, tricking users into unintended clicks.  
- **MIME Sniffing:** Without `X-Content-Type-Options: nosniff`, browsers may interpret files incorrectly, increasing the risk of cross-site scripting (XSS).  
- **Banner Hiding:** Server does not reveal banner information, which is a positive step in reducing exposure.  

---

## Recommendations
1. **Add missing security headers**:  
   - `X-Frame-Options: SAMEORIGIN`  
   - `X-Content-Type-Options: nosniff`  
2. **Enable HTTPS** using TLS/SSL for secure communication.  
3. **Implement Content Security Policy (CSP)** for modern protection.  
4. **Run periodic vulnerability scans** with Nikto, OWASP ZAP, or Burp Suite.  
5. **Patch & update web server software** regularly.  

---

## Deliverables for GitHub
1. `nikto_scan_results.txt` — Raw scan results file.  
2. `README.md` — This documentation file.  
3. `screenshots/` — Folder containing screenshot evidence.  
4. `nikto_detailed_report_final.pdf` — Formal detailed report.  
5. *(Optional)* `demo_video.mp4` — Screencast demonstrating the scan process and interpretation.  

---

## Quick Reproduction Steps
1. Boot Kali Linux VM.  
2. Open terminal and run:  
   ```bash
   nikto -h http://<IP> --host <domain>
   ```  
3. Wait for results and export using output options (e.g., `-o nikto_scan_results.txt`).  
4. Save screenshots and include them in the repository.  
5. Document results in PDF and README.  

---


