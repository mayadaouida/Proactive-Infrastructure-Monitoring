# Zabbix Implementation

## 1. Environment
- Zabbix Server: monitor01
- Server IP: 192.168.56.17
- Monitored Host: web01
- Host IP: 192.168.56.11
- OS: Ubuntu 22.04.5 LTS
- Zabbix Version: 7.0.32
- Agent: Zabbix Agent 2

## 2. Agent Configuration

The web01 agent was configured with:

- Server=192.168.56.17
- ServerActive=192.168.56.17
- Hostname=web01

Configuration example:
config/web01/zabbix_agent2.conf.example

## 3. Zabbix Frontend Configuration

1. Open the Zabbix frontend.
2. Navigate to Data collection > Hosts.
3. Add host web01.
4. Configure the Agent interface:
   - IP: 192.168.56.11
   - Port: 10050
5. Assign the Linux by Zabbix agent template.
6. Enable the host.
7. Verify that the ZBX availability indicator is green.

## 4. Monitoring Validation

The following metrics were verified under Monitoring > Latest data:

- CPU load
- Memory utilization
- Network interfaces and traffic
- Disk and filesystem metrics
- System information and uptime
- Agent availability

## 5. Alert Recovery Test

A temporary Zabbix Agent availability issue was detected on web01 and later shown as RESOLVED in Monitoring > Problems.

## 6. Access

Zabbix frontend:
http://192.168.56.17/zabbix
