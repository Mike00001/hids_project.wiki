# HIDS

Welcome to the documentation for the HIDS project. This Host Intrusion Detection System is designed to monitor, detect, and report suspicious activity on Linux systems using only native tools and Bash scripting.

## The Mission
In a world of complex, bloated security software, **Cyber Sentinel** returns to the fundamentals. Our mission is to ensure that managed machines remain available, reliable, and secure by listening to what the operating system is telling us—without relying on third-party software.

---

##  Project Scope
Our HIDS is divided into five core monitoring pillars, each represented by a dedicated script module:

1.  **System Health:** Monitoring resource stress (CPU, RAM, Disk).
2.  **User Activity:** Auditing logins and suspicious behavioral patterns.
3.  **Process & Network:** Identifying malicious processes and unauthorized listening ports.
4.  **File Integrity (FIM):** Detecting tampering in critical system configurations.
5.  **Alerting & Visualization:** Surfacing high-priority incidents through our custom Web Dashboard.


---

##  Design Philosophy
* **Native-Only:** Zero third-party dependencies. We use `grep`, `awk`, `sed`, `/proc`, and standard Linux commands.
* **Standardized Logs:** All data is centralized in a structured JSON format to bridge the gap between Bash and Web technologies.
* **Anti-Alert Fatigue:** Smart filtering and severity levels to ensure the analyst only sees what matters.

---

##  How to use this Wiki
Use the **Sidebar** on the right to navigate through the technical specifications of each module, the research findings, and the deployment guides.