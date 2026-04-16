# Phase 1: Pre-Code Research & Design Decisions

Before developing the HIDS, our team conducted extensive research on standard monitoring suites (Wazuh, OSSEC, Auditd) to understand the parameters that define modern threat detection systems.

## What separates a good monitoring tool from a bad one?
A bad monitoring tool acts purely like an unrefined `syslog` forwarder: it produces an overwhelming amount of raw data, burying the system administrator in **alert fatigue**. When an operator stops paying attention to hundreds of low-tier daily alerts, they inevitably miss the underlying true-positive threat.
In contrast, professional tools are marked by **contextualization and filtration** (Whitelisting). They generate structured, machine-readable telemetry (like JSON), segregate logs by severity levels, establish baselines rather than static bounds, and allow explicit exclusion configurations to reduce ambient noise.

## System Health
**What aspects define a healthy system?**
A healthy system retains sufficient resources to execute primary commands efficiently. Symptoms of an attack (like cryptojacking, DDoS, or memory-leaking malware) manifest through sustained high CPU utilization, saturated RAM limits resulting in OOM kills, or rapid disk consumption (e.g., filling logic bombs or uncompressed data exfiltration).
**Where does Linux expose this?** 
Data is continuously updated in virtual files under `/proc/` — specifically `/proc/loadavg` for CPU queuing and `/proc/meminfo` for memory thresholds. We poll these files rather than invoking heavier wrapper tools, guaranteeing the HIDS consumes near-zero CPU.

## Users and Activity
**How does Linux record logins?**
Successful logins are written in binary format to `/var/log/wtmp` (readable via `who`, `w`, or `last`). Failed authentication events are sent via PAM into `/var/log/btmp` (readable via `lastb`) and in raw text inside `/var/log/auth.log`.
**What looks suspicious?**
High concentrations of failed connections (indicating generic brute-force), successful logins at highly unusual hours, accounts explicitly designated `/bin/false` suddenly displaying shell activity, and unauthorized horizontal activity like executing `sudo`. 

## Processes
**How do we map execution?**
Linux manages live processes directly mapped into memory under the `/proc/[pid]` virtual directories. Tools like `ps` parse these tables to create human-readable summaries.
**What is a red flag?**
A process isn't solely suspicious by its name (e.g., malware disguising itself as `systemd`). Red flags include execution from historically untrusted temporary scopes like `/tmp` or `/dev/shm`, sustained near-100% processing loads from unrecognized daemons, or root ownership running unverified, non-system-level binaries.

## The Network
**How do you monitor listening ports?**
`ss -ulnp` (for UDP) and `ss -tlnp` (for TCP) display instantaneous mappings of listening ports to their host process PIDs.
**What constitutes suspicious network activity?**
Ports opening outside standard production expectations (`80`, `443`, `22`), processes actively listening without valid root or whitelisted designations (such as an obscure user listening on an ephemeral high port proxy mapping), or reverse-shell listeners commonly spawned by `nc` (Netcat).

## File Integrity (FIM)
**What files matter?**
The core authentication matrices (`/etc/passwd`, `/etc/shadow`, `/etc/sudoers`), key configuration (`sshd_config`), and specific `/bin/` execution binaries.
**How is it monitored without massive IO load?**
Instead of trusting file timestamps (which can easily be spoofed using the `touch -t` command), FIM establishes mathematical baseline signatures using cryptographic hashes like `sha256sum`. Future scans hash the current live file and raise critical alarms if the checksum diverges from the initial baseline read. Further, discovering that `/etc/shadow` possesses permissive `chmod` settings (should be exactly `0600` or `0640`) instantly demands an alert, as it allows offline cracking.

## Logging and Alerting
**Format standard?**
While syslog is a robust standard, professional pipelines require heavily structured JSON logs. Formats like `NDJSON` allow data forwarding engines (like Logstash, Filebeat, or our custom UX WebSocket engine) to instantly index, categorize, and conditionally format alerts without having to decode regex strings.
**Combatting Alert Fatigue:**
Our agent does not simply broadcast everything. We implemented a filtering dictionary (`config.env`) containing known configurations (e.g., Uvicorn for our dashboard is excluded from port anomalies). Alerts are sent with defined states (`CRITICAL`, `WARNING`, `INFO`), allowing visual platforms to suppress INFO output if only strict intervention is required.
