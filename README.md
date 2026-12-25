# Universal Service Manager

![Services tab: a card per service with CPU and memory curves, type, PID, port, restarts and controls, grouped by area (lab copy, invented data)](assets/universal-service-manager-services.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs around the clock on several of my own Linux machines, the largest with about 100 services.

Universal Service Manager is a web dashboard and command-line tool that starts, stops, watches and restarts every program running on a Linux machine: Python, Node.js and shell scripts, systemd services and Docker containers. All of them are described in one `services.yaml` file. A crashed service is started again within 5 seconds. One page with 13 tabs covers logs, resources, processes, containers, boot entries, the firewall and SSH file transfer. It was built because no existing tool covered all of these in one place. And I needed something what will make my work more effective and not losing time clicking here and there and lost myself when doing various important stuff. 

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python standard-library HTTP server (threaded), one background worker thread, psutil |
| Live updates | Server-Sent Events: service status every second, host stats every 2 seconds |
| Dashboard | One HTML page with plain JavaScript and CSS, dark and light theme |
| Configuration | YAML (`services.yaml`), checked before it is loaded or saved |
| Integrations | systemd (system and user units), Docker and Docker Compose, UFW, SSH |
| Login | Password hashed with scrypt, session cookie (HttpOnly, SameSite=Strict) for 7 days, 5 attempts per 60 seconds |

## Services

Each service is a card with its state, uptime, type, PID, port, CPU and memory with a one-minute sparkline, and the restart count split into automatic and manual restarts. Stop, Kill, Restart and Logs are on the card. Cards are grouped (for example infra, data-feeds, seo), can be filtered and dragged into a saved order, and their width is set with a slider from 280 to 700 px. The status refresh is set to 0.5, 1, 2, 5 or 10 seconds.

The Overview tab shows the same services as one sortable table, below tiles for running, stopped and crashed services, host load, memory and disk, and the latest events.

![Overview tab: status tiles, groups, top memory, load per core and recent events above the table of all services (lab copy, invented data)](assets/universal-service-manager-overview.png)

A service can be a Python, Node.js or shell script, a native executable, a systemd service, or a Docker container attached with `docker start -a`. Every entry can set:

- `auto_restart` (default on), `restart_delay` (5 s) and `max_restarts` (10)
- `depends_on`: other services to wait for before starting
- `env_file` and `env`
- `ready_log` for containers: a start counts only when that line appears in the container log

A service stopped by hand is marked as stopped on purpose and is not restarted. Start or Restart clears the mark, and so does a reboot of the machine.

## Resources

![Resources tab: total CPU and 32 cores, memory, disk, network and the services ranked by CPU (lab copy, invented data)](assets/universal-service-manager-resources.png)

The Resources tab shows total CPU and a bar for each core, plus memory and swap, disk usage with read and write speed, and network speed and totals with the number of open connections and listening ports. A table ranks the managed services by CPU and memory. This tab has its own refresh rate: 1, 2, 5 or 10 seconds, or off.

Maintenance jobs defined in `services.yaml` (apt clean, docker prune, cache and swap cleanup, SSD trim, network restart) run from buttons at the top of the tab.

## Processes and logs

![Processes tab: every process with PID, user, memory, CPU, threads and command, managed ones marked (lab copy, invented data)](assets/universal-service-manager-processes.png)

The Processes tab lists every process on the machine with PID, user, nice value, memory, CPU, state, threads and command line. It can be sorted, filtered and shown as a tree. Managed services are marked, and **+ Monitor** adds any other process to `services.yaml`.

![Logs tab: live log of one service with level filter, search, pause, copy and download (lab copy, invented data)](assets/universal-service-manager-logs.png)

The Logs tab follows the output of one service as it is written. It filters by level (errors, warnings, info), searches, pauses and resumes, and copies or downloads the log. Start, Stop and Restart stay in the same toolbar.

## Docker and Compose

![Docker tab: 29 of 34 containers running, with image, status, CPU, memory, ports and controls (lab copy, invented data)](assets/universal-service-manager-docker.png)

The Docker tab lists every container with its state, image, CPU, memory, ports and size, and starts, stops or restarts it. It shows the last 200 log lines of a container and runs commands inside it. Separate panels cover images (pull, remove), networks, volumes and pruning. Compose projects are found on the disk and can be started, stopped and inspected as a whole.

![Compose panel: ten Compose projects with the state of their services and Up, Down, Restart and Logs buttons (lab copy, invented data)](assets/universal-service-manager-compose.png)

## Systemd and boot

![Systemd tab: units with active state, autostart switch, description and controls, one failed unit (lab copy, invented data)](assets/universal-service-manager-systemd.png)

The Systemd tab lists system and user units with their state. Each unit can be started, stopped, restarted and switched on or off at boot, and its journal can be read. **+ Monitor** adds a unit to the managed services.

![Startup tab: units enabled at boot, marked crucial, optional or managed (lab copy, invented data)](assets/universal-service-manager-startup.png)

The Startup tab puts together everything that runs when the machine boots: enabled systemd services, managed services, cron `@reboot` lines, timers and `rc.local`. Units the machine needs to boot are marked crucial, and a filter shows only those or only the managed ones.

## Firewall and connections

![Firewall tab: UFW rules with port, action, source and comment, and the form for a new rule (lab copy, invented data)](assets/universal-service-manager-firewall.png)

The Firewall tab shows the UFW status and rules. It adds, deletes and moves rules, sets the default policies and reads the firewall log. A switch blurs ports and IP addresses when the screen is shared.

![Connections tab: SSH hosts with response time, keys, scripts, interfaces and known hosts (lab copy, invented data)](assets/universal-service-manager-connections.png)

The Connections tab lists SSH destinations and tests whether each one answers. A two-pane file browser shows a local and a remote folder side by side and copies files in both directions, with upload, download, new folder, delete and transfer progress. It can also install an SSH key on a remote machine.

![File transfer: local folder on the left, folder of the backup server on the right (lab copy, invented data)](assets/universal-service-manager-transfer.png)

## Config, events and settings

![Config tab: services.yaml in the browser editor with Validate and Save buttons (lab copy, invented data)](assets/universal-service-manager-config.png)

The Config tab edits `services.yaml` in the browser. The file is checked before saving: unknown keys, missing fields and wrong types are reported and the file is not written. A form adds a new service without editing YAML. The file is also reloaded automatically when it changes on disk.

![Debug tab: service health, active alerts, restart leaders and the event log (lab copy, invented data)](assets/universal-service-manager-debug.png)

The Debug tab counts running and stopped services and restarts. It lists active alerts (frequent restarts, unexpected stops, high memory) and the services with the most restarts. Its event log keeps the last 10,000 actions, each with time, service, result, duration and the output of failed commands.

![Settings tab: appearance, card view, log and resource options (lab copy, invented data)](assets/universal-service-manager-settings.png)

Settings are saved in the browser: theme, four UI styles, default tab, density, card width and content, sparklines, grouping, alert thresholds, notifications and confirmations. They can be exported and imported.

## Command line

The same `services.yaml` is used by `usm.py`, so the dashboard and the terminal see the same services:

```
usm.py start|stop|restart <service|all>
usm.py status | list | monitor
usm.py logs <service> -f
usm.py edit | reload
usm.py dashboard [port]
usm.py password
```

---

Private code: [universal-service-manager](https://github.com/logicencoder/universal-service-manager)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
