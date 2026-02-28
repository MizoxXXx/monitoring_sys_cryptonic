# ⚡ Wazuh Security Detection Lab

> A professional home lab simulating real-world cyber attacks and detection using **Wazuh SIEM**, **Snort NIDS**, **Cowrie Honeypot**, and **Sysmon** — all running on VMware Workstation.

<p align="center">
  <img src="https://img.shields.io/badge/Wazuh-4.7.5-00d4ff?style=for-the-badge&logoColor=white"/>
  <img src="https://img.shields.io/badge/Snort-NIDS-ff4444?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Cowrie-Honeypot-ff6b35?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Sysmon-v15.15-0078d4?style=for-the-badge&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/MITRE-ATT%26CK-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/VMware-Workstation-607078?style=for-the-badge&logo=vmware&logoColor=white"/>
</p>

<p align="center">
  <a href="https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/attack_plan.html">
    <img src="https://img.shields.io/badge/🗺️%20View%20Interactive%20Attack%20Plan-Click%20Here-00d4ff?style=for-the-badge"/>
  </a>
</p>

---

## 🏗️ Lab Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                  VMware NAT — 192.168.153.0/24                │
│                                                               │
│  ┌──────────────┐     ┌─────────────────────┐      ┌────────┐ │
│  │ Kali Linux   │────▶│   Ubuntu Server     │◀────│Win 11  │ │
│  │192.168.153.135│    │  192.168.153.131     │     │.153.1  │ │
│  │              │     │  Wazuh Manager       │     │Agent   │ │
│  │ ATTACKER     │     │  Snort NIDS          │     │Sysmon  │ │
│  │ nmap         │     │  Cowrie Honeypot     │     │FIM     │ │
│  │ hydra        │     │  Dashboard :443      │     │        │ │
│  │ metasploit   │     │  Port 22 → Cowrie    │     │        │ │
│  └──────────────┘     └──────────────────────┘     └────────┘ │
└───────────────────────────────────────────────────────────────┘
         All traffic intercepted by Snort on ens33
```

---

## 🖥️ Lab Machines

| Machine | OS | IP Address | Role |
|---|---|---|---|
| Kali Linux | Kali Rolling | `192.168.153.135` | Attacker — nmap, hydra, metasploit |
| Ubuntu Server | Ubuntu 22.04 LTS | `192.168.153.131` | Wazuh Manager + Snort + Cowrie |
| Windows 11 | Windows 11 Pro | `192.168.153.1` | Wazuh Agent + Sysmon endpoint |

---

## 🔧 Detection Stack

| Layer | Tool | What It Detects |
|---|---|---|
| 🔴 Network | **Snort NIDS** | Packet-level: scans, exploits, brute force patterns, shellcode |
| 🟠 Deception | **Cowrie Honeypot** | Attacker credentials, commands, file downloads, full session |
| 🔵 Endpoint | **Sysmon + Wazuh Agent** | Process creation, network connections, file changes, registry |
| 🟢 Correlation | **Wazuh Manager** | Aggregates all sources, applies MITRE ATT&CK tags, active response |

---

## ⚔️ Attack Scenarios

| # | Attack | Tool | Victim | MITRE | Alert Level |
|---|---|---|---|---|---|
| 01 | Network Reconnaissance | `nmap -sS` | Ubuntu + Windows | T1046 | 10 |
| 02 | SSH Brute Force | `hydra` | Ubuntu (Cowrie) | T1110 | 12–14 |
| 03 | Honeypot Compromise | `ssh` | Cowrie fake shell | T1078 · T1059 | 15 |
| 04 | RDP Brute Force | `hydra` | Windows 11 | T1110.001 | 12–14 |
| 05 | Web Application Attack | `nikto` · `sqlmap` | Ubuntu (Apache) | T1190 | 10–13 |
| 06 | File Integrity Violation | PowerShell | Windows 11 | T1565 · T1204 | 10 |
| 07 | Metasploit SMB Exploit | `msfconsole` | Ubuntu + Windows | T1203 · T1059.001 | 15 |

> 📊 **[View the full interactive attack plan with detection flows →](https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/attack_plan.html)**

---

## 📁 Repository Structure

```
wazuh-security-lab/
│
├── README.md                          ← You are here
├── attack_plan.html                   ← Interactive attack schema (GitHub Pages)
│
├── configs/
│   ├── ubuntu/
│   │   ├── ossec.conf                 ← Wazuh Manager config
│   │   ├── local_rules.xml            ← Custom detection rules
│   │   ├── cowrie.cfg                 ← Cowrie honeypot config
│   │   └── snort/
│   │       ├── snort.conf             ← Snort main config
│   │       └── local.rules            ← Custom Snort rules
│   │
│   └── windows/
│       ├── ossec.conf                 ← Wazuh Agent config
│       └── sysmonconfig.xml           ← Sysmon config (SwiftOnSecurity)
│
└── screenshots/
    ├── WinAgent_connected.png
    ├── ossec_logs.png
    ├── sysmon_working.png
    ├── statistics.png
    ├── nmap_scan.png
    ├── nmap_Scan__2_.png
    ├── snort_monitoring.png
    ├── ping_detected.png
    ├── attack_hydra.png
    ├── ssh_cowrie.png
    ├── cowrie_working.png
    ├── cowrie_wazuh.png
    ├── commands_detected.png
    ├── alerts.png
    ├── alerts1.png
    ├── Failed_Login.png
    └── exe_detected.png
```

---

## 🚀 Quick Setup Guide

### Prerequisites
- VMware Workstation
- Ubuntu Server 22.04 ISO
- Kali Linux ISO
- Windows 11 ISO

### 1 — Network Configuration

All VMs use VMware NAT (VMnet8) on subnet `192.168.153.0/24`.

Assign static IPs on Ubuntu (`/etc/netplan/00-installer-config.yaml`):
```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses: [192.168.153.131/24]
      routes:
        - to: default
          via: 192.168.153.2
      nameservers:
        addresses: [192.168.153.2, 8.8.8.8]
```

### 2 — Wazuh All-in-One Install (Ubuntu)
```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
curl -sO https://packages.wazuh.com/4.x/config.yml
# Edit config.yml with IP 192.168.153.131
sudo bash wazuh-install.sh -a
```

### 3 — Wazuh Agent (Windows)
```powershell
.\wazuh-agent-4.x.x-1.msi /q WAZUH_MANAGER="192.168.153.131" WAZUH_AGENT_NAME="WinAgent"
NET START WazuhSvc
```

### 4 — Snort (Ubuntu)
```bash
sudo apt install snort -y
# Set HOME_NET to 192.168.153.0/24 in /etc/snort/snort.conf
sudo systemctl enable snort && sudo systemctl start snort
```

### 5 — Cowrie Honeypot (Ubuntu)
```bash
sudo adduser --disabled-password cowrie
sudo su - cowrie
git clone https://github.com/cowrie/cowrie && cd cowrie
virtualenv --python=python3 cowrie-env
source cowrie-env/bin/activate
pip install -r requirements.txt
bin/cowrie start
```

Redirect port 22 to Cowrie:
```bash
sudo iptables -t nat -A PREROUTING -i ens33 -p tcp --dport 22 -j REDIRECT --to-port 2222
sudo iptables-save | sudo tee /etc/iptables/rules.v4
```

### 6 — Sysmon (Windows)
```powershell
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

---

## 📸 Evidence — Lab Infrastructure

### ✅ Windows Agent Active & Connected

WinAgent (ID 001) registered and fully active on Wazuh Manager. 100% agent coverage. Last keep-alive confirmed.

![WinAgent Connected](screenshots/WinAgent_connected.png)

---

### ✅ Wazuh Agent Startup Logs (Windows)

Agent connecting to `192.168.153.131:1514`, loading Sysmon/Operational, FIM scan started, CIS Windows 11 Enterprise SCA evaluation completed in 9 seconds.

![OSSEC Agent Logs](screenshots/ossec_logs.png)

---

### ✅ Sysmon v15.15 Installed (Windows)

Sysmon64 installed with SwiftOnSecurity config, schema version 4.90 validated. `SysmonDrv` kernel driver running.

![Sysmon Installed](screenshots/sysmon_working.png)

---

### ✅ WinAgent Dashboard — MITRE + FIM + SCA

MITRE top tactics detected: Execution (121), Discovery (92), Persistence (92), Privilege Escalation (88), Defense Evasion (86). FIM showing real-time file modifications. CIS Windows 11 Benchmark SCA scan active.

![WinAgent Dashboard](screenshots/statistics.png)

---

## 📸 Evidence — Attack Simulations

### 🔍 Attack 01 — Network Reconnaissance (Nmap)

**Kali command:**
```bash
nmap -sCV -O -Pn 192.168.153.131
```

Nmap fingerprints the target: port 22 (Cowrie honeypot), port 2200 (real SSH — OpenSSH 8.9p1 Ubuntu), port 2222 (Cowrie raw listener). OS identified as Linux 5.0–5.14.

![Nmap Full Scan](screenshots/nmap_scan.png)

Second scan confirming Cowrie is correctly answering on port 22 with a convincing SSH fingerprint identical to port 2222.

![Nmap Scan 2](screenshots/nmap_Scan__2_.png)

---

### 🔴 Snort Detecting Nmap SYN Scan in Real Time

Snort rule `1000002` firing on every SYN packet from `192.168.153.135:43704` → `192.168.153.131`. Classification: **Detection of a Network Scan**. Last line shows `1000003` — **SSH Brute Force Attempt** also triggered.

![Snort Nmap Detection](screenshots/snort_monitoring.png)

---

### 🔴 Snort Detecting ICMP Ping Reconnaissance

Snort rule `1000001` catching rapid ICMP ping sweep. Classified as **ICMP Ping Reconnaissance**.

![Snort Ping Detection](screenshots/ping_detected.png)

---

### 🔥 Attack 02 — SSH Brute Force via Hydra

**Kali command:**
```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://192.168.153.131 -t 4
```

Hydra reporting **3 valid passwords found** (`password`, `12345`, `123456789`) — all fake credentials accepted by Cowrie. Attacker believes they successfully authenticated.

![Hydra Brute Force](screenshots/attack_hydra.png)

---

### 🍯 Attack 03 — Attacker Inside Cowrie Honeypot

**Kali command:**
```bash
ssh root@192.168.153.131
```

Attacker lands in fake Ubuntu shell (`ubuntu-srv`). Runs `ls`, `whoami`, `sudo -l` — every command silently logged. Attacker has no idea they are inside a honeypot.

![SSH Cowrie Session](screenshots/ssh_cowrie.png)

---

### 🍯 Cowrie Session Events (JSON Log)

Raw Cowrie JSON — `cowrie.session.closed` event from `192.168.153.135`. Session ID, duration, and protocol all captured.

![Cowrie Session Log](screenshots/cowrie_working.png)

---

### 🍯 Cowrie Command Logging (JSON)

Every attacker command recorded: `cowrie.command.input` events for `ls`, `whoami`, `sudo -l` — with exact timestamp, session ID `443f6ebbff03`, and source IP `192.168.153.135`.

![Cowrie Commands](screenshots/commands_detected.png)

---

### 🟢 Cowrie Alerts in Wazuh Dashboard

Full attack chain visible in Wazuh Security Events:
- `Rule 100200` — Failed login attempt (Level 12)
- `Rule 100201` — **ATTACKER LOGGED IN — High Priority** (Level 15)
- `Rule 100202` — Attacker executed command (Level 13, fired 4 times)

![Cowrie Wazuh Dashboard](screenshots/cowrie_wazuh.png)

---

### 🟢 Wazuh Real-Time Alert Stream

Level 6 IDS events from Snort (source `192.168.153.135`) escalating to **Level 10** "Multiple IDS alerts for same id" — Wazuh correlation rule firing on repeated Snort events from the same attacker IP.

![Wazuh Alert Stream](screenshots/alerts.png)

Full rule chain: PAM events, interface entering promiscuous mode (level 8), memory warning (level 12), FIM integrity changes (level 7), Snort IDS events (rules 20100/20101, level 6–8).

![Wazuh Alert Detail](screenshots/alerts1.png)

---

### 🪟 Windows — Failed Login Detection (MITRE Tagged)

Wazuh alert on WinAgent: **Logon failure — Unknown user or bad password** (Rule 60122, Level 5). MITRE techniques **T1078** and **T1531** automatically tagged. Tactics mapped: Defense Evasion, Persistence, Privilege Escalation, Initial Access, Impact.

![Windows Failed Login](screenshots/Failed_Login.png)

---

### 🪟 Sysmon — File Creation Event (EventID 11)

Wazuh catching Sysmon EventID 11 (FileCreate) from `Microsoft-Windows-Sysmon/Operational`. PowerShell created a file in `C:\Users\dell\AppData\Local\Temp\` — detected in real time by WinAgent and forwarded to Wazuh Manager (ubuntux).

![Sysmon File Detection](screenshots/exe_detected.png)

---

## 📊 Wazuh Dashboard — Filter Reference

| What to See | Filter |
|---|---|
| All attacks from Kali | `data.srcip: 192.168.153.135` |
| Snort alerts only | `rule.groups: snort` |
| Cowrie alerts only | `rule.groups: cowrie` |
| Windows endpoint only | `agent.name: WinAgent` |
| Brute force attempts | `rule.groups: authentication_failures` |
| High severity only | `rule.level: [10 TO 15]` |
| Sysmon events | `rule.groups: sysmon` |
| File integrity | Integrity Monitoring → WinAgent |
| MITRE coverage map | Threat Intelligence → MITRE ATT&CK |

---

## 🛡️ Active Response

Wazuh automatically blocks attacking IPs via `iptables` when brute force is detected:

```bash
# Verify Kali was blocked after hydra attack
sudo iptables -L | grep 192.168.153.135

# Check active response log
sudo tail -20 /var/ossec/logs/active-responses.log
```

---

## 🔗 References

- [Wazuh Documentation](https://documentation.wazuh.com)
- [Cowrie Honeypot](https://github.com/cowrie/cowrie)
- [Snort Rules Reference](https://www.snort.org/documents)
- [Sysmon Config — SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config)
- [MITRE ATT&CK Framework](https://attack.mitre.org)

---

<p align="center">
  <sub>Built for learning purposes · All attacks performed in isolated lab environment · VMware NAT 192.168.153.0/24</sub>
</p>
