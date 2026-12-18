# SWYNEX Web Security Review (Task 3)

## 📌 Project Overview
This repository contains the defensive web security review, proof-of-concept (PoC) evidence, severity ratings, and code-level remediation recommendations for **Task 3: Web Security Review** under the **SWYNEX Cyber Security Internship**. 

Testing was conducted in an isolated, authorized local lab environment using **DVWA (Damn Vulnerable Web Application)** hosted on Metasploitable 2. The objective was to identify high-impact OWASP Top 10 vulnerabilities and document practical defensive controls to prevent exploitation.

---

## 🖥️ Lab Environment
* **Analyst Machine:** Kali Linux (`10.0.2.15`)
* **Target Web Application:** DVWA v1.0.7 on Metasploitable 2 (`http://10.0.2.3/dvwa/`)
* **Network Setup:** VirtualBox NAT Network (Isolated Local Lab)
* **Security Level Tested:** Low (White-box / Authenticated Review)

---

## 🔍 Vulnerability Findings & Evidence

### 1. SQL Injection (SQLi) — **Critical Severity**
* **OWASP Category:** A03:2021 – Injection
* **Affected Module:** `/dvwa/vulnerabilities/sqli/`
* **Payload Used:** `' OR '1'='1`
* **Observation & Impact:** Due to unsanitized user input being concatenated directly into the backend SQL query, the condition `'1'='1'` evaluated to `TRUE` for every row. This dumped all 5 user records (`admin`, `Gordon Brown`, `Hack Me`, `Pablo Picasso`, `Bob Smith`) from the database. In a real-world app, this leads to complete database compromise and authentication bypass.

![DVWA SQL Injection](./1_dvwa_sql_injection.png)

---

### 2. Reflected Cross-Site Scripting (XSS) — **High Severity**
* **OWASP Category:** A03:2021 – Injection
* **Affected Module:** `/dvwa/vulnerabilities/xss_r/`
* **Payload Used:** `<script>alert('SWYNEX1-XSS')</script>`
* **Observation & Impact:** User input supplied in the `name` query parameter is reflected back in the HTTP response without HTML encoding. This allows arbitrary JavaScript execution in the victim's browser (`SWYNEX1-XSS` alert dialog triggered), which attackers can abuse for session cookie theft, phishing, or unauthorized actions.

![DVWA Reflected XSS](./2_dvwa_reflected_xss.png)

---

### 3. OS Command Injection (RCE) — **Critical Severity**
* **OWASP Category:** A03:2021 – Injection
* **Affected Module:** `/dvwa/vulnerabilities/exec/`
* **Payload Used:** `127.0.0.1; id`
* **Observation & Impact:** The web application passes user-supplied input directly to the underlying Linux shell. Appending `; id` executed the OS command on the server, returning `uid=33(www-data) gid=33(www-data) groups=33(www-data)`. Attackers can escalate this to read sensitive files (`/etc/passwd`) or establish a reverse shell for full server takeover.

![DVWA Command Injection](./3_dvwa_command_injection.png)

---

## 📝 Additional Defensive Observations
* **Cleartext HTTP (No TLS):** The application transmits credentials and session cookies over unencrypted HTTP (Port 80), exposing traffic to Man-in-the-Middle (MITM) eavesdropping.
* **Default Credentials:** Administrative access uses weak default credentials (`admin` / `password`), which should be rotated immediately during deployment.

---

## 🛡️ Remediation Summary

| Vulnerability | Severity | Recommended Defensive Fix |
| :--- | :--- | :--- |
| **SQL Injection** | Critical | Use **Parameterized Queries (Prepared Statements)** and ORMs; never concatenate raw user input into SQL strings. |
| **Reflected XSS** | High | Apply context-aware **Output Encoding / HTML Escaping** and enforce a strict **Content Security Policy (CSP)** header. |
| **OS Command Injection** | Critical | Avoid passing input to shell execution functions (`exec`/`system`). Use strict **Allow-list Input Validation** (accept only valid IP format). |
| **Insecure Transport** | Medium | Enforce **HTTPS (TLS 1.2/1.3)** with HSTS headers and disable default credentials. |
