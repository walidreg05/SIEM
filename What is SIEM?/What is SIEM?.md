
SIEM : Security  information and event management 

As a Detection engineer , or a security engineer or threat detector engineer , whatever you want to call it , SIEM will help you to collect, analyze, and monitor security data in one central place. in real time , 
![Pasted image 20261126233355.png](Photo/Pasted%20image%2020261126233355.png)


These devices continuously generate logs , we can call them **log sources**  , the logs generated ere extremely helpful to identify and analyse malicious activities , or general troubleshooting ,

## 1) Host-Centric Log Sources

These log sources capture events that occurred within or related to the host. Devices that generate host-centric logs include Windows, Linux, servers, etc. Some examples of host-centric logs are:

- A user accessing a file
- A user attempting to authenticate.
- A process execution activity
- A process adding/editing/deleting a registry key or value.
- PowerShell execution

## 2) Network-Centric Log Sources

Network-related logs are generated when the hosts communicate with each other or access the internet to visit a website. Devices that generate network-centric logs are firewalls, IDS/IPS, routers, etc. Some examples of network-centric logs are:

- SSH connection
- A file being accessed via FTP
- Web traffic
- A user accessing the company's resources through VPN.
- Network file sharing Activity


# Probleme !!


>**Numerous Log Sources**
>**No Centralization**
>**Limited Context**
>**Limited Analysis**
>**Format Issues**

# Why SIEM ? 

![siem_pipeline_creative_design.svg](Photo/siem_pipeline_creative_design.svg)

The SIEM solves the issues discussed in the previous task , furthermore , it provides more capabilitties to enhance security operations :

Features provided by SIEM:

>**Centralized Log Collection** : collects logs and centralizes them in one place
>**Normalization of Logs** : Even if we have different OS , SIEM centralizes and save logs in one consistent format
>**Correlation of Logs** : SIEM correlates the logs of different sources and finds any relationship between them
>**Real-time Alerting**
>**Dashboards and Reporting** 

splunk Dashboard example
![Pasted image 20261126235109.png](Photo/Pasted%20image%2020261126235109.png)


# Log sources :

## Windows Machine

Windows records every event that can be viewed through the Event Viewer.

![Pasted image 20261126235508.png](Photo/Pasted%20image%2020261126235508.png)

## Linux Machine:

Some of the common locations where Linux stores logs are:

>- /var/log/httpd: Contains HTTP Request  / Response and error logs.
>- /var/log/cron: Events related to cron jobs are stored in this location.
>- /var/log/auth.log and /var/log/secure: Stores authentication-related logs.
>-  /var/log/kern: This file stores kernel-related events.





![siem_hub_and_spoke_design.svg](Photo/siem_hub_and_spoke_design.svg)


## Log ingestion: how logs get into a SIEM

###### Logs hold a lot of useful security information. A SIEM can collect them in four main ways:

> **Agent / Forwarder:** A small program installed on the computer. It picks the important logs and sends them to the SIEM. (Splunk calls its agent a "forwarder".)
> 
> **Syslog:** A standard protocol that systems like web servers and databases use to send their logs to one central place in real time.
> 
>**Manual upload:** You upload saved log files by hand, which is useful for quick analysis of old data. The SIEM cleans and organizes them (normalizes them) so they can be searched. Splunk and ELK both support this.
>
> **Port forwarding:** The SIEM listens on a specific port, and the devices send their logs to that port.


## Alerting Process And Analysis 

### Detection rules in a SIEM


Think of a detection rule as a tripwire. You tell the SIEM, "if you see this happen, let me know." That way analysts hear about a problem right when it starts, not hours later.

Here are a few everyday examples:

>-**Too many failed logins:** If someone fails to log in 5 times in 10 seconds, that's probably not a person mistyping their password. It's more likely a bot guessing, so the SIEM raises an alert.
>
>- **A login that works after many failures:** This one is worse. It can mean the guessing worked and the attacker is now inside.
>
>- **A USB drive plugged in:** If your company doesn't allow USB devices, every connection is worth a look.
>
>- **Too much data leaving the network:** If more than 25 MB goes out, someone may be stealing data. The exact limit depends on what's normal for the company.


## NB: Event IDs

Every type of activity is logged with a specific **ID**, a number that works like a label. In the Windows logs this is the **Event ID**, and the SIEM uses it to find things quickly.

Instead of reading thousands of log lines, the analyst searches for one number:

|Event ID|What it means|
|---|---|
|4624|Successful login|
|4625|Failed login|
|4688|New process created|
|4720|New user account created|
|4698|Scheduled task created|
|Sysmon 1|Process creation (with more details)|
|Sysmon 3|Network connection|
