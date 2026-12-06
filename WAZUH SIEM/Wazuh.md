# SSH Brute-Force Detection with Wazuh SIEM

## Overview

This report documents a hands-on lab where I set up Wazuh from scratch, deployed an agent on a Kali Linux machine, and simulated a real SSH brute-force attack to see how the SIEM responds. The goal was straightforward: generate a noisy, realistic attack and verify that Wazuh catches it, logs it, and maps it to the right MITRE ATT&CK techniques — without writing a single custom rule.

---

## Lab Environment

Two virtual machines connected on a host-only network (`192.168.56.0/24`):

| Machine | IP | Role |
|---|---|---|
| Ubuntu | 192.168.56.1 | Wazuh manager + dashboard |
| Kali Linux | 192.168.56.10 | Monitored endpoint (Wazuh agent) |

The Kali machine runs under the hostname `scorpx`, which you'll see throughout the logs and dashboard.

---

## Part 1 — Installing Wazuh on the Ubuntu Server

### 1.1 — Verifying the Network

Before starting the installation, I confirmed the Ubuntu machine's network interface was up and had the right IP:

```bash
ip addr show eth1
```

The output showed `eth1` with IP `192.168.56.10` on the `192.168.56.0/24` subnet — exactly what we need for the agent to reach the manager.

![Pasted image 20261206003700.png](Photo_folder/Pasted%20image%2020261206003700.png)

### 1.2 — Adding the Wazuh Repository Key

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --dearmor -o /usr/share/keyrings/wazuh-archive-keyring.gpg
```

This downloads and stores the GPG key used to verify Wazuh packages. It's a standard step before adding any third-party APT repository — without it, the package manager won't trust the source.

### 1.3 — Running the Installation Script

```bash
curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

The `-a` flag installs everything — the Wazuh manager, indexer, and dashboard — in one shot. The `-i` flag runs in interactive mode. The script handles all the configuration automatically, including generating a random admin password.

Once it finished, the terminal printed the access credentials:

```
06/12/2026 00:04:42 INFO: Wazuh dashboard web application initialized.
06/12/2026 00:04:42 INFO: --- Summary ---
06/12/2026 00:04:42 INFO: You can access the web interface https://<wazuh-dashboard-ip>:443
    User: admin
    Password: <password>
06/12/2026 00:04:42 INFO: Installation finished.
```


### 1.4 — Accessing the Dashboard

Opening `https://192.168.56.1` in a browser brings up the Wazuh login page. The certificate is self-signed so the browser shows "Not secure" — that's expected in a local lab.

![Pasted image 20261206010732.png](Photo_folder/Pasted%20image%2020261206010732.png)

After logging in, the overview page confirms the installation is working. At this stage no agents are connected yet, but the dashboard is already showing some baseline alerts from the manager itself (31 medium severity, 18 low severity in the last 24 hours).

![Pasted image 20261206011153.png](Photo_folder/Pasted%20image%2020261206011153.png)

---

## Part 2 — Installing the Wazuh Agent on Kali Linux

### 2.1 — Downloading the Agent Package

The agent version must match the manager version exactly. I used version `4.12.0`:

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.12.0-1_amd64.deb
```

> **Note:** Always match the agent and manager versions. A mismatch will cause the agent to fail connecting.

### 2.2 — Installing with the Manager IP

```bash
sudo WAZUH_MANAGER="192.168.56.1" apt-get install wazuh-agent
```

Passing the manager's IP as an environment variable during installation tells the agent where to connect. No manual config file editing needed.

![Pasted image 20261206012303.png](Photo_folder/Pasted%20image%2020261206012303.png)

### 2.3 — Starting the Agent Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Enabling the service ensures it comes back up after a reboot. After starting it, a quick status check confirms everything is running:

```
wazuh-agent.service - Wazuh agent
   Active: active (running) since Sun 2026-12-06 01:25:30 +01; 13s ago
