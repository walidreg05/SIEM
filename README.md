# SIEM — Personal Learning Notes

Personal notes and hands-on labs around SIEM concepts, tools, and detection engineering.

## Content

### What is SIEM?
An introduction to SIEM — what it solves, how logs flow into it, and how detection rules and alerting work. Covers host-centric vs network-centric log sources, Windows Event IDs, and log ingestion methods (agent, syslog, manual upload, port forwarding).

### Wazuh — SSH Brute-Force Detection Lab
A hands-on lab: deploy Wazuh from scratch on two VMs, connect a Kali Linux agent, run a real SSH brute-force attack with Hydra, and observe how Wazuh detects, logs, and maps the activity to MITRE ATT&CK techniques — no custom rules needed.

## Tools & Topics Covered
- Wazuh SIEM (manager + agent setup)
- Hydra (SSH brute-force simulation)
- MITRE ATT&CK framework (T1110 — Brute Force, T1021.004 — SSH)
- Windows & Linux log sources
- Splunk dashboard overview

---

**Author:** Walid Regragui  
**LinkedIn:** [linkedin.com/in/walid-regragui-351890378](https://www.linkedin.com/in/walid-regragui-351890378)
