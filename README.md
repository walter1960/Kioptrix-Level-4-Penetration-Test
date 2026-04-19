# Kioptrix: Level 4 Penetration Test Report

## Project Overview
This repository documents the technical assessment and successful exploitation of the Kioptrix Level 4 (#4) vulnerable machine. The challenge involved sophisticated web application attacks (SQL Injection), escaping restricted shell environments, and leveraging database administrative functions for final privilege escalation to root.

## Technical Methodology

### 1. Information Gathering & Enumeration
- **Service Discovery**: Performed port scanning and service enumeration, identifying port 80 (HTTP) and port 445 (SMB) as critical areas of focus.
- **SMB Enumeration**: Utilized specialized tools to identify system usernames, facilitating targeted authentication analysis.

### 2. Vulnerability Research & Exploitation
- **Web Application Exploitation**: Identified a critical SQL Injection vulnerability in the web login portal. Exploited this vulnerability to bypass authentication and extract system user credentials.
- **Restricted Shell Escape**: Upon gaining initial access via SSH, the session was confined to a restricted shell (lshell). Leveraged command substitution techniques to escape the restricted environment and gain a standard TTY shell.

### 3. Privilege Escalation
- **Database Logic Attack**: Identified that the MySQL service was running with high privileges.
- **MySQL UDF Exploitation**: Utilized the User-Defined Function (UDF) capability within MySQL (specifically `sys_exec`) to execute administrative system commands, ultimately achieving full root access.

## Technical Evidence

### Evidence Archive
- **Location**: `evidence/`
- **`kioptrix4.webm`**: Documentation of the SQL Injection vulnerability and initial shell access.
- **`kioptrix4_terminate.webm`**: Detailed walkthrough of the restricted shell escape and UDF-based privilege escalation.
- **`informations.png`**: Technical screenshot capturing critical system metadata and proof of root access.

---
*Technical Portfolio: Offensive Security & Advanced Post-Exploitation*
