SOC Lab Environment Setup

Overview
This section documents the setup of the SOC lab environment used for this project. The environment simulates a real-world Security Operations Center using a SIEM platform and endpoint devices.

---

Infrastructure

1. Wazuh Manager (Ubuntu Server VM)
- Installed on Ubuntu Linux virtual machine
- Hosts Wazuh Manager, Indexer, and Dashboard
- Provides SIEM functionality for log collection and analysis

2. Windows 10 Endpoint VM
- Configured as the monitored endpoint
- Wazuh Agent installed for log forwarding
- Microsoft Defender Antivirus enabled for malware detection testing

---

Network Configuration
- Both VMs are connected on the same virtual network
- Ensures communication between endpoint and SIEM server
- Allows log forwarding from Windows to Wazuh Manager

---

Wazuh Agent Deployment
- Wazuh Agent installed on Windows endpoint
- Agent registered with Wazuh Manager
- Service confirmed running (WazuhSvc)
- Logs successfully forwarded to SIEM

---

Verification Steps
- Confirmed Windows event logs are ingested into Wazuh
- Verified Defender Operational logs are visible in SIEM
- Confirmed Event ID 4625 logs are being collected

---

Outcome
A fully functional SOC lab environment was successfully deployed, enabling endpoint monitoring, security event collection, and SIEM-based analysis.