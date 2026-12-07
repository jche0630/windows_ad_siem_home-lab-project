# Lab Architecture

## Overview

The home lab will simulate a small enterprise Windows network hosted on a MacBook using virtualisation software.

The environment will consist of a Windows Server acting as a Domain Controller, a Windows client workstation and a SIEM platform for security monitoring and log analysis.

## Host Machine

| Component | Description |
|---|---|
| Physical Device | MacBook |
| Operating System | macOS |
| Virtualisation | To be determined |
| Processor Architecture | To be confirmed |
| RAM | To be confirmed |

## Virtual Machines

### 1. Windows Server
**Role:** Domain Controller

Responsibilities:
- Host Active Directory Domain Services.
- Manage domain users and computers.
- Provide DNS services.
- Manage authentication and access control.

### 2. Windows Client
**Role:** Employee Workstation

Responsibilities:
- Join the Active Directory domain.
- Simulate an employee's computer.
- Generate Windows security events.
- Provide endpoint activity for monitoring.

### 3. SIEM Platform
**Role:** Security Monitoring

Responsibilities:
- Collect Windows security logs.
- Analyse endpoint activity.
- Identify suspicious events.
- Support security investigations and alerting.

## Network Architecture

The virtual machines will communicate through an isolated virtual network.

Proposed domain name:

corp.local

Proposed network range:

192.168.10.0/24

Final IP addresses and network configurations will be documented during implementation.

## Log Collection

Sysmon and Windows Event Logs will provide endpoint telemetry.

Splunk will collect and analyse the relevant security events.

## Security Considerations

- Keep the lab isolated from external networks where practical.
- Use dedicated lab accounts.
- Avoid using personal credentials.
- Do not expose vulnerable lab services to the public internet.
- Document configurations and security changes.

## Architecture Status

**Status:** Planned – Not yet implemented.