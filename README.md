# Wazuh-Scripts
 Scripts for Wazuh

# test_wazuh_alerting.sh

`test_wazuh_alerting.sh` is an automated **Wazuh alert generation tool** designed for blue teams, SOC analysts, security engineers, and homelab defenders who want to quickly validate Wazuh detections using *real activity* instead of synthetic log injection.

The script performs genuine network scans, authentication failures, web attacks, and host-level actions against a target system, producing natural event logs that Wazuh agents ingest and alert on.  
This makes it ideal for verifying:

- Log collection  
- Rule triggers  
- Alert flow  
- Elastic/OpenSearch indexing  
- Dashboard visibility  

---

## 🚀 Features

### Network & IDS Activity
- SYN, UDP, and service/version scans  
- Vulnerability script scanning  
- SMB enumeration attempts  
- DNS query bursts  
- ICMP spike  
- Weird TCP flag packets  
- ARP spoofing (brief and controlled)  
- DHCP noise generation  
- Firewall-triggering connection tests  

### Web Attack Simulation
- SQL injection payloads  
- XSS probes  
- Shellshock-style user agents  
- CMS login brute-force attempts  
- Command injection attempts  

### Linux Host Events
- SSH brute-force failures  
- File Integrity Monitoring (FIM) triggers  
- sudo/token failures  
- Recon-style system enumeration  

### Windows Host Events
- RDP authentication failures  
- SMB/NetBIOS probing  
- PowerShell execution attempts  
- WMI queries  
- WinRM enumeration (if enabled)

Every action generates **authentic logs** the same way a real attacker would, allowing Wazuh to detect and classify them natively.

---

## 📦 Usage

```bash
chmod +x test_wazuh_alerting.sh
./test_wazuh_alerting.sh <target-ip>
```

### Running the script will generate alerts including, but not limited to:

- Authentication failures

- Network scan detections

- IDS signatures

- Web attack alerts

- PowerShell and WMI warnings

- FIM alerts

- SMB/RDP event logs

### ⚠️ Safety Notice

Use this script ONLY in isolated lab environments or on systems you own.
It intentionally generates aggressive, noisy, and suspicious behavior that will absolutely trigger security tools.

### 🎯 Why This Script Exists

- Manually generating Wazuh alerts is slow and repetitive. This script provides a one-command adversary simulation that helps you:

- Validate a fresh Wazuh deployment

- Ensure agent → manager → SIEM → dashboard flow works

- Test custom Wazuh rules

- Benchmark ingestion performance

- Train SOC analysts

- Stress-test detection pipelines

- It is effectively a contained attack simulator for Wazuh environments.



# mal_simulator.sh  Safe Malware Behavior Simulator  
A harmless but highly effective malware-behavior simulation script for testing **Wazuh**, **Sysmon**, **AV**, **FIM**, and **SIEM alerting pipelines**.  

This script mimics common malware techniques:

- Dropping EICAR files  
- Launching suspicious child processes  
- Simulated command-and-control (C2) beaconing  
- Fake payload download attempts  
- Persistence creation (cron + autostart)  
- File Integrity Monitoring (FIM) triggers  
- Reconnaissance and exfiltration behavior  

All artifacts are **automatically cleaned up** afterward, leaving the system untouched while still generating rich security alerts.

---

## ✨ Features

### ✔ EICAR Drops
Writes EICAR test strings into multiple directories to trigger AV/EDR detection.

### ✔ Suspicious Processes
Spawns child processes that resemble malware reconnaissance and credential access.

### ✔ Fake C2 Traffic
Sends HTTP requests to benign URLs to mimic beaconing behavior.

### ✔ Fake Payload Downloads
Uses `wget` to simulate attempts to fetch malicious binaries.

### ✔ Persistence Simulation
Creates:
- A cron job  
- An autostart `.desktop` entry  

Both removed during cleanup.

### ✔ FIM Modification Events
Edits shell configuration files and creates suspicious temp files to generate File Integrity alerts.

### ✔ Exfiltration Simulation
Packages a file (hostname) into a tar archive and POSTs it to a fake upload endpoint.

### ✔ Full Cleanup
Every artifact and persistence mechanism created is removed:

- EICAR test files  
- Autostart entries  
- Cron job  
- Temporary files  
- Payloads and exfil archives  

---

## 🚀 Usage

Run the script locally on a Linux host:

```bash
chmod +x malware_simulator.sh
./malware_simulator.sh
```





### 🤝 Contributions

Pull requests and ideas for additional event modules are welcome — especially new detection categories, OS-specific behavior, or randomized attack profiles.
