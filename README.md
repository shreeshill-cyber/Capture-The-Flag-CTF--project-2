# Project 2 – CTF Flags Findings

## Overview
This project demonstrates a Capture The Flag (CTF) security assessment performed on a vulnerable web application environment. The objective was to identify, exploit, and document common web application vulnerabilities such as XSS, SQL Injection, Command Injection, File Upload flaws, and Access Control weaknesses.

Each discovered flag represents successful exploitation of a specific security vulnerability.

---

## Tech Stack
- Web Application (Vulnerable Lab Environment)
- Browser Developer Tools
- Linux / Web Server Backend
- HTTP / HTTPS Requests
- Security Testing Techniques (OWASP Top 10)

---

## Project Workflow

### Day 1 – Reconnaissance & Basic Exploitation
- Identified hidden content in page source code
- Discovered hardcoded credentials in client-side code
- Located sensitive information in robots.txt file
- Extracted initial flags from exposed application components

---

### Day 2 – Injection Attacks
- Performed SQL Injection on login page
- Tested and confirmed Cross-Site Scripting (XSS) vulnerabilities
- Identified stored XSS in comment section
- Executed command injection on DNS check functionality

---

### Day 3 – Advanced Exploitation
- Exploited unrestricted file upload vulnerability using malicious payloads
- Performed Local File Inclusion (LFI) to access restricted files
- Bypassed weak access control using predictable parameters
- Extracted sensitive system and application-level flags

---

## Security Vulnerabilities Identified
- Cross-Site Scripting (XSS & Stored XSS)
- SQL Injection (SQLi)
- Command Injection
- Unrestricted File Upload
- Local File Inclusion (LFI)
- Broken Access Control
- Information Disclosure
- Hardcoded Credentials

---

## Key Security Findings

- Input validation was insufficient across multiple endpoints
- Server-side sanitization was missing in critical functions
- Sensitive files and parameters were exposed to unauthorized users
- Authentication and authorization controls were weak or predictable
- File upload restrictions could be bypassed using extension manipulation

---

## Key Learnings

- Practical understanding of OWASP Top 10 vulnerabilities
- Real-world exploitation techniques used in web security testing
- Importance of input validation and secure coding practices
- How attackers chain multiple vulnerabilities for deeper access
- Hands-on experience with CTF-style penetration testing

---

## Conclusion
This project demonstrates real-world web application security weaknesses through a structured Capture The Flag (CTF) exercise. It highlights the importance of secure coding practices, proper access control, and input validation to prevent exploitation.

---

## Author
Shree Shill – Cybersecurity Engineer