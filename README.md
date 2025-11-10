# Vulnerable Quiz Portal: Comprehensive Security Assessment

## 📖 Project Overview

This repository contains a complete **web application penetration test report** of an ASP.NET Quiz Portal, conducted as part of the Buildables Fellowship program. The assessment identified 11 distinct vulnerabilities across multiple risk categories, demonstrating a systematic approach to application security testing.

The engagement revealed critical security flaws including SQL injection, cross-site scripting, broken access controls, and extensive information disclosure that could lead to complete system compromise.

## 🎯 Assessment Summary

### Vulnerability Breakdown:
- **Critical:** 2 vulnerabilities
- **High:** 4 vulnerabilities  
- **Medium:** 2 vulnerabilities
- **Low:** 2 vulnerabilities
- **Informational:** 1 finding

### Key Attack Vectors:
- **SQL Injection:** Authentication bypass and database compromise
- **Stored XSS:** Persistent client-side attacks affecting all users
- **IDOR:** Unauthorized data access through parameter manipulation
- **Information Disclosure:** Source code and configuration exposure
- **Security Misconfigurations:** Multiple IIS and ASP.NET hardening issues

## 🔍 Critical Findings

| Vulnerability | Severity | Impact |
| :--- | :--- | :--- |
| **WEB-001:** Source Code Exposure | Critical | Complete application blueprint disclosure |
| **WEB-002:** SQL Injection in Login | Critical | Full database compromise & authentication bypass |
| **WEB-003:** Stored XSS | High | Session hijacking & privilege escalation |
| **WEB-004:** IDOR | High | Unauthorized data access |
| **WEB-005:** Insecure ViewState | High | Potential remote code execution |

## 🛠️ Testing Methodology

### Assessment Framework:
- **OWASP Web Security Testing Guide (WSTG)** compliance
- **OWASP Top 10 2021** vulnerability mapping
- Manual penetration testing with automated validation

### Tools Used:
- **Burp Suite Professional:** Proxy, Repeater, Scanner
- **sqlmap:** SQL injection automation
- **Nikto:** Web server scanning
- **curl & custom scripts:** Header analysis and reconnaissance
- **Browser DevTools:** Client-side analysis

## 📂 Repository Contents

- `Quiz_Portal_Vulnerability_Assessment_Report.pdf` - Complete 36-page technical report
- `README.md` - This overview file

## ⚡ Exploitation Highlights

### Successful Attack Chain:
1. **Reconnaissance:** Information disclosure via headers and directory listing
2. **Initial Access:** SQL injection bypassing authentication
3. **Privilege Escalation:** Cookie manipulation and IDOR exploitation
4. **Persistence:** Stored XSS for ongoing client compromise
5. **Data Exfiltration:** Database extraction and sensitive information access

### Critical Evidence:
- Source code retrieval via `X-SourceFiles` header decoding
- Database compromise through SQL injection
- Cross-site scripting affecting all application users
- Authorization bypass via insecure direct object references

## 🛡️ Security Recommendations

### Immediate Actions:
- Implement parameterized queries to prevent SQL injection
- Enable proper input validation and output encoding
- Configure secure cookie attributes (HttpOnly, Secure)
- Disable debugging features and information-disclosing headers

### Long-term Strategy:
- Establish secure development lifecycle (SDLC)
- Implement web application firewall (WAF)
- Conduct regular security assessments and code reviews
- Provide developer security training

## ⚠️ Important Disclaimer

**This assessment was conducted on a deliberately vulnerable educational application in a controlled lab environment. All testing was performed ethically with proper authorization and for security research purposes only.**

## 👨‍💻 Security Analyst

**Ehmaan Shafqat**  
- [Email](mailto:ehmaanshafqat@gmail.com)

---
