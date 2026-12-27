# Phishing Email Investigation & SOC L1 Triage Playbook

This is a **SOC Level 1** hands-on project. It includes:
1. A simple, step-by-step **Phishing Triage Playbook (SOP)** for SOC L1 analysts.
2. A real-world **Phishing Email Investigation** (fake Amazon email with a malicious PDF attachment).

## What I Did in This Project
- Checked email headers and authentication (`SPF`, `DKIM`, `DMARC`) to find spoofing.
- Safely extracted a suspicious PDF attachment inside a Kali Linux VM without opening it.
- Used `pdf-parser` to unpack a hidden PDF stream and find a secret phishing link.
- Checked the PDF file hash on VirusTotal to confirm it is malicious.
- Created a defanged IOC list (`iocs.csv`) and an L2 Escalation Ticket.

## Tools Used
- **Lab:** Kali Linux VM
- **Email Analysis:** PhishTool, Linux CLI (`grep`, `python3`)
- **PDF Analysis:** `pdftotext`, `pdf-parser`
- **Threat Intelligence:** VirusTotal

## Case Study 1 Summary (Fake Amazon Email)
| Item | Finding |
| :--- | :--- |
| **Verdict** | **True Positive — Malicious Phishing** |
| **Fake Brand** | Amazon (`Amázóń.cóm` using special accented letters) |
| **Sender Email** | `csamz-888636-8748325[@]kkn40hari[.]acssn[.]com[.]ng` |
| **Email Auth** | SPF: `NONE` \| DKIM: `NONE` \| DMARC: `NONE` |
| **Attachment** | `Amazon-alert-TB143CY.pdf` (52.96 KB) |
| **Hidden Link (Inside PDF)** | `hxxps[:]//www[.]linkedin[.]com/slink?code=eahagEKg` |
| **VirusTotal Result** | **8/61** security vendors flagged it as malicious (`phishing.ahoy`) |

## Folder Structure
- `playbook/L1_phishing_triage_sop.md` — Step-by-step guide for SOC L1 phishing checks.
- `case-study-1/investigation_report.md` — Full report with labeled screenshots.
- `case-study-1/L2_escalation_ticket.md` — Short ticket to escalate the case to SOC L2.
- `case-study-1/iocs.csv` — Safe (defanged) IOC list for blocking.
- `screenshots/` — Labeled proof screenshots from PhishTool, Kali Linux, and VirusTotal.
