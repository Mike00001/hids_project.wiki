# Module 3: Process and Network Audit

This module serves as the primary detection engine for unauthorized network activity and suspicious process execution. It performs real-time scans of active sockets and the process tree.

## Security Checks

The audit engine performs three distinct security verifications:
1. High Resource Consumption: Detection of any process exceeding 70 percent CPU utilization.
2. Execution Path Verification: Identification of processes running from volatile or temporary directories such as /tmp, /dev/shm, or /var/tmp.
3. Network Socket Analysis: Verification of all listening ports against a defined security policy.

## Whitelisting Policy

To minimize false positives, the following services and ports are whitelisted:
* Ports: 22 (SSH), 80 (HTTP), 443 (HTTPS), 53 (DNS).
* Processes: tailscaled, systemd-resolve, uvicorn, systemd-network.

## Data Structure

Findings are reported as individual events to the log file for immediate dashboard visualization.

Example Output:
{"timestamp":"2026-04-15 15:20:10","host":"hids-server","module":"process_network","severity":"CRITICAL","message":"Port: 9999 (nc)"}