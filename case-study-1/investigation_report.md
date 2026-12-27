# Phishing Investigation Report — Case Study 1 (Fake Amazon Email)

## 1. Summary
A suspicious email pretending to be from **Amazon** (`Amázóń.cóm`) was analyzed in a safe Kali Linux VM. The attacker used special accented letters to bypass email filters, had no email authentication (`SPF`, `DKIM`, `DMARC` = `NONE`), and attached a fake PDF (`Amazon-alert-TB143CY.pdf`). By unpacking the PDF in Kali Linux, I found a hidden LinkedIn redirect link (`linkedin.com/slink?code=eahagEKg`) used to steal user logins. VirusTotal confirmed the PDF is malicious (**8/61** vendors, `phishing.ahoy`).

**Final Verdict:** **True Positive — Malicious Phishing (Credential Theft)**

---

## 2. Email Header & Auth Check

### What I Found
- **Display Name:** `Amázóń.cóm` (Fake Amazon name using accented letters)
- **Subject:** `[1407773]: Aććóúńť Lóćkéd #219-6044388-847` (Creates fear/urgency and uses fake letters to bypass filters)
- **Sender / Return-Path:** `csamz-888636-8748325[@]kkn40hari[.]acssn[.]com[.]ng` (Not an official Amazon domain)
- **Date:** `2023-07-03T19:04:50Z`
- **Email Body:** Only says `REF - 4669109209` to make the victim curious and open the PDF.

![PhishTool Details](../screenshots/01_phishtool_details.png)

### Authentication Check
- **SPF:** `NONE` (No SPF record found for `kkn40hari[.]acssn[.]com[.]ng`)
- **DKIM:** `NONE` (0 signatures)
- **DMARC:** `NONE` (No DMARC record)
- **Mail Server:** Sent through Microsoft 365 (`40.107.92.102`), which means the attacker likely used a hacked or fake Microsoft account.

![PhishTool Authentication](../screenshots/02_phishtool_auth.png)

---

## 3. PDF Attachment Analysis

### File Details
- **File Name:** `Amazon-alert-TB143CY.pdf`
- **File Size:** `52.96 KB`
- **MD5:** `137ccec5782e01c331e2fe2ef227d0ee`
- **SHA-1:** `3e48e290d96d64f8fca0cf659e28bdb2a234e844`
- **SHA-256:** `a4ed850661caafd4b9ec1eefc798e315f96bdc2bb5ff12914752ad280082e909`
- **PDF Flags:** `No JavaScript`, `No automatic action`, `Not encrypted`. This shows it is a phishing lure (meant to get a click), not a direct exploit.

![PhishTool Attachments](../screenshots/03_phishtool_attachments.png)

### Text Inside the PDF (`pdftotext`)
Using `pdftotext` safely in Kali Linux, I saw a fake Amazon warning saying the user's account is on hold and orders are canceled. It also had poor English (*"Ip-address"*, *"Deliberate wrong inputs are criminally pursued and indicated"*), which is a clear phishing red flag.

### Finding the Hidden Link (`pdf-parser`)
Basic text search (`strings`) did not show any link because the attacker hid it inside a compressed PDF stream (`/ObjStm`, Object 1). I used `pdf-parser -o 1 -f Amazon-alert-TB143CY.pdf | grep -iE 'URI'` to unpack it and found the hidden link:
- **Hidden Link:** `hxxps[:]//www[.]linkedin[.]com/slink?code=eahagEKg`
- **Why LinkedIn?** Attackers abuse trusted sites like LinkedIn shortlinks so security filters think the link is safe, and then it redirects the victim to a fake Amazon login page.

![PDF URI Extraction](../screenshots/04_pdf_uri_extraction.png)

---

## 4. VirusTotal Check
- **Result:** **8/61 security vendors** flagged `Amazon-alert-TB143CY.pdf` as malicious.
- **Threat Name:** `phishing.ahoy`
- **Detections:** ESET-NOD32 (`PDF/Phishing.Agent.AHOY Trojan`), Avast & AVG (`PDF:MalwareX-gen [Phish]`), Avira (`PHISH/PDF.Agent`), WithSecure (`Phishing.PHISH/PDF.Agent`), Cynet (`Malicious`).

![VirusTotal Detection](../screenshots/05_virustotal_pdf.png)

---

## 5. MITRE ATT&CK Mapping
| Tactic | Technique ID | Technique Name | What Happened |
| :--- | :--- | :--- | :--- |
| **Initial Access** | `T1566.001` | Spearphishing Attachment | Attacker sent a malicious PDF (`Amazon-alert-TB143CY.pdf`) |
| **Defense Evasion** | `T1036` | Masquerading | Attacker faked Amazon's name using special letters (`Amázóń.cóm`) |
| **Defense Evasion** | `T1027` | Obfuscated Files or Information | Attacker hid a LinkedIn redirect link inside a compressed PDF stream |

---

## 6. Recommended Actions
1. **Block IOCs:** Block the sender domain (`kkn40hari[.]acssn[.]com[.]ng`), sender email, PDF SHA-256 hash, and the LinkedIn link on the Email Gateway, Proxy, and EDR.
2. **Remove Email:** Search and delete this email from all company mailboxes.
3. **Check Logs:** Search Proxy/SIEM logs to see if any user clicked `linkedin[.]com/slink?code=eahagEKg`. If yes, reset their password and sign them out of all sessions.
