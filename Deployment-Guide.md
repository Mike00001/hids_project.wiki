# Deployment & Configuration Guide

To deploy the HIDS Agent and Web Dashboard uniformly on a Linux Server (e.g., Ubuntu/Debian), follow these robust steps.

## 1. Centralized Configuration
Before launching the service, configure your environment in the `Modules_JSON/config.env` file. This central location avoids having to edit multiple scripts.

```bash
# Example config.env
export TZ="Europe/Brussels"  # Ensures NDJSON logs hold correct local time
LOG_FILE="/opt/hids-project/hids_project/dashboard/test_logs/hids_system.log"
MEM_LIMIT=85
DISK_LIMIT=90
```

## 2. Agent Setup & Permissions
The Bash agents require administrative access to read files like `/etc/shadow` and `/var/log/auth.log`. Before automation, ensure all local scripts are executable:
```bash
sudo chmod +x Modules_JSON/*.sh 
# If running manually for a quick test:
sudo ./Modules_JSON/main_json.sh
```

## 3. Systemd Timer Automation (Run as a Daemon)
We avoid Cron in favor of `systemd` timers, which provide superior logging (`journalctl`), precise interval definitions, and better integrated management. To deploy the automatic background scanning agent:

1. Copy the systemd files from the repository to the system definitions:
```bash
sudo cp systemd/hids-agent.service /etc/systemd/system/
sudo cp systemd/hids-agent.timer /etc/systemd/system/
```
2. Reload the daemons and enable the timer:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hids-agent.timer
```
3. Check the status to ensure it's loaded to execute (e.g., every 5 seconds for a live demo deployment):
```bash
sudo systemctl status hids-agent.timer
```

## 4. Starting the Web Dashboard
The Web Dashboard serves the front-end UI and maintains the WebSocket tunnel. Ensure your Python virtual environment has FastAPI, Uvicorn, and `websockets` installed.
```bash
cd dashboard/
# Execute via the convenient wrapper script
./start_dashboard.sh 
# Or manually with uvicorn:
# uvicorn backend.main:app --host 0.0.0.0 --port 8000
```
Navigate to `http://<IP_address>:8000` via your web browser to view the active feeds.
