# Wazuh SIEM Home Lab – Log Monitoring & File Integrity Detection

## Project Overview
This project demonstrates the implementation of a **Security Information and Event Management (SIEM) home lab** using **Wazuh**.  
The lab simulates real-world **Security Operations Center (SOC)** workflows by collecting logs from an endpoint, detecting security-relevant events, and generating alerts through a centralized SIEM dashboard.

The primary objective of this project is to gain **hands-on experience with SIEM tools**, understand **log monitoring and file integrity detection**, and practice **SOC alert triage and analysis**.

## Project Objectives
- Deploy a SIEM environment using Wazuh  
- Collect and analyze logs from an endpoint system  
- Implement **File Integrity Monitoring (FIM)**  
- Generate and validate security alerts  
- Understand SOC-style monitoring and incident detection workflows  


### Components
- **Wazuh Manager (Ubuntu)** – Central analysis and management server  
- **Wazuh Agent (Windows)** – Endpoint collecting logs and system events  
- **Wazuh Dashboard** – Web interface used for monitoring and alert analysis  

---

## Tools & Technologies
- **Wazuh SIEM**
- **Ubuntu Linux**
- **Windows OS**
- **File Integrity Monitoring (FIM)**
- **Log Analysis & Security Monitoring**

---

## Detection Use Case: File Integrity Monitoring (FIM)
File Integrity Monitoring was implemented to detect:
- File creation
- File modification
- File deletion

### Detection Flow
1. A directory on the Windows endpoint is configured for monitoring  
2. Any file change is detected by the Wazuh agent in real time  
3. The event is forwarded to the Wazuh Manager  
4. A security alert is generated and indexed  
5. Alerts are visualized and analyzed in the Wazuh Dashboard  

This use case simulates common SOC scenarios such as:
- Unauthorized file changes  
- Malware or ransomware activity  
- Insider threats  

---

## Alert Analysis
Using the Wazuh Dashboard, the following alert details were analyzed:
- Timestamp of the event  
- File path and action performed  
- Alert severity  
- Affected agent (endpoint)  

This process mirrors how **SOC analysts validate and triage alerts** in real environments.

---

##  Repository Structure
Wazuh-SIEM-Home-Lab/
<br>
│
<br>
├── README.md
<br>
├── setup/
<br>
├── configuration/
<br>
└── detection/
<br>

## Key Learnings
- Understanding of **SIEM architecture and data flow**
- Hands-on experience with **Wazuh SIEM**
- Implementation of **File Integrity Monitoring (FIM)**
- Practical exposure to **SOC alert analysis and monitoring**
- Improved understanding of **Blue Team security operations**

---

## Disclaimer
This project was created **strictly for educational and learning purposes** using a controlled home lab environment.  
No production systems or real user data were involved.

---

## Author
**Avdhut Gogawale**  
Cybersecurity Enthusiast   
