The User Activity module monitors who is logging into the system, from where, and their administrative footprint. It is critical for detecting compromised accounts, brute force attempts, and privilege escalation (e.g., unauthorized `sudo` commands).

## Monitored Metrics & Thresholds

This module relies on native authentication logs (`/var/log/auth.log`), historical login records (`last`, `lastb`), and local account databases (`/etc/passwd`).

* **Failed Logins:** Evaluates the `auth.log` or `lastb` database to track failed connection attempts. The current count is sent continuously via `INFO` messages to update the dashboard widget. Triggers a `CRITICAL` alert if the count exceeds **5 failed attempts**.
* **Privileged Sudo Actions:** Scans logs for recent `sudo` execution. Creates a `WARNING` entry to ensure the administrator is aware of elevated activity.
* **UID 0 Verification:** Systematically inspects `/etc/passwd` for any account possessing `UID 0` (Root privileges). If an account other than `root` returns UID 0, a `CRITICAL` alert is immediately triggered.

## Output Format (NDJSON)
When evaluated, the script appends a single NDJSON line directly into the centralized `hids_system.log`.

**Example Payload:**
```json
{"timestamp":"2026-04-15 22:20:00","host":"hids-server","module":"user_activity","severity":"CRITICAL","message":"High number of failed login attempts (7)"}
```
