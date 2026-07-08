# Active Directory Home Lab - Blue Team & Red Team

A comprehensive home lab project demonstrating a complete attack and detection cycle in an Active Directory environment. This project shows how attackers exploit RDP services and how defenders detect these attacks using Splunk and endpoint telemetry.

## Project Overview

This lab simulates a real-world enterprise scenario where I built an Active Directory infrastructure from scratch, executed a credential brute force attack against it, and then detected and analyzed the attack using SIEM tools.

**Duration:** 1 week  
**Environment:** VirtualBox (NAT Network)  
**Key Focus:** Red Team Attack → Blue Team Detection

---

## Network Architecture

<img width="1035" height="1090" alt="image" src="https://github.com/user-attachments/assets/36255ee7-cbcd-42e3-ad43-dc1de1be0d9c" />


The lab consists of 4 virtual machines on VirtualBox (NAT Network):

- **Domain Controller:** Windows Server 2022 (IP: 192.168.10.7)
  - Active Directory Domain Services
  - Splunk Universal Forwarder + Sysmon for log collection

- **SIEM Server:** Splunk Enterprise (IP: 192.168.10.10)
  - Centralized log collection and analysis platform
  - Real-time threat detection and event correlation

- **Target Machine:** Windows 10 (DHCP)
  - Member of Naji.local domain
  - Splunk Universal Forwarder + Sysmon for endpoint telemetry
  - Atomic Red Team for technique simulation

- **Attacker Machine:** Kali Linux (IP: 192.168.10.250)
  - Red team operations (Hydra brute force attack)
  - Security testing and penetration testing tools

**Network:** 192.168.10.0/24 (NAT Network)

---

## Lab Setup & Configuration

### 1. Active Directory Setup
- Installed Windows Server 2022 as Domain Controller
- Created domain: `Naji.local`
- Created user accounts with credentials
- Enabled Remote Desktop Protocol (RDP) for lateral movement simulation

### 2. Endpoint Configuration
- Enabled RDP on target Windows 10 machine
- Installed Sysmon for advanced endpoint telemetry
- Installed Splunk Universal Forwarder for log collection
- Added target machine to Active Directory domain

### 3. SIEM Configuration
- Deployed Splunk Enterprise as centralized logging platform
- Configured Universal Forwarder to ship Windows Event Logs
- Enabled Security Event logging (Event ID 4624, 4625)

---

## Attack Phase: Red Team

### Tools Used
- **Hydra:** Credential brute force tool (RDP protocol)
- **xfreerdp:** Manual verification of credentials

### Attack Execution

First, I attempted using **Crowbar** (an older RDP brute force tool), which failed due to compatibility issues with modern xfreerdp versions. This required debugging and tool switching—a realistic pentest scenario.

Switched to **Hydra** with a password wordlist:

```bash
hydra -l ahmed -P passwords.txt rdp://192.168.10.100
```

**Result:** Successfully cracked the password for user `ahmed`

<img width="912" height="464" alt="image" src="https://github.com/user-attachments/assets/ad189433-c09f-496b-b066-bb117840ce5b" />


The attack generated numerous failed login attempts before the successful breach, creating a detectable pattern in the logs.

---

## Detection Phase: Blue Team

### Tools Used
- **Splunk Enterprise:** SIEM platform for log analysis
- **Sysmon:** Advanced endpoint telemetry
- **Windows Event Logs:** Security event logging

### Investigation & Detection

After running the attack, I switched to the blue team role and searched Splunk for evidence.

#### Key Findings:

**Failed Login Attempts (EventCode 4625):** 238 instances

<img width="1079" height="809" alt="image" src="https://github.com/user-attachments/assets/25841b17-b673-473a-a2d2-ffc45486f136" />

**Attack Details Visible in Logs:**
- Account Name: `ahmed`
- Failure Reason: "Unknown user name or bad password"
- Source Machine: `kali`
- Source IP: `192.168.10.250`
- Exact timestamps of each attempt

<img width="1058" height="778" alt="image" src="https://github.com/user-attachments/assets/10c9a84f-9bb4-4be5-9cef-012fb3b90774" />


**Key Insight:** Every single attack attempt was logged with full context. A SOC analyst could have detected and stopped this attack in real-time by:
1. Setting an alert on multiple failed logins from the same source
2. Identifying the source IP/machine immediately
3. Blocking RDP traffic from that source

---

## Simulation & Techniques: MITRE ATT&CK

### Atomic Red Team Integration

After the brute force exercise, I used **Atomic Red Team** to simulate additional attack techniques mapped to MITRE ATT&CK Framework.

**Technique Executed:** T1136.001 (Create Local User)

This simulated post-exploitation activity where an attacker would create persistence mechanisms. The technique was fully logged in Splunk, demonstrating how different phases of an attack appear in telemetry.

---

## Key Learnings

1. **Attack-Detection Correlation:** Understanding how attacks manifest in logs is critical for building effective detections. Seeing the 238 failed logins followed by a successful login creates a clear pattern to alert on.

2. **Tool Debugging Under Pressure:** The initial failure with Crowbar required quick problem-solving. In real pentesting, adapting tools on the fly is essential.

3. **Importance of Telemetry:** Sysmon and Windows Event Logs captured everything. A single compromised account could be the entry point for much more damage, making early detection vital.

4. **Red Team ↔ Blue Team Perspective:** Performing both roles in the same lab made the concepts click faster. I understood *why* certain log fields matter and *what* defenders should monitor.

---

## Tools & Technologies

### Infrastructure
- VirtualBox
- Windows Server 2022
- Windows 10
- Kali Linux
- Ubuntu Server (for additional labs)

### Attack Tools
- Hydra (Brute Force)
- xfreerdp (RDP Client)
- Crowbar (attempted)

### Detection & Monitoring
- Splunk Enterprise (SIEM)
- Splunk Universal Forwarder (Log Shipping)
- Sysmon (Endpoint Telemetry)

### Simulation
- Atomic Red Team (MITRE ATT&CK)

---

## How to Use This Lab for Learning

1. **Understand Active Directory:** Set up the DC and domain structure
2. **Practice Attacking:** Try different credential brute force techniques
3. **Learn Detection:** Set up Splunk and search for the attack indicators
4. **Create Alerts:** Build detection rules based on the patterns you find
5. **Simulate More Techniques:** Use Atomic Red Team to practice detecting other ATT&CK techniques

---

## Next Steps

This is the foundation for more advanced labs:
- **Advanced SOC:** Building correlation rules and playbooks

---


---

## Author

Built by: Naji  
Date: July 2026

## License

This project is shared for educational purposes. Feel free to use and adapt it for your own learning labs.


---

**Last Updated:** July 2026
