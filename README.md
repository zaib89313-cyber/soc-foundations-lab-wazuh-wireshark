# Blue Team SOC Foundations Lab (Week 1)

**Cyberster Blue Team Internship | Week 1 (Days 1-7)**
Networking, packet analysis, a virtual security lab, a Wazuh SIEM with two agents, and a first alert-triage exercise.

![SIEM](https://img.shields.io/badge/SIEM-Wazuh%204.14.5-blue) ![Tool](https://img.shields.io/badge/Tool-Wireshark-1679a7) ![Lab](https://img.shields.io/badge/Lab-VirtualBox-183a61) ![Focus](https://img.shields.io/badge/Focus-Blue%20Team%20%2F%20SOC-00bcd4) ![Type](https://img.shields.io/badge/Type-Lab%20Project-orange)

**Intern:** Akhtar Zaib | **Instructor:** Mir Wali Chandio | **Date:** December 2026
**Full report (PDF):** [`docs/Week1-Report.pdf`](docs/Week1-Report.pdf)

> All work and screenshots come from my **own isolated lab**. No public IPs or third-party systems were tested.

---

## Summary

In seven days I went from networking basics to a working monitoring lab:

- Captured and analysed network traffic in **Wireshark** (ARP, DNS, DHCP, UDP, ICMP)
- Built a safe, isolated lab in **VirtualBox** (NAT + Host-only, snapshot saved)
- Deployed a **Wazuh v4.14.5** server (manager, indexer, dashboard)
- Connected a **Kali Linux** agent and a **Windows** agent (both *Active*)
- Generated a controlled failed login and found it in Wazuh
- Triaged alerts using a six-step analyst method

---

## Lab environment

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Kali Linux VM | 4,719 MB RAM, 6 CPUs, 81.39 GB disk. Adapter 1: NAT, Adapter 2: Host-only. Snapshot saved |
| Wazuh server | v4.14.5 OVA (manager + indexer + dashboard), 8,192 MB RAM, 4 CPUs, IP `192.168.56.108` |
| Endpoints | Kali Linux (agent 002, `192.168.56.102`) and a Windows endpoint, both Active |
| Network | Host-only `192.168.56.0/24` for lab traffic, NAT for updates |
| Tools | Wireshark, VirtualBox, Wazuh dashboard (Endpoints, Discover, Threat Hunting) |

![Lab network diagram](screenshots/01-lab-network-diagram.png)

---

## Day-by-day

| Day | Topic | Result |
|---|---|---|
| 1 | Networking fundamentals and Wireshark | Protocol notes, 29-packet capture, lab network diagram |
| 2 | VirtualBox lab setup | Kali VM with NAT + Host-only, snapshot |
| 3 | Wazuh server installation | Wazuh v4.14.5 OVA imported and sized |
| 4 | Validate services and dashboard | Console login and dashboard reachable over HTTPS |
| 5 | Wazuh agent on Kali | Agent installed, shown as Active |
| 6 | Windows agent and controlled log test | Windows connected, failed login found in Discover |
| 7 | Navigation and alert triage | Dashboard metrics, rule 5502 triage, SCA review |

### Day 1: Networking and Wireshark
- Reviewed TCP/IP and OSI models, IPv4 and subnets (`192.168.56.0/24` = 254 usable hosts).
- TCP three-way handshake (SYN, SYN/ACK, ACK) vs connectionless UDP.
- Wireshark display filters used: `arp`, `dns`, `icmp`, `tcp`, `udp`, `tcp.port == 443`.

What the capture showed:

| Packet | Observation |
|---|---|
| 2 | **DHCP Discover**: `0.0.0.0` broadcasting to `255.255.255.255`, UDP 68 to 67 |
| 3-4 | **UDP 443 (QUIC)** to the VM's NAT address, answered with ICMP *Port unreachable* |
| ARP | Repeated "Who has 192.168.56.108?" followed by ICMP *Host unreachable* (Wazuh server was not answering yet) |
| Background | ICMPv6 Router Solicitation to `ff02::2`, normal IPv6 chatter |

![DHCP Discover](screenshots/02-wireshark-dhcp-discover.png)
![UDP 443 and ICMP](screenshots/03-wireshark-udp443-icmp.png)

**Takeaway:** knowing normal traffic is the first step to spotting abnormal traffic. An ICMP error does not always mean a host is down.

Common ports covered:

| Port | Service | Purpose |
|---|---|---|
| 22 | SSH (TCP) | Secure remote login |
| 53 | DNS | Name lookups |
| 67 / 68 | DHCP (UDP) | Automatic IP settings |
| 80 / 443 | HTTP / HTTPS | Web traffic, 443 uses TLS |
| 123 | NTP (UDP) | Time synchronisation |
| 3389 | RDP | Remote desktop |

### Day 2: VirtualBox lab
- **Adapter 1 (NAT):** outbound internet for updates, others cannot start connections to the VM.
- **Adapter 2 (Host-only):** private lab network. Promiscuous mode set to *Allow All* so Wireshark can see the traffic.
- **Bridged mode was deliberately not used**, because it puts the VM on the physical network.
- Snapshot saved so the VM can be restored to a clean state.

![Kali VM details](screenshots/04-virtualbox-kali-details.png)
![Host-only adapter](screenshots/06-kali-adapter2-hostonly.png)

### Day 3: Wazuh server
| Component | Role |
|---|---|
| Agent | Runs on the endpoint, collects logs and sends them to the server |
| Server (manager) | Analyses events with decoders and rules, creates alerts |
| Indexer | Stores alert and event data for searching |
| Dashboard | Web interface for analysts |

Imported the official **v4.14.5 OVA**, allocated 8 GB RAM and 4 CPUs (recommended for a small lab of up to 25 agents), booted it and confirmed the version banner.

![Wazuh OVA imported](screenshots/07-wazuh-ova-imported.png)

### Day 4: Validate services

| Port | Protocol | Purpose |
|---|---|---|
| 443 | TCP | Dashboard over HTTPS |
| 1514 | TCP | Agent connection to the server |
| 1515 | TCP | Agent enrollment |
| 55000 | TCP | Wazuh server API |
| 9200 | TCP | Indexer API (normally internal) |

![Console login](screenshots/09-wazuh-console-login.png)
![Dashboard login](screenshots/10-wazuh-dashboard-login.png)

### Day 5: Wazuh agent on Kali
1. Dashboard, *Agents management*, *Deploy new agent*, Linux DEB amd64, manager IP `192.168.56.108`.
2. Ran the generated command: downloaded `wazuh-agent_4.14.5-1_amd64.deb` (13 MB) and installed it with `dpkg`.
3. `systemctl daemon-reload`, then enabled and started `wazuh-agent`.
4. Confirmed Kali as **Active** in the dashboard.

Observation: `wget` hit a read error at ~90% and resumed with HTTP 206, so a short network hiccup does not need a reinstall. *Active* means connected, not that every log source is collected, so event data still has to be checked.

![Agent install](screenshots/11-kali-agent-install.png)
![Endpoints Active (2)](screenshots/12-endpoints-active-2.png)

### Day 6: Windows agent and controlled log test
- Deployed the Windows agent and confirmed it connected (default group).
- Entered a wrong password on the Kali login screen in my own lab.
- Found related `lightdm` events in Wazuh Discover (agent `kali`, `192.168.56.102`) at 16:31:27 and 16:31:41.
- Events carry the `pam` and `syslog` rule groups and fields such as `predecoder.program_name`, `agent.name`, `agent.ip`.

![Failed login test](screenshots/14-kali-failed-login-test.png)
![Discover events](screenshots/15-discover-lightdm-events.png)

### Day 7: Alert triage

Threat Hunting dashboard (last 24 hours, `manager.name: wazuh-server`):

| Metric | Count |
|---|---|
| Total alerts | 1,027 |
| Level 12 or above | 3 |
| Authentication failures | 3 |
| Authentication successes | 5 |

![Threat Hunting dashboard](screenshots/16-threat-hunting-dashboard.png)

**Six-step triage of rule 5502 (PAM: Login session closed):**

| Step | Question | Finding |
|---|---|---|
| 1. Time | When? | Dec 17, 2026, 16:31:41 |
| 2. Agent | Which device? | `kali`, agent 002, `192.168.56.102` |
| 3. Rule | What matched? | Rule 5502, level 3, groups `pam`, `syslog`, fired 6 times |
| 4. Log | What happened? | `lightdm` closed a login session |
| 5. Context | Expected? | Yes, it followed my own login test |
| 6. Decision | What is known / missing? | Low-severity, benign. No sign of compromise |

![Rule 5502 details](screenshots/17-rule-5502-details.png)

**Security Configuration Assessment (SCA):** Wazuh also compares systems against hardening benchmarks. These results are configuration gaps, not attacks. For example, *"Ensure ntp is configured"* **failed** on Kali against the CIS Distribution Independent Linux Benchmark v2.0.0 (mapped to CIS 2.2.1.2, PCI DSS 10.4, NIST 800-53 AU-8, ISO 27001 A.12.4.4).

![SCA NTP check](screenshots/19-sca-ntp-compliance.png)
![SCA NTP failed](screenshots/20-sca-ntp-failed.png)

#### Events recorded from my lab

| # | Event | Agent | Source | Level | Meaning |
|---|---|---|---|---|---|
| 1 | PAM: Login session closed | kali (002) | Rule 5502 | 3 | Normal activity after my test |
| 2 | lightdm login event | kali (002) | PAM / syslog | 5 | Needs context before any conclusion |
| 3 | SCA: Ensure ntp is configured (failed) | kali (002) | SCA 36058 | n/a | Hardening gap, not an attack |
| 4 | SCA: sticky-bit check (not applicable) | wazuh-server (000) | SCA scan | n/a | Check did not apply, no action |
| 5 | SCA: sudo package check timed out | wazuh-server (000) | SCA scan | n/a | Tooling issue, not a threat |

I recorded only events I actually saw rather than padding the list.

---

## Key concepts

- **Event** = recorded activity. **Alert** = a detection result. **Incident** = a security issue confirmed after investigation.
- One failed login can be a mistyped password. It needs repeated attempts, source details and context.
- A rule level shows importance, not proof of an attack. A MITRE ATT&CK mapping is context, not a verdict.
- The dashboard never replaces the original endpoint logs.
- Wazuh pipeline: **agent collects, server analyses, indexer stores, dashboard shows.**

---

## Troubleshooting log

| Issue | What I checked |
|---|---|
| VirtualBox showed "Invalid settings detected" on the Wazuh VM | Reviewed adapter attachment type and name before starting |
| ARP requests for `192.168.56.108` got no reply | Checked the Host-only adapter, VM IPs and that the Wazuh VM was running |
| Agent package download failed at ~90% | Let `wget` retry, it resumed and completed |
| SCA check timed out on the Wazuh server | Treated it as a scan limitation, noted the reason shown |

Lesson: change **one thing at a time**, starting with IP, service status, ports and time range.

---

## Knowledge check

| Question | Answer |
|---|---|
| NAT vs Host-only? | NAT reaches the internet through the host while hidden from outside. Host-only is a private host-to-VM network with no internet |
| DNS vs ARP? | DNS maps a name to an IP. ARP finds the MAC for an IPv4 address on the local network |
| Which component receives agent data? | The Wazuh server (manager) |
| Which service shows events in a web page? | The Wazuh dashboard |
| Agent communication port? | TCP 1514 (enrollment uses 1515) |
| Does *Active* prove all logs are collected? | No, only that the agent is connected |
| Does one failed login prove compromise? | No, it needs more evidence and context |

---

## Repository structure

```
.
├── README.md
├── docs/
│   └── Week1-Report.pdf        full internship report
└── screenshots/                lab evidence (20 images)
```

## Skills demonstrated

`Networking` `Packet analysis` `Wireshark` `VirtualBox` `Network isolation` `Wazuh SIEM` `Agent deployment` `Log analysis` `Alert triage` `SCA / CIS benchmarks` `Troubleshooting` `Documentation`

## Next

Week 2 builds on this lab with File Integrity Monitoring, custom detection rules and a controlled Active Response (see the separate Week 2 repository).

## Credits

Cyberster Blue Team Internship. Instructor: Mir Wali Chandio.
Lab work and report by **Akhtar Zaib**.

## Disclaimer

Educational use only. Everything was done on systems I own, inside an isolated virtual lab.

