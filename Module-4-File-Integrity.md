# Module 4: File Integrity Monitoring (FIM)

The File Integrity Monitoring module is responsible for detecting unauthorized changes to critical system configuration files. It uses cryptographic hashing to identify tampering.

## Core Mechanism

The FIM process follows a two-step verification cycle:
1. Baseline Generation: During the initial execution, the script calculates SHA-256 hashes for all protected files and stores them in a local baseline directory.
2. Integrity Verification: During subsequent scans, the script recalculates hashes and compares them to the baseline. Any mismatch triggers a high-severity alert.


The following critical files are monitored:
* /etc/passwd and /etc/shadow (User and password management)
* /etc/sudoers (Administrative privileges)
* /etc/ssh/sshd_config (Remote access configuration)

## Permissions Audit

Beyond hashing, the module verifies that sensitive files maintain secure permission sets (e.g., chmod 600 for /etc/shadow) and scans the /etc directory for any world-writable files that could be exploited for privilege escalation.

## Data Structure

Each integrity violation is logged as a critical event.

Example Output:
{"timestamp":"2026-04-15 16:05:01","host":"hids-server","module":"file_integrity","severity":"CRITICAL","message":"Modified: /etc/shadow"}