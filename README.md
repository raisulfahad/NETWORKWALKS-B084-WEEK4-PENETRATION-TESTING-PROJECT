# Mediroza General Hospital — Black-Box Penetration Test

A full black-box web application penetration test and vulnerability assessment conducted against a simulated hospital web application (`medirozahospital.com`) as part of the NetworkWalks penetration testing training program (Batch B083, Week 4).

> **Educational engagement.** This was a controlled, written-authorization-only exercise against a training target provided by NetworkWalks. All sensitive data recovered during testing (patient details, staff PII, session tokens, cracked passwords) has been redacted in the final report. No techniques here were, or should be, used against any system without explicit written permission from its owner.

## 📋 Engagement Overview

| | |
|---|---|
| **Client** | Mediroza General Hospital (training target) |
| **Type** | Full Black-Box Web Application Penetration Test |
| **Target** | `https://medirozahospital.com` |
| **Duration** | 5 days (+ 1-day verification/recon follow-up) |
| **Environment** | Kali Linux (VirtualBox) |
| **Methodology** | OWASP Web Security Testing Guide (WSTG) |
| **Overall Risk Rating** | **CRITICAL** |

## 🎯 Objectives

The engagement was scoped around three milestones:

1. **Initial Access** — Assess the external attack surface and patient portal authentication to determine whether confidential patient lab reports could be accessed without authorization.
2. **Cryptographic Strength Verification** — Evaluate the strength of password-based encryption protecting the recovered patient PDF reports.
3. **Server & Data Exposure** — Identify server misconfigurations or exposed files capable of leaking internal organizational data (staff/shareholder records).

## 🔍 Methodology & Tools

- **Reconnaissance:** `nmap`, `whois`, `dnsrecon`, `dig`, `whatweb`, `wafw00f`, `curl`, `ffuf`
- **Authentication & Authorization Testing:** Manual SQL injection, session/parameter manipulation via `curl`
- **Cryptographic Auditing:** `pdf2john.pl`, John the Ripper, Hashcat (mode 10500) against `rockyou.txt`
- **Data Exposure Verification:** `wget`, `file`, `grep` against exposed server artifacts

## 🚨 Summary of Findings

Seven vulnerabilities were confirmed, spanning authentication, access control, cryptography, server configuration, and information disclosure — plus weak perimeter email/DNS authentication (SPF/DMARC/DNSSEC).

| ID | Finding | Severity | CVSS v3.1 |
|----|---------|----------|-----------|
| F-01 | SQL Injection → Patient Portal authentication bypass | 🔴 Critical | 9.8 |
| F-02 | Insecure Direct Object Reference (IDOR) on patient lab reports | 🔴 Critical | 9.1 |
| F-03 | Unauthenticated exposure of internal SQL database backup | 🔴 Critical | 9.1 |
| F-04 | Weak password protection on encrypted patient PDF reports | 🟠 High | 7.5 |
| F-05 | Directory listing enabled on legacy path (`/old/`) | 🟠 High | 7.5 |
| F-06 | Sensitive application paths disclosed via `robots.txt` | 🟡 Medium | 5.3 |
| F-07 | Verbose MySQL error messages exposed on login | 🟡 Medium | 5.3 |

### Attack chain highlights

- **Patient ePHI compromise:** Verbose MySQL errors on the login page (F-07) revealed the backend query structure, enabling a SQL injection authentication bypass (F-01) straight into the patient portal. From there, an IDOR on the document download endpoint (F-02) allowed sequential retrieval of other patients' lab reports, and weak dictionary-based PDF passwords (F-04) were cracked in roughly one second using John the Ripper.
- **Internal database exposure:** `robots.txt` disclosed a legacy `/old/` path (F-06), which had directory listing enabled (F-05) and exposed an unauthenticated SQL backup file (F-03) containing staff PII, salaries, and shareholder equity records.

## 🛠️ Remediation Roadmap

| Priority | Timeframe | Key Actions |
|----------|-----------|--------------|
| 1 — Immediate | 0–24 hrs | Remove exposed backup/legacy directory, disable directory indexing, patch login query with parameterized statements |
| 2 — Short-term | 1–7 days | Enforce ownership checks on download endpoint, move to non-sequential (UUID) IDs, strengthen PDF encryption |
| 3 — Medium-term | 7–14 days | Suppress verbose errors in production, sanitize `robots.txt`, full code audit |
| 4 — Infrastructure | 7–14 days | Enforce strict SPF/DMARC, enable DNSSEC, tune WAF rules |

## 📄 Report Structure

The full report (`Mediroza_General_Hospital_Final_Consolidated_Penetration_Testing_Report.pdf`) follows a professional pentest report format:

1. Document Control & Engagement Metadata
2. Table of Contents
3. Executive Summary & Vulnerability Matrix
4. Scope, Rules of Engagement & Methodology
5. Reconnaissance & Infrastructure Posture
6. Detailed Technical Findings (F-01–F-07) with CVSS scoring and evidence
7. Overall Risk Summary
8. Milestone Completion Summary
9. Remediation Roadmap
10. Conclusion & Disclaimer
- Appendices: Evidence Register, Command Logs, Cross-Document Reconciliation

## ⚠️ Disclaimer

This project was conducted in a controlled environment for educational purposes only, against a target explicitly authorized for security testing by NetworkWalks. These techniques must never be applied to any system without explicit written permission from its owner. All personal/sensitive data recovered during testing has been redacted in this repository and the accompanying report.

## 👤 Author

**MD Raisul Fahad**
Penetration Tester (Training Engagement) — NetworkWalks Batch B084
