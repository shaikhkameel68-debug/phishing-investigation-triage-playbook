# SOC Level 1 — Phishing Email Triage Playbook (SOP)

## Goal
This playbook gives SOC Level 1 analysts simple, safe steps to check, block, and escalate suspected phishing emails.

---

## Step 1: Safe Setup
1. **Never click links or open attachments** on your main computer.
2. Save the raw `.eml` file and move it to a safe VM (like Kali Linux).
3. Note down the basic details: Recipient, Subject, and Date/Time.

## Step 2: Check Email Headers & Auth
Upload the `.eml` file to **PhishTool** (or check headers in Linux) and look for:
- **Fake Sender:** Does the Display Name match the real sender email and `Return-Path`?
- **Trick Characters:** Check for accented or fake letters (like `Amázóń` instead of `Amazon`) used to bypass email filters.
- **Email Auth:** Check if `SPF`, `DKIM`, and `DMARC` are `PASS`, `FAIL`, or `NONE`.
- **Sender IP:** Check the sending IP address on AbuseIPDB or VirusTotal.

## Step 3: Check Email Body & Links
- Read the email in **Plaintext/Source view**. Look for urgency, fear, or bad grammar.
- Make all URLs safe (**defang** them, like `hxxps[:]//example[.]com`) before writing them in your report.
- Check links on **URLScan.io** and **VirusTotal** without opening them directly.

## Step 4: Check Attachments Safely
- Extract the attachment using a safe command or script (do not double-click it).
- Get the file's **SHA-256 hash** (`sha256sum`) and search it on **VirusTotal**.
- If it is a PDF, use `pdftotext` to read the text and `pdf-parser` to find hidden links inside compressed streams.

## Step 5: Decide Verdict & Block (Containment)
Mark the email as **True Positive (Malicious)**, **Spam**, or **False Positive**.

If **True Positive**:
1. **Block IOCs:** Block the sender email/domain, malicious link, and file hash in the Email Gateway, Proxy, and EDR.
2. **Delete Email:** Remove the phishing email from all affected user inboxes.
3. **Check Impact:** Search SIEM or Proxy logs to see if any user clicked the link or opened the file.

## Step 6: Escalate to SOC L2
Send the ticket to SOC L2 right away if:
- A user clicked the phishing link, entered their password, or opened the file.
- Many users in the company received the same email.
- The attachment dropped malware or triggered an EDR alert.
