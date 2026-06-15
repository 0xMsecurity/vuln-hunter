#vuln-hunter

# OWASP Juice Shop – Vulnerability Assessment Report

## Introduction
OWASP Juice Shop is an intentionally vulnerable web application used for security training and awareness. It contains numerous vulnerabilities aligned with the OWASP Top 10. This project focuses on identifying, exploiting, and documenting these vulnerabilities in a controlled and ethical environment.

## Objective
The objective of this project is to:
- Identify and exploit vulnerabilities from the OWASP Top 10
- Understand how these vulnerabilities work in real-world scenarios
- Analyze their impact on application security
- Provide practical remediation strategies

---

## Setup and Installation

The application was deployed using Docker:

docker pull bkimminich/juice-shop  
docker run --rm -p 3000:3000 bkimminich/juice-shop  

Application URL:
http://localhost:3000

---

# Exploit Reports

---

## 1. Reflected Cross-Site Scripting (XSS)

### Vulnerability Type
Reflected XSS

### How It Was Exploited
1. Navigated to the search functionality.
2. Injected the following payload into the search field:
   <img src=x onmouseover=alert(document.cookie)>
3. The application reflected user input without sanitization.
4. The browser executed the JavaScript when hovering over the element.
5. The alert displayed session cookies.

### Impact
- Session hijacking through cookie theft
- Unauthorized access to user accounts
- Execution of malicious scripts in user browsers
- Phishing and credential harvesting

### Remediation
- Sanitize and validate all user inputs
- Encode output before rendering
- Implement Content Security Policy (CSP)
- Use HttpOnly and Secure cookie flags
- Avoid inline JavaScript execution

---

## 2. SQL Injection (Authentication Bypass)

### Vulnerability Type
SQL Injection

### How It Was Exploited
1. Intercepted login request:
   POST /rest/user/login
2. Injected payload in email field:
   ' OR 1=1 --
3. Sent request:
   {"email": "' OR 1=1 --", "password": "test"}
4. The query returned a valid user without password validation.
5. Successfully logged in as admin.

### Impact
- Authentication bypass
- Unauthorized admin access
- Data exposure and manipulation
- Full system compromise

### Remediation
- Use prepared statements
- Validate and sanitize inputs
- Avoid exposing SQL errors
- Apply least privilege to database users

---

## 3. Information Disclosure via JavaScript Analysis

### Vulnerability Type
Information Disclosure / Forced Browsing

### How It Was Exploited
1. Opened Developer Tools.
2. Inspected JavaScript files.
3. Identified hidden route:
   /#/score-board
4. Accessed it directly via URL.

### Impact
- Exposure of hidden functionality
- Increased attack surface
- Potential discovery of sensitive endpoints

### Remediation
- Do not rely on hidden routes for security
- Enforce server-side access control
- Minimize sensitive data in client-side code

---

## 4. Broken Access Control – Web3 Sandbox

### Vulnerability Type
Broken Access Control

### How It Was Exploited
1. Analyzed JavaScript routes.
2. Discovered hidden endpoint:
   /#/web3-sandbox
3. Accessed directly via browser.
4. Sandbox loaded without authentication.

### Impact
- Exposure of internal development tools
- Unauthorized feature access
- Increased risk of further exploitation

### Remediation
- Implement role-based access control
- Restrict sensitive endpoints
- Remove development tools from production

---

## 5. Sensitive Data Exposure – Confidential Document

### Vulnerability Type
Sensitive Data Exposure

### How It Was Exploited
1. Used OWASP ZAP for scanning.
2. Discovered endpoint:
   /ftp
3. Accessed file:
   /ftp/acquisitions.md
4. Retrieved confidential data.

### Impact
- Leakage of sensitive business data
- Financial and reputational damage
- Increased risk of targeted attacks

### Remediation
- Protect sensitive directories
- Remove confidential files from public access
- Disable directory listing
- Store files securely outside web root

---

## 6. Cross-Site Request Forgery (CSRF)

### Vulnerability Type
CSRF

### How It Was Exploited
1. Observed profile update request:
   POST /profile
   username=test
2. No CSRF token present.
3. Created malicious HTML page:
   <form action="http://localhost:3000/profile" method="POST">
     <input name="username" value="CSRFVictim123">
   </form>
4. Submitted form while authenticated.
5. Username changed without user consent.

### Impact
- Unauthorized actions on behalf of users
- Account manipulation
- Data integrity compromise

### Remediation
- Implement CSRF tokens
- Use SameSite cookie attribute
- Validate origin and referer headers

---

## Ethical Hacking Considerations

- All testing was performed in a controlled environment
- No unauthorized systems were targeted
- Techniques were used strictly for educational purposes
- Responsible disclosure principles were followed

---

## Conclusion

This assessment identified multiple critical vulnerabilities aligned with the OWASP Top 10. These issues demonstrate how improper input validation, weak access control, and insecure configurations can compromise an application. Implementing proper security controls significantly reduces risk and improves application resilience.

