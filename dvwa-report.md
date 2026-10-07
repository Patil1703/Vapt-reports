# DVWA Vulnerability Assessment Report
Target: DVWA (Local Instance)
Tester: Sai Keerthana 

## Executive Summary
Five vulnerabilities identified manually without automated tools.
3 Critical, 1 High, 1 Medium severity.
All findings include proof-of-concept payloads and remediation guidance.

Vulnerability: SQL Injection
Location: DVWA SQLi page, User ID field
Payload used: 1' UNION SELECT user, password FROM users#
Impact: Full user table extracted, passwords cracked
CVSS Score: 9.8 (Critical)
Fix: Use parameterised queries / prepared statements

Vulnerability: Reflected XSS
Location: DVWA XSS Reflected page
Payload used: <script>alert(document.cookie)</script>
Impact: Live session cookie exposed, session hijacking possible
CVSS Score: 6.1 (Medium)
Fix: Sanitise and HTML-encode all user input before rendering

Vulnerability: Unrestricted File Upload + RCE
Location: DVWA File Upload page
Payload used: shell.php webshell
Impact: Remote code execution as www-data, /etc/passwd read
CVSS Score: 9.9 (Critical)
Fix: Whitelist file types, validate MIME server-side, block execution in upload directory

Vulnerability: Command Injection
Location: DVWA Command Injection page, IP address field
Payload used: 127.0.0.1; cat /etc/passwd
Impact: Arbitrary OS command execution, /etc/passwd exposed
CVSS Score: 9.8 (Critical)
Fix: Never pass user input directly to OS commands. 
Use allowlists — only permit valid IP address format.

Vulnerability: Stored XSS
Location: DVWA XSS Stored page, Message field
Payload: <script>alert('stored XSS')</script>
Impact: Persistent malicious script stored in database, 
executes in every visitor's browser automatically.
Can steal session cookies of all users including admins.
CVSS Score: 8.8 (High)
Fix: Sanitise and HTML-encode input on both input and output.
Implement Content Security Policy (CSP) headers.
