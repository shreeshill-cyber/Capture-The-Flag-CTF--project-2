---

````markdown id="ctf_full_report_002"
# 🚩 Project 2 – CTF Flags Findings Report

## 📌 Overview
This project is a Capture The Flag (CTF) exercise where multiple web application vulnerabilities were identified and exploited in a controlled environment. Each flag represents successful exploitation of a security weakness such as XSS, SQL Injection, Command Injection, File Inclusion, and insecure configurations.

---

## 🎯 Objective
- Identify and exploit common web application vulnerabilities
- Extract hidden flags from insecure systems
- Understand real-world attack techniques
- Document exploitation steps and results

---

## 🚩 Flags Captured

---

### 🔐 Flag 1
- **Vulnerability:** Hidden content + XSS
- **Description:** Page source contained hidden flag and was vulnerable to XSS
- **Exploitation:** Viewed page source and injected XSS payload in input field
- **Result:** `flag{f76sdfkg6sjf}`

---

### 🔐 Flag 2
- **Vulnerability:** XSS / Input Injection
- **Description:** Networking page DNS input field was vulnerable
- **Exploitation:** Injected XSS payload into input field
- **Result:** `flag{ksdnd99dkas}`

---

### 🔐 Flag 3
- **Vulnerability:** Stored XSS
- **Description:** Comment section vulnerable to stored XSS
- **Exploitation:** Injected script:
```html id="xss1"
<script>alert('xss')</script>
````

* **Result:** `flag{sd7fk1nctx}`

---

### 🔐 Flag 4

* **Vulnerability:** Command Injection
* **Description:** Networking page allowed system command execution
* **Exploitation:** Accessed `/etc/passwd`
* **Result:** `flag{nckd97dk6sh2}`

---

### 🔐 Flag 5

* **Vulnerability:** Unrestricted File Upload
* **Description:** VR Planner allowed malicious file upload
* **Exploitation:** Uploaded PHP webshell (`shell.php.jpg`)
* **Result:** `flag{mmssdi73g}`

---

### 🔐 Flag 6

* **Vulnerability:** Unrestricted File Upload
* **Description:** File upload bypass using double extension
* **Exploitation:** Uploaded malicious file (`shell.php.jpg`)
* **Result:** `flag{ld8skd62hdd}`

---

### 🔐 Flag 7

* **Vulnerability:** SQL Injection
* **Description:** Login page vulnerable to SQL injection
* **Exploitation:** Injected payload:

```sql id="sql1"
admin'--
```

* **Result:** `flag{bcs92sjsk233}`

---

### 🔐 Flag 8

* **Vulnerability:** Hardcoded Credentials
* **Description:** Login page contained credentials in client-side code
* **Exploitation:** Inspected page source (HTML/JS)
* **Result:** `flag{87fsdkf6djf}`

---

### 🔐 Flag 9

* **Vulnerability:** Information Disclosure (robots.txt)
* **Description:** Sensitive data exposed in robots.txt
* **Exploitation:** Accessed:

```
/robots.txt
```

* **Result:** `flag{dkkdudfkdy23}`

---

### 🔐 Flag 10

* **Vulnerability:** Command Injection
* **Description:** DNS check tool vulnerable to command execution
* **Exploitation:**

```
www.example.com | cat /app/vendors.txt
```

* **Result:** `flag{ksdnd99dkas}`

---

### 🔐 Flag 11

* **Vulnerability:** Command Injection
* **Description:** DNS input allowed command chaining
* **Exploitation:**

```
8.8.8.8 | cat vendors.txt
```

* **Result:** `flag{opshdkasy78s}`

---

### 🔐 Flag 12

* **Vulnerability:** Command Injection
* **Description:** networking.php vulnerable to system command execution
* **Exploitation:** Attempted `/etc/passwd` access via injection
* **Result:** `flag{hsk23oncsd}`

---

### 🔐 Flag 13

* **Vulnerability:** Command Injection
* **Description:** souvenirs.php vulnerable to system command execution
* **Exploitation:**

```
shirt;system('cat /etc/passwd')
```

* **Result:** `flag{jdka7sk23dd}`

---

### 🔐 Flag 14

* **Vulnerability:** Broken Access Control
* **Description:** Admin page used predictable ID parameter
* **Exploitation:**

```
/admin_legal_data.php?admin=87
```

* **Result:** `flag{dks93jdlsd7dj}`

---

### 🔐 Flag 15

* **Vulnerability:** Local File Inclusion (LFI)
* **Description:** disclaimer.php vulnerable to file path manipulation
* **Exploitation:**

```
disclaimer.php?page=old_disclaimers/disclaimer_1.txt
```

* **Result:** `flag{dksdf7sjd5sg}`

---

## 🛠️ Vulnerabilities Covered

* SQL Injection (SQLi)
* Cross-Site Scripting (XSS & Stored XSS)
* Command Injection
* File Upload Vulnerabilities
* Local File Inclusion (LFI)
* Hardcoded Credentials
* Broken Access Control
* Information Disclosure (robots.txt)

---

## 📊 Summary

This CTF exercise demonstrated multiple real-world web application vulnerabilities and their exploitation methods. Each flag represents successful identification and exploitation of security flaws.

---

## 👤 Author

Shree Shill
Cybersecurity Bootcamp – Project 2 CTF

```

---

If you want next step, I can:
- :contentReference[oaicite:0]{index=0}
- or :contentReference[oaicite:1]{index=1}
- or :contentReference[oaicite:2]{index=2}
```
