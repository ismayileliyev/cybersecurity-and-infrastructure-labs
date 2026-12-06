# Linux Infrastructure Hardening & Log Analysis Report

## Overview
Technical implementation report covering baseline administration, access control hardening, filesystem archiving, automated log parsing, and Bash shell standardization across hybrid RHEL and Ubuntu server environments.

## Key Technical Tasks Executed
- **Access & Privilege Hardening:** Configured granular `sudo` policies (`/etc/sudoers.d/`) and hardened OpenSSH server configurations (`PermitRootLogin no`).
- **Filesystem & Storage Management:** Managed hard/symbolic links, executed attribute-based file audits (`find`), and automated compressed archival workflows (`tar`).
- **Automated Log Parsing:** Extracted and transformed system and security logs using `grep`, Extended Regular Expressions, `awk`, and `sed`.
- **Shell Standardization:** Built repeatable environment configurations (`.bashrc`) and automated reporting pipelines via I/O redirection.

## Full Report
📄 [View Technical Implementation Report (PDF)](./Technical_Implementation_Report_Server_Provisioning_and_Automation.pdf)
