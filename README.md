# Universal Service Manager

![Services tab: a card per service with CPU and memory curves, type, PID, port, restarts and controls, grouped by area (lab copy, invented data)](assets/universal-service-manager-services.png)

I built this so I can work efficiently, with everything in one place. Running a growing set of applications meant a terminal for each of them, separate tools for logs, Docker and systemd, and an SSH session for every small change. I looked for something similar and found nothing that fitted my requirements, so I built my own. I needed something what will make my work more effective and not losing time clicking here and there and lost myself when doing various important stuff.

So now there is one page in the browser, and on it is every program that runs on the machine: Python, Node.js and shell scripts, systemd services and Docker containers. I can see what runs and what does not, start it, stop it, read its log and look at what it costs the computer. When something crashes, it is started again within 5 seconds, without me. All the services are written down in one file, `services.yaml`, and the same things work from the command line too.

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs around the clock on several of my own Linux machines, the largest with about 100 services.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python, psutil |
| Live updates | Server-Sent Events |
| Dashboard | HTML, CSS, JavaScript |
| Configuration | YAML |
| Integrations | systemd, Docker, Docker Compose, UFW, SSH |

## Services

This is the control point for most of what I run. Every service has its own card, and one look tells me whether it runs, for how long, how much processor and memory it takes and how that changed in the last minute, which port it uses and how many times it was restarted, by hand or by itself. Stop, Kill, Restart and Logs are right on the card, so there is nothing to look for.

The cards can be put into groups, filtered, dragged into any order and made wider or narrower. When there are too many of them, the Overview tab shows the same services as a table, and above it how many are running, stopped or crashed, how busy the machine is and what happened last.

![Overview tab: status tiles, groups, top memory, load per core and recent events above the table of all services (lab copy, invented data)](assets/universal-service-manager-overview.png)

A service can be a script, a program, a systemd service or a Docker container. For each one you can say how it should behave:

- `auto_restart` (on by default), `restart_delay` (5 seconds) and `max_restarts` (10): whether, how soon and how many times it comes back after a crash
- `depends_on`: what has to run before it starts
- `env_file` and `env`: its environment settings
- `ready_log` for containers: the line in the log that means it has really started

When you stop a service yourself, the manager understands that you meant it and does not bring it back behind your back. It starts again when you press Start or Restart, or when the machine reboots.

## Resources

![Resources tab: total CPU and 32 cores, memory, disk, network and the services ranked by CPU (lab copy, invented data)](assets/universal-service-manager-resources.png)

When something is slow, the first question is whether it is one application or the whole machine. The Resources tab shows the processor as a whole and core by core, memory and swap, how full the disks are and how fast they read and write, the network, and the number of open connections and ports. Under that the services are ranked by processor and memory, so the one that eats the most is at the top.

The usual cleaning jobs have buttons here too: apt clean, docker prune, clearing the cache and swap, SSD trim or a network restart. You write them once into `services.yaml` and do not have to remember the commands any more.

## Processes and logs

![Processes tab: every process with PID, user, memory, CPU, threads and command, managed ones marked (lab copy, invented data)](assets/universal-service-manager-processes.png)

The Processes tab shows everything that runs on the machine, not only the services from the list: the owner, memory, processor, threads and the full command. It can be sorted, searched or shown as a tree, and the processes that are already managed are marked. Sometimes you find a program there that you started by hand a month ago and forgot about. Press **+ Monitor** and it is added to `services.yaml` and looked after like the others.

![Logs tab: live log of one service with level filter, search, pause, copy and download (lab copy, invented data)](assets/universal-service-manager-logs.png)

The Logs tab shows what a service is writing right now. You can keep only errors or warnings, search, pause it when it runs too fast to read, and copy or download it. Start, Stop and Restart are in the same bar, so after a fix you restart the service and watch it come up without going anywhere else.

## Docker and Compose

![Docker tab: 29 of 34 containers running, with image, status, CPU, memory, ports and controls (lab copy, invented data)](assets/universal-service-manager-docker.png)

All containers are in one list with their state, image, processor, memory, ports and size, and each can be started, stopped or restarted. You can read the last 200 lines of its log or run a command inside it. Images, networks and volumes have their own panels, and there is a cleanup for what is no longer used, which is handy when the disk is filling up.

![Compose panel: ten Compose projects with the state of their services and Up, Down, Restart and Logs buttons (lab copy, invented data)](assets/universal-service-manager-compose.png)

Compose projects are found on the disk automatically. You can start, stop and check a whole project at once instead of going container by container.

## Systemd and boot

![Systemd tab: units with active state, autostart switch, description and controls, one failed unit (lab copy, invented data)](assets/universal-service-manager-systemd.png)

The services of the system and of the user are here together. You can start, stop and restart them, decide whether they start with the machine, and read their journal. With **+ Monitor** you add one of them to the managed services.

![Startup tab: units enabled at boot, marked crucial, optional or managed (lab copy, invented data)](assets/universal-service-manager-startup.png)

What starts when the computer boots is usually spread over several places, and it is easy to lose track of it. The Startup tab puts it together: systemd services, managed services, cron `@reboot` lines, timers and `rc.local`. What the machine cannot do without is marked crucial, so you know what to leave alone.

## Firewall and connections

![Firewall tab: UFW rules with port, action, source and comment, and the form for a new rule (lab copy, invented data)](assets/universal-service-manager-firewall.png)

The Firewall tab works with UFW. You see the rules, add, delete or move them, set what happens by default and read the log, without typing the commands. If you are sharing your screen with somebody, one switch blurs the ports and IP addresses.

![Connections tab: SSH hosts with response time, keys, scripts, interfaces and known hosts (lab copy, invented data)](assets/universal-service-manager-connections.png)

When you look after more than one machine, the others are within reach too. The Connections tab keeps the computers you reach over SSH, checks whether they answer and can put your SSH key on a new one. For moving files there are two folders side by side, yours on the left and the remote one on the right, with upload, download, new folder, delete and a progress bar.

![File transfer: local folder on the left, folder of the backup server on the right (lab copy, invented data)](assets/universal-service-manager-transfer.png)

## Config, events and settings

![Config tab: services.yaml in the browser editor with Validate and Save buttons (lab copy, invented data)](assets/universal-service-manager-config.png)

`services.yaml` can be edited right in the browser. It is checked before it is saved: when a key is mistyped, something is missing or a value is wrong, you are told and nothing is saved, so a typo cannot break what is running. If you do not want to touch the file at all, there is a form for adding a service. Changes made to the file somewhere else are picked up automatically.

![Debug tab: service health, active alerts, restart leaders and the event log (lab copy, invented data)](assets/universal-service-manager-debug.png)

When a service keeps misbehaving, the Debug tab helps to find out why. It shows which services restart the most and warns about frequent restarts, unexpected stops and high memory. It keeps the last 10,000 events, each with the time, the result, how long it took and what a failed command said.

![Settings tab: appearance, card view, log and resource options (lab copy, invented data)](assets/universal-service-manager-settings.png)

The settings are about how you like to work: a dark or light theme, four styles, how dense the page is, what the cards show, how often they refresh, which tab opens first, when to warn you and what to ask about before doing it. They are kept in the browser and can be carried to another one.

## Command line

Sometimes a terminal is quicker, or it is the only thing you have. The commands work with the same `services.yaml`, so the page and the terminal always see the same services:

```
usm.py start|stop|restart <service|all>
usm.py status | list | monitor
usm.py logs <service> -f
usm.py edit | reload
usm.py dashboard [port]
```

---

Private code: [universal-service-manager](https://github.com/logicencoder/universal-service-manager)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
