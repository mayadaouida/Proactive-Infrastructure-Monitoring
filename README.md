# Proactive Infrastructure Monitoring with Zabbix

## Project Overview
This project demonstrates proactive infrastructure monitoring using **Zabbix 7.0.32** on Ubuntu Server 22.04.5 LTS.

The goal is to monitor Linux hosts, collect infrastructure metrics, check host availability, and detect and track system problems.

## Infrastructure

| Component | Details |
|---|---|
| Monitoring Server | monitor01 |
| Monitoring Server IP | 192.168.56.17 |
| Monitored Host | web01 |
| Monitored Host IP | 192.168.56.11 |
| Operating System | Ubuntu 22.04.5 LTS |
| Zabbix Version | 7.0.32 |
| Monitoring Agent | Zabbix Agent 2 |

## Implementation

- Installed and configured Zabbix Server.
- Configured the Zabbix frontend and database.
- Installed and configured Zabbix Agent 2 on `web01`.
- Added `web01` to Zabbix and linked the **Linux by Zabbix agent** template.
- Verified agent connectivity and host availability.

## Monitoring Coverage

The project collects and monitors:

- **CPU:** Load averages and CPU-related metrics.
- **Memory:** Total, available, free, and utilization.
- **Network:** Interface status, traffic, errors, and dropped packets.
- **Storage:** Disk activity and filesystem utilization.
- **System:** Hostname, uptime, processes, and operating system information.

## Alerting and Problem Detection

Zabbix triggers were used to detect infrastructure issues.

A temporary Zabbix Agent availability issue was detected on `web01` and subsequently recovered. The event appeared as **RESOLVED** in the Problems section.

## Results

- Successfully connected and monitored Linux hosts.
- Verified green Zabbix agent availability.
- Collected memory, network, storage, and system metrics.
- Verified trigger detection and recovery through the Problems interface.
- Accessed monitoring dashboards and Latest data.

## Access

Zabbix frontend:

`http://192.168.56.17/zabbix`

## Technologies Used

## Technologies Used

- Zabbix 7.0.32
- Ubuntu Server 22.04.5 LTS
- Zabbix Agent 2
- MariaDB
- Apache
- VMware / VirtualBox
- Linux

## Repository Structure

- `config/web01/zabbix_agent2.conf.example` - Zabbix Agent 2 configuration example.
- `docs/implementation.md` - Implementation and validation documentation.
- `Screenshots/` - Monitoring evidence screenshots.

config/
├── monitor01/
│   ├── zabbix_server.conf          # Actual sanitized Zabbix server configuration
│   └── zabbix_server.conf.example  # Configuration template
└── web01/
    └── zabbix_agent2.conf.example
