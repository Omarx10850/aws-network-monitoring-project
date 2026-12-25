# AWS Network Monitoring Project

Extending my on-premises [Raspberry Pi monitoring lab](https://github.com/Omarx10850/nms-lab-pi) into AWS: cloud hosts monitored by Zabbix, built step by step alongside my AWS Cloud Practitioner studies (certified May 2026).

**Status:** Phase 1 complete (EC2 host with Zabbix agent). More phases will be added as the project grows.

---

## Phase 1: Monitored EC2 instance ✅

**Goal:** stand up a cloud host that the Zabbix server can monitor.

**What I built**
- Amazon Linux 2023 `t2.micro` instance in `eu-west-2` (London)
- Zabbix agent installed, enabled and running as a service
- Security group restricting SSH to my own IP address only

**SSH session to the instance**

![SSH connection](AWS_Project_Screenshots/ssh-connection.png)

**Zabbix agent running**

![Zabbix agent running](AWS_Project_Screenshots/zabbix-running.png)

---

## Technologies

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud compute instance |
| Amazon Linux 2023 | Server OS |
| AWS Security Groups | Host-level firewall |
| Zabbix Agent | Metric collection |
