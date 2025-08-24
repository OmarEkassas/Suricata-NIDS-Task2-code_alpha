# Suricata NIDS (Task 2)

## 📌 Overview
This project demonstrates the setup of a **Network Intrusion Detection System (NIDS)** using Suricata.  
It covers:
1. Suricata installation and configuration.
2. Custom rules and alerts.
3. Continuous monitoring of network traffic.
4. Automatic response with Fail2Ban.
5. Optional visualization using EveBox dashboards.

---

## ⚙️ Configuration Files
- `suricata.yaml` → Main Suricata configuration file.
- `local.rules` → Custom detection rules (e.g., ICMP ping, HTTP).
- `jail.local` → Fail2Ban jail for Suricata alerts.
- `suricata-filter.conf` → Fail2Ban filter definition.

---

## 🚀 Usage
Start Suricata on your network interface:
```bash
sudo suricata -c /etc/suricata/suricata.yaml -i eth0