```

The service spun up all its sub-processes — `wazuh-execd`, `wazuh-agentd`, `wazuh-syscheckd`, `wazuh-logcollector`, and `wazuh-modulesd` — which handle execution, communication, file integrity monitoring, log collection, and additional modules respectively.

![Pasted image 20261206012649.png](Photo_folder/Pasted%20image%2020261206012649.png)

### 2.4 — Agent Appears in the Dashboard

Back on the Wazuh dashboard, the Agents Summary now shows 1 active agent, 0 disconnected. The Endpoints page lists it clearly:

| ID | Name | IP | OS | Version | Status |
|---|---|---|---|---|---|
| 001 | scorpx | 192.168.56.10 | Kali GNU/Linux 2026.2 | v4.12.0 | active |

![Pasted image 20261206014620.png](Photo_folder/Pasted%20image%2020261206014620.png)

![Pasted image 20261206014650.png](Photo_folder/Pasted%20image%2020261206014650.png)

The agent is live and reporting. We're ready to run the attack.

---

## Part 3 — Simulating the SSH Brute-Force Attack

### 3.1 — Launching Hydra

From the Ubuntu machine, I ran Hydra against the Kali SSH service using the `rockyou.txt` wordlist:

```bash
hydra -l scorpx -P /home/regragui-walid/Desktop/tools/rockyou.txt -t 1 -vV ssh://192.168.56.10
```

- `-l scorpx` — target username
- `-P rockyou.txt` — password wordlist (12,670 entries loaded)
- `-t 1` — single thread, one attempt at a time
- `-vV` — verbose output, shows every attempt

Hydra first confirmed that password authentication is enabled on the target SSH service, then started working through the list:

```
[ATTEMPT] target 192.168.56.10 - login "scorpx" - pass "" - 1 of 12670
[ATTEMPT] target 192.168.56.10 - login "scorpx" - pass "123456" - 2 of 12670
[ATTEMPT] target 192.168.56.10 - login "scorpx" - pass "12345" - 3 of 12670
[ATTEMPT] target 192.168.56.10 - login "scorpx" - pass "123456789" - 4 of 12670
```

![Pasted image 20261206021109.png](Photo_folder/Pasted%20image%2020261206021109.png)

Each failed attempt generates a `sshd: authentication failed` entry in the system logs on the Kali machine — and the Wazuh agent ships those logs to the manager in real time.

---

## Part 4 — Detection in Wazuh

### 4.1 — Filtering for Authentication Failures

In the Wazuh dashboard, I filtered events by `rule.description: sshd: authentication failed.` to isolate the attack traffic.

![Pasted image 20261206021928.png](Photo_folder/Pasted%20image%2020261206021928.png)

The log entries came in fast. Each one carried the full context:

- `predecoder.hostname: scorpx` — the machine being attacked
- `agent.ip: 192.168.56.10` — agent IP
- `data.srcip: 192.168.56.1` — the attacker's IP (our Ubuntu machine)
- `data.dstuser: scorpx` — the targeted user
- `rule.level: 5` — alert severity level

![Pasted image 20261206022003.png](Photo_folder/Pasted%20image%2020261206022003.png)

Over 269 failed authentication attempts were logged, all within a short window — a clear indicator of automated brute-forcing.

### 4.2 — MITRE ATT&CK Mapping

This is where Wazuh goes beyond just logging. Switching to the MITRE ATT&CK view for the `scorpx` agent, the dashboard automatically classified the activity:

**Top techniques detected:**
- Password Guessing
- SSH
- Brute Force
- Valid Accounts
- Sudo and Sudo Caching

**Top tactics (by volume):**

| Tactic | Description |
|---|---|
| **Credential Access** | Attempting to obtain credentials — dominant tactic, by far the highest count |
| **Lateral Movement** | SSH used as a channel to move across systems |
| Defense Evasion | Minor activity (baseline noise) |
| Privilege Escalation | Minor activity (baseline noise) |
| Initial Access | Minor activity |
| Persistence | Minor activity |

![Pasted image 20261206022411.png](Photo_folder/Pasted%20image%2020261206022411.png)

![Pasted image 20261206022251.png](Photo_folder/Pasted%20image%2020261206022251.png)

The "MITRE attacks by tactic" bar chart makes the spike unmistakable: Credential Access and Lateral Movement tower over everything else, with counts in the hundreds. The brute-force attempt stands out visually from all other background activity.

---

## What This Lab Demonstrates

A few things stood out during this exercise:

**Wazuh's default ruleset is enough.** No custom rules were needed. The moment the agent was connected and Hydra started, Wazuh picked it up, classified it, and mapped it to MITRE — out of the box.

**The source IP is always visible.** Every alert shows `data.srcip: 192.168.56.1`, which means in a real incident you have the attacker's origin logged from the first attempt. Combined with timestamps, you can reconstruct the exact timeline.

**MITRE mapping adds real context.** Knowing that 269 failed SSH logins map to T1110 (Brute Force) under Credential Access is more actionable than a raw log count. It tells you what the attacker is *trying to do*, not just that something failed.

**Brute-force attacks are loud.** A single-threaded Hydra run with `-t 1` still generated hundreds of alerts in minutes. Any real SIEM would catch this. Attackers who don't rate-limit their tools are almost always visible.

---

## References

- [Wazuh Installation Guide](https://documentation.wazuh.com/current/installation-guide/)
- [Wazuh Agent on Linux](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html)
- [MITRE ATT&CK T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/)
- [MITRE ATT&CK T1021.004 — Remote Services: SSH](https://attack.mitre.org/techniques/T1021/004/)
