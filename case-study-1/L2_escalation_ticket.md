# SOC L1 to L2 Escalation Ticket

- **Ticket ID:** INC-PHISH-2026-001
- **Severity:** High
- **Verdict:** True Positive — Phishing (Credential Theft)
- **From:** SOC Level 1 Analyst
- **To:** SOC Level 2 / Incident Response

## Short Summary
A phishing email pretending to be Amazon (`Amázóń.cóm`) used fake accented letters to bypass email filters and attached a malicious PDF (`Amazon-alert-TB143CY.pdf`). Email auth (`SPF`, `DKIM`, `DMARC`) was `NONE`. Unpacking the PDF in Kali Linux revealed a hidden LinkedIn redirect link (`hxxps[:]//www[.]linkedin[.]com/slink?code=eahagEKg`). VirusTotal confirmed the file is malicious (`8/61`, `phishing.ahoy`).

## Key IOCs (Defanged)
- **Sender:** `csamz-888636-8748325[@]kkn40hari[.]acssn[.]com[.]ng`
- **Domain:** `kkn40hari[.]acssn[.]com[.]ng`
- **File:** `Amazon-alert-TB143CY.pdf`
- **SHA-256:** `a4ed850661caafd4b9ec1eefc798e315f96bdc2bb5ff12914752ad280082e909`
- **Hidden URL:** `hxxps[:]//www[.]linkedin[.]com/slink?code=eahagEKg`

## What L1 Already Did
- Checked headers and auth (`SPF/DKIM/DMARC = NONE`) in PhishTool.
- Safely extracted the PDF, unpacked Object Stream 1 using `pdf-parser`, and found the hidden link.
- Checked the file hash on VirusTotal (`8/61` malicious).
- Created a safe IOC list (`iocs.csv`) for blocking.

## Next Steps for L2
1. Search company mail logs to see who else got this email and delete it from all inboxes.
2. Check Proxy/SIEM logs to see if any user clicked `linkedin[.]com/slink?code=eahagEKg`.
3. If any user clicked or opened the PDF, reset their password, revoke active sessions, and check their device in EDR.
