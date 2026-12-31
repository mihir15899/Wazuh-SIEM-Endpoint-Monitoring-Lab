**Enterprise SIEM & Endpoint Detection Lab (Wazuh 4.12 + Ubuntu Server + Windows 11)**


**Project Overview**

Designed, deployed, and configured an end-to-end Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) home lab using Wazuh 4.12, Ubuntu Server 24.04.5 LTS, and a Windows 11 Pro endpoint. The lab simulates a production SOC monitoring environment capable of ingesting Windows Security Event Logs, performing real-time File Integrity Monitoring (FIM), and mapping endpoint telemetry to detection rules.

**Lab Architecture**

![Lab Architecture](Lab-Architecture.svg)

**Core Components & Specifications**

• SIEM Server: Ubuntu Server 24.04.5 LTS (VirtualBox VM, 6 GB RAM, Bridged Adapter 192.168.1.105, OpenSSH enabled)
• SIEM Stack: Wazuh Manager v4.12.0, Wazuh Indexer, Filebeat, and Wazuh Dashboard
• Monitored Endpoint: Windows 11 Pro (WindowsHost, Agent ID 001, Wazuh Agent v4.12.0)

**Key Implementation Phases**


**1. Infrastructure Provisioning & Network Configuration**

![VM](vm.png)

• Deployed an Ubuntu Server 24.04.5 LTS virtual machine on Oracle VirtualBox with Bridged Networking to allow direct Layer-2 communication between the Windows host and the Linux SIEM server.
• Configured SSH key/password access over Windows Terminal for remote administration and log inspection.
• Synchronized system timezones (America/Toronto) across the Linux SIEM server and Windows endpoint to ensure accurate chronological log correlation.

![ssh](ssh-login-from-host.png)

**2. Wazuh SIEM Stack Deployment**

• Imported official Wazuh GPG signing keys and deployed the all-in-one Wazuh 4.12 stack (wazuh-indexer, wazuh-manager, filebeat, and wazuh-dashboard).
• Verified TLS certificate generation, indexer cluster initialization, and HTTPS dashboard access on port 443.

**3. Endpoint Agent Enrollment & Authentication**

![Manager](Wazuh-agent-manager.png)

• Provisioned and registered the Windows 11 endpoint (WindowsHost) on the Wazuh Manager via /var/ossec/bin/manage_agents.
• Extracted the unique AES authentication key and configured the Windows Wazuh Agent service to establish encrypted telemetry transport over TCP port 1514.

**4. Real-Time File Integrity Monitoring (FIM) & Alert Validation**

• Modified the Windows agent configuration (C:\Program Files (x86)\ossec-agent\ossec.conf) under the `<syscheck>` module to enable real-time monitoring (realtime="yes") on target directories (C:\Users\Admin\test).
• Simulated unauthorized file creation, modification, and deletion events to validate end-to-end alerting across Rule IDs 554 (File Added), 550 (Integrity Checksum Changed), and 553 (File Deleted).

![FIM Events](fim-events.png)

**Troubleshooting & Engineering Challenges Resolved**

Real-world deployment required diagnosing and resolving several infrastructure and service-level bottlenecks:
• Hypervisor Contention & Kernel Panics: Identified CPU soft-lockups and OpenSearch JNA bootstrap hangs caused by Windows Hyper-V hypervisor contention with VirtualBox; resolved by disabling hypervisorlaunchtype via bcdedit and tuning VM memory allocation to 6 GB.
• Storage & Swap Optimization: Diagnosed No space left on device (UnsatisfiedLinkError in JNA library extraction) on the 25 GB root volume; reclaimed 4+ GB by cleaning apt package caches, vacuuming systemd journals, and removing redundant swap images (/swap.img) after scaling physical VM RAM.
• Log Ingestion & Timezone Skew: Identified missing dashboard events caused by a UTC vs. EST (America/Toronto) clock offset between the Ubuntu VM and Windows host; standardized server timezones and restarted SIEM daemons to align event timestamps.

**Skills Demonstrated**

• SIEM & XDR Administration: Wazuh Manager, Indexer, Dashboard, Filebeat, Agent Enrollment
• Endpoint Telemetry & Detection: Windows Event Log Analysis, File Integrity Monitoring (syscheck), XML Rule Configuration (ossec.conf)
• Systems & Network Troubleshooting: Linux CLI (Ubuntu Server), systemd Service Management, Storage/Memory Optimization, VirtualBox Bridged Networking, SSH
