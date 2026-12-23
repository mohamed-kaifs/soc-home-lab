# SOC Home Lab — Simulating a Cyberattack

A hands-on Security Operations Center (SOC) home lab built to simulate a cyberattack in an isolated environment and practice detecting it with Sysmon and Splunk.

> **Safety note:** This project is for defensive learning only. All activity was performed inside an isolated lab network with virtual machines I own and control. No real systems, users, or networks were targeted.

## Overview

This lab recreates a common attack scenario — phishing-style delivery leading to remote access on a Windows endpoint — and focuses on the defender's view: what telemetry is generated, how it appears in Splunk, and how an analyst can detect and investigate it.

## Lab Architecture

| Component | Role |
| --- | --- |
| Oracle VirtualBox | Hypervisor hosting the lab virtual machines |
| Windows 10 VM | Target endpoint |
| Kali Linux VM | Attacker machine |
| Internal network | VirtualBox internal network isolating the VMs from the host and the internet |
| Sysmon | Endpoint telemetry on the Windows 10 target (process creation, network connections, and more) |
| Splunk | Log collection, search, and detection / investigation |

The Windows 10 target and Kali attacker communicate only over the VirtualBox internal network, keeping the simulation contained.

## Monitoring Setup

- **Sysmon** installed on the Windows 10 target to record detailed endpoint activity, including process creation and network connection events.
- **Splunk** used to ingest and search the Sysmon logs, so events captured in Splunk can be reviewed and correlated during the investigation.

## Attack Simulation

In the isolated lab, I simulated:

1. **Phishing-style delivery** — a simulated malicious payload delivered to the Windows 10 target in the style of a phishing attack.
2. **Execution on the target** — the payload running on the Windows endpoint.
3. **Remote access** — a remote-access connection established between the Windows 10 target and the Kali attacker machine over the internal network.

## Detection in Splunk

Using the Sysmon telemetry forwarded to Splunk, I investigated the simulation by looking for:

- **Process events** — suspicious process creation on the Windows 10 target around the time of execution, including parent/child process relationships and command lines.
- **Network connection events** — outbound connections from the target to the Kali machine on the internal network, indicating remote-access / command-and-control style traffic.
- **Correlation** — linking the delivery, execution, and connection events together into a single timeline of the simulated attack.

Example search themes (adapt field names to your Sysmon/Splunk configuration):

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
```

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
```

- `EventCode=1` — Sysmon process creation events
- `EventCode=3` — Sysmon network connection events

## MITRE ATT&CK Mapping

| Simulated activity | MITRE ATT&CK technique |
| --- | --- |
| Phishing-style delivery | [T1566 — Phishing](https://attack.mitre.org/techniques/T1566/) |
| User execution of the delivered payload | [T1204 — User Execution](https://attack.mitre.org/techniques/T1204/) |
| Command execution on the target | [T1059 — Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) |
| Remote-access / C2-style connection to the attacker machine | [T1071 — Application Layer Protocol](https://attack.mitre.org/techniques/T1071/) |

## Skills Practiced

- Building an isolated virtual lab with VirtualBox internal networking
- Endpoint telemetry collection with Sysmon
- Log ingestion, searching, and investigation in Splunk
- Detecting suspicious process and network connection activity
- Mapping observed behavior to the MITRE ATT&CK framework
- SOC analyst investigation workflow

## Screenshots

![Splunk 3723 events](screenshots/01-splunk-3723-events.png)<br>*Splunk — 3,723 events*<br><br>![Kali Meterpreter session](screenshots/02-kali-meterpreter-session.png)<br>*Kali — Meterpreter session*<br><br>![Splunk inputs Sysmon](screenshots/03-splunk-inputs-sysmon.png)<br>*Splunk inputs — Sysmon*<br><br>![Payload hosting](screenshots/04-payload-hosting.png)<br>*Payload hosting*<br><br>![Splunk endpoint index](screenshots/05-splunk-endpoint-index.png)<br>*Splunk — endpoint index*

## Author

**Mohamed Kaif**

- GitHub: [@mohamed-kaifs](https://github.com/mohamed-kaifs)
- LinkedIn: [mohamed-kaifs](https://www.linkedin.com/in/mohamed-kaifs/)
