# Bash Scripting Suite for System Maintenance

The **Bash Scripting Maintenance Suite** is a complete automation toolkit designed to simplify Linux system care. It provides:

- **Automated Backups** with retention control  
- **System Update & Cleanup** operations for various Linux distros  
- **Log Monitoring** to detect errors proactively  
- **Interactive Menu Interface** that unifies all functions  
- **Systemd Timers** to schedule operations automatically  
- **Configurable Settings** through an environment file  
- **Consistent Logging & Error Handling** across scripts

This suite removes repetitive Linux administrative work and ensures system health remains stable without constant manual commands.

---


## 🎯 Key Objectives
| Objective | Description |
|---------|-------------|
| Automation | Reduce repetitive manual maintenance tasks |
| Reliability | Ensure consistent backups and log history |
| Portability | Works across multiple Linux distributions |
| Observability | Identify critical errors using log scanning |
| Simplicity | One menu to manage everything |

---


- `suite.sh` orchestrates all scripts  
- `common.sh` provides reusable functions for logging, environment, error handling  
- Systemd timers allow backup & log monitoring to run automatically

# Workflows

## Backup Workflow

1. `backup.sh` reads `BACKUP_SOURCES` from config  
2. Creates timestamped directory in `BACKUP_DEST`  
3. Uses `rsync --link-dest` for incremental backups  
4. Maintains `latest` symlink  
5. Deletes backups older than `BACKUP_RETENTION`


---

## Update & Cleanup Workflow

1. `update_clean.sh` detects package manager: `apt`, `dnf`, `pacman`, `zypper`  
2. Runs package update commands  
3. Removes unnecessary/unused packages  
4. Logs all actions to console and log file  


---

## Log Monitoring Workflow

1. `log_watch.sh` reads config: `LOG_FILE`, `ALERT_KEYWORDS`, `WINDOW`  
2. Uses `journalctl` to extract logs from last `WINDOW`  
3. Greps for alert keywords (`error`, `fail`, `critical`)  
4. Exits with error code if issues are found  


---

## Systemd Timer Workflow

- `maintenance-backup.timer` → triggers `backup.sh` automatically  
- `maintenance-logwatch.timer` → triggers `log_watch.sh` automatically  

# Installation Steps

1. **Clone Repository**
```bash
git clone https://github.com/Diksha566/system-maintenance-suite.git
cd maintenance-suite


---

# **Configuration.md**

```markdown
# Configuration

- **Environment File:** `/etc/maintenance-suite/env`  
- **Sample Config:** `.env.example`

```bash
BACKUP_SOURCES=("/etc" "/home")
BACKUP_DEST="/var/backups"
BACKUP_RETENTION=7
LOG_FILE="/var/log/syslog"
ALERT_KEYWORDS=("error" "fail" "critical")
WINDOW="1h"
PRIORITY="warning"



