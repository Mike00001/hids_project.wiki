#  Real-time Cyber Dashboard

The **Cyber Dashboard** is the central intelligence hub of our HIDS. It provides a high-fidelity, real-time visualization of system security events, designed to reduce analyst reaction time.

##  Technology Stack
* **Backend:** FastAPI (Python 3.10+) - Manages asynchronous log tailing.
* **Communication:** WebSockets - Provides full-duplex, low-latency data streaming.
* **Frontend:** HTML5 / Tailwind CSS - Custom "Dark Cyber" themed UI.
* **Charts:** Chart.js - Dynamic rendering of performance telemetry and disk allocation.

---

##  Core Features

### 1. Security Status Grid (Multi-Module)
The top bar provides an instant health check of the four main monitoring vectors. Badges change color and labels (e.g., `STABLE` 🟢 to `CRITICAL` 🔴) based on incoming alerts.

### 2. Live Telemetry & Storage Tracking
* **System Telemetry:** Real-time line chart tracking CPU load and RAM utilization.
* **Disk Allocation:** A doughnut gauge visualizing storage saturation with color-coded thresholds (Green < 70%, Orange < 90%, Red > 90%).

### 3. Suspicious Process Audit
Integrated from **Module 3**, this section lists the top resource-consuming processes. 
* **Detection:** Automatically flags processes as `SUSPICIOUS` if they exceed 80% CPU or are executed as `root` from local/relative paths.

### 4. Incident Stream & Noise Reduction
A live feed of all system incidents with built-in features to combat **Alert Fatigue**:
* **Severity Filtering:** Toggle buttons to show/hide `INFO`, `WARNING`, or `CRITICAL` events.
* **Audio Alerts:** High-priority "Cyber Beeps" for critical security breaches.
* **Historical Persistence:** Upon connection, the dashboard automatically fetches the last 50 events from the logs.

---

##  The JSON Data Contract
To integrate with the dashboard, all Bash modules must append standardized JSON objects to `hids_system.log`.

**Example Entry:**
```json
{
  "timestamp": "14:20:05",
  "host": "trigkey",
  "module": "file_integrity",
  "severity": "CRITICAL",
  "message": "Modification detected in /etc/shadow",
  "status": "MODIFIED"
}
```
Interface Preview
<img width="1842" height="924" alt="image" src="https://github.com/user-attachments/assets/da3d24d6-f585-4e29-b0a5-39bfb145ffb2" />

<img width="1842" height="924" alt="image" src="https://github.com/user-attachments/assets/3c07da36-b7e8-461a-b980-188a5419d078" />
