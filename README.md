# Splunk SIEM Homelab

A personal cybersecurity home lab built to gain practical experience with **Security Information and Event Management (SIEM)**, centralized Windows log collection, endpoint forwarding, virtualization, Linux administration, and private network connectivity.

I built this environment using Splunk Enterprise on Ubuntu Server, a separate Windows 11 endpoint running Splunk Universal Forwarder, VMware Workstation, and Tailscale.

## Project Overview

The goal of this project was to understand how endpoint logs can be collected and forwarded to a centralized SIEM platform, and how multiple machines can communicate securely in a home lab environment.

### Objectives

- Set up Splunk Enterprise on an Ubuntu Server virtual machine.
- Install Splunk Universal Forwarder on a separate Windows 11 endpoint.
- Understand the endpoint-to-forwarder-to-SIEM architecture.
- Explore Windows event log collection and basic log review.
- Configure VMware Bridged and NAT network adapters.
- Use SSH, RDP, and Splunk Web for remote administration.
- Troubleshoot changing IP addresses using Tailscale private networking.

## Lab Architecture

The lab consists of two physical Windows 11 machines and one Ubuntu Server virtual machine.

| Component | Configuration |
|---|---|
| Main Host | Windows 11 |
| Virtualization | VMware Workstation |
| SIEM Server | Ubuntu Server 24.04.5 LTS |
| SIEM Platform | Splunk Enterprise 10.6.1.1 |
| Log Source | Separate Windows 11 endpoint |
| Log Forwarder | Splunk Universal Forwarder |
| Private Networking | Tailscale |
| VM Network Adapter 1 | Bridged |
| VM Network Adapter 2 | NAT |
| Remote Administration | SSH and RDP |

### Architecture Diagram

```mermaid
flowchart TB
    subgraph HOST["Physical Machine 1 - Windows 11 Host"]
        BROWSER["Web Browser - Splunk Web"]
        CMD["Windows CMD - SSH"]
        VM["VMware Workstation"]
        subgraph UBUNTU["Ubuntu Server VM"]
            SPLUNK["Splunk Enterprise 10.6.1.1"]
            TS1["Tailscale"]
            NET["Adapter 1: Bridged<br/>Adapter 2: NAT"]
        end
        TSH["Tailscale"]
        VM --> UBUNTU
        BROWSER --> SPLUNK
        CMD --> UBUNTU
    end

    subgraph ENDPOINT["Physical Machine 2 - Windows 11 Endpoint"]
        EVENTS["Windows Event Logs"]
        UF["Splunk Universal Forwarder"]
        RDP["Remote Access - RDP"]
        TSE["Tailscale"]
        EVENTS --> UF
    end

    UF -->|"Configured destination:<br/>Ubuntu VM Tailscale IP"| SPLUNK
    TSH <-->|"Private Tailnet"| TS1
    TS1 <-->|"Private Tailnet"| TSE
```

## Log Collection Workflow

The intended data flow is:

1. The separate Windows 11 endpoint generates operating-system and application events.
2. Splunk Universal Forwarder collects the configured Windows event channels.
3. The forwarder is configured to send data to the Ubuntu Server VM's Tailscale IP.
4. Splunk Enterprise on Ubuntu is intended to receive and index the forwarded events.
5. I use Splunk Web from the main Windows 11 host to search and review available events.

**Configuration status:** The forwarder's destination has been confirmed as the Ubuntu VM's Tailscale IP. The receiving port, selected index, exact event channels, and successful event indexing still require verification.

## Key Implementation Details

### 1. Splunk Enterprise on Ubuntu Server

- Installed Splunk Enterprise inside an Ubuntu Server virtual machine.
- Accessed Splunk Web through a browser on the Windows 11 host.
- Used SSH from Windows CMD to access the Ubuntu Server command line.

### 2. Splunk Universal Forwarder on Windows

- Installed Universal Forwarder on a separate Windows 11 machine.
- Prepared the endpoint for Windows event collection and forwarding.
- Configured the forwarding destination to use the Ubuntu VM's Tailscale IP.

### 3. VMware Networking

Configured two virtual network adapters for the Ubuntu Server VM:

- Adapter 1: Bridged
- Adapter 2: NAT

### 4. Tailscale Connectivity

One of the challenges in this project was using a mobile hotspot whose assigned IP address could change after reconnection or restart.

To address this, I installed Tailscale on all three systems:

- Physical Windows 11 host
- Ubuntu Server virtual machine
- Separate Windows 11 endpoint

This provided private tailnet addressing between the systems. The Universal Forwarder uses the Ubuntu VM's Tailscale IP as its configured destination.

Tailscale provides stable private addressing within the tailnet; it does not make the mobile hotspot's public IP static.

## Basic SPL Search Examples

The following are reusable examples for basic event review. Replace the placeholders with the actual index and endpoint name from the live environment.

### Review Endpoint Events

```spl
index=<your_index> host="<endpoint_name>"
| sort - _time
| table _time host source sourcetype _raw
```

### Count Events by Source and Sourcetype

```spl
index=<your_index> host="<endpoint_name>"
| stats count by source sourcetype
| sort - count
```

### View Event Volume Over Time

```spl
index=<your_index> host="<endpoint_name>"
| timechart span=1h count
```

### Inspect Available Fields

```spl
index=<your_index> host="<endpoint_name>"
| fieldsummary
```

These are example search patterns, not evidence of a specific detection or completed incident investigation.

## Skills Practised

- Splunk Enterprise fundamentals
- SIEM architecture and log collection concepts
- Splunk Universal Forwarder setup
- Windows 11 administration
- Ubuntu Server and Linux command-line access
- VMware virtualization
- Bridged and NAT networking
- Tailscale private networking
- SSH and RDP remote administration
- Basic SPL search and event review
- Network connectivity troubleshooting

## Current Limitations and Future Improvements

This is a personal educational home lab, not an enterprise SOC deployment.

Planned improvements:

- Verify Splunk receiving configuration and port.
- Confirm the selected index and successful event ingestion.
- Document the exact Windows event channels being collected.
- Capture sanitized forwarding configuration and search-result screenshots.
- Perform a controlled Windows authentication-event investigation.
- Practise reviewing Event ID 4624 and 4625.
- Build and validate a basic detection alert.
- Create a dashboard using verified event data.

These are future improvements and are not represented as completed features.

## Security and Privacy

Before publishing configuration files, logs, or screenshots:

- Remove passwords, tokens, API keys, and authentication secrets.
- Do not publish Tailscale authentication keys.
- Sanitize IP addresses, usernames, hostnames, and personal information where appropriate.
- Avoid uploading complete configuration directories or sensitive event records.

## Project Information

| Field | Details |
|---|---|
| Project | Splunk SIEM Homelab |
| Category | Cybersecurity / SIEM |
| Project Type | Personal Educational Home Lab |
| Prepared By | Md Irshad |
| Qualification | Bachelor of Computer Applications (BCA) |
| Ubuntu Version | 24.04.5 LTS |
| Splunk Version | 10.6.1.1 |
| Project Period | October 2026 – November 2026 |

## Author

**Md Irshad**  
BCA Graduate | Aspiring SOC Analyst L1

---

*This project is part of my cybersecurity learning journey and practical preparation for entry-level SOC and SIEM roles.*
