# 🔍 Module 1: System Health

The System Health module is responsible for the continuous monitoring of core hardware resources. It ensures the server is not experiencing resource exhaustion, which could indicate a Denial of Service (DoS) attack, a memory leak, or a runaway process.

## 📊 Monitored Metrics & Thresholds

This module relies on native Linux files (`/proc/loadavg`, `/proc/meminfo`) and commands (`df`) for lightweight, real-time data gathering.

* **CPU Load:** Triggers a `CRITICAL` alert if the system load exceeds `(Number of CPU Cores * 2)`.
* **Memory Usage:** Triggers a `WARNING` alert if RAM consumption exceeds **85%**.
* **Disk Usage:** Triggers a `CRITICAL` alert if the root partition (`/`) consumption exceeds **90%**.

## 📤 Output Format (NDJSON)
When a threshold is breached (or if the system is healthy), the module generates a single NDJSON line directly into the centralized `hids_system.log`.

**Example Payload:**
```json
{"timestamp":"2026-04-15 14:30:00","host":"hids-server","module":"system_health","status":"HIGH_MEMORY","severity":"WARNING","load":"1","memory":"88","disk":"45","message":"High memory usage"}