# 🔒 Network Hardening Lab — Layer 2 Attack & Defense

> An enterprise network built twice — once vulnerable, once hardened — to demonstrate how Layer 2 attacks compromise a business and how switch-level defenses eliminate each risk.

![Cisco](https://img.shields.io/badge/Cisco-Packet_Tracer_9.0-1BA0D7?logo=cisco)
![Layer 2](https://img.shields.io/badge/Focus-Layer_2_Security-red)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 🎯 Project Purpose

### The Problem

Most small and mid-size business networks are deployed with **default switch configurations** — no port security, no DHCP snooping, no ARP inspection, DTP enabled, CDP broadcasting on every port, and unused ports left wide open. This is the out-of-the-box state of Cisco switches, and it leaves the entire Layer 2 infrastructure exposed to well-known attacks that require **zero authentication and minimal skill** to execute.

An attacker with physical access to a single network port (or a compromised endpoint) can:
- **Starve DHCP** and deny network access to every device on the VLAN
- **Poison ARP caches** and intercept all traffic between users and the gateway (man-in-the-middle)
- **Flood the CAM table** and turn the switch into a hub, exposing all traffic on the segment
- **Negotiate a trunk** via DTP and hop into the server or management VLAN
- **Passively map** every switch, router, model, and IOS version via CDP — without sending a single packet that triggers an IDS
- **Inject BPDUs** and become the root bridge, rerouting the entire Layer 2 topology through the attacker's machine

These are not theoretical risks. They are the **first things tested in any internal penetration test**, and they succeed on the majority of networks that have not been explicitly hardened.

### The Solution

This project builds the **same enterprise network twice** in Cisco Packet Tracer:

| Version | File | State |
|---------|------|-------|
| **Vulnerable** | `vulnerable-network.pkt` | Default configs — zero Layer 2 protections |
| **Hardened** | `hardened-network.pkt` | All 6 defenses applied, verified with CLI proof |

Each defense is implemented using **real Cisco IOS commands** on real switch models (3560, 2960), not abstract diagrams or theoretical recommendations. Every fix includes a CLI screenshot proving it is active and a write-up explaining the attack it stops, the business risk it eliminates, and the exact commands used.

### Who This Is For

- **Hiring managers / interviewers** — evaluating hands-on network security skills
- **Network technicians** — looking for a hardening checklist to apply to production switches
- **Security students** — learning Layer 2 attacks and defenses with a lab they can open and inspect
- **IT auditors** — understanding what a properly hardened access layer looks like

---

## ⚠️ Risk Assessment

> **Full risk register with MITRE ATT&CK mapping, CIS benchmarks, NIST SP 800-53 controls, and compliance mapping:** [`docs/RISK-REGISTER.md`](docs/RISK-REGISTER.md)

The assessment identified **8 risks** in the vulnerable network — all stemming from default Cisco IOS configurations:

| Risk ID | Threat | Rating | MITRE | Defense |
|---------|--------|--------|-------|---------|
| R-001 | DHCP Pool Exhaustion | 🟠 **High** | — | DHCP Snooping |
| R-002 | Rogue DHCP Server | 🔴 **Critical** | — | DHCP Snooping |
| R-003 | ARP Poisoning / MITM | 🔴 **Critical** | T1557.002 | Dynamic ARP Inspection |
| R-004 | MAC Flood / Eavesdropping | 🟠 **High** | T1557 | Port Security |
| R-005 | VLAN Segmentation Bypass | 🔴 **Critical** | T1599.001 | Nonegotiate + Static Access |
| R-006 | Infrastructure Recon (CDP) | 🟡 **Medium** | T1018 | CDP Off on Access Ports |
| R-007 | STP Topology Hijack | 🔴 **Critical** | T1557 | BPDU Guard + Root Guard |
| R-008 | Unused Port Exploitation | 🟠 **High** | — | VLAN 999 BLACKHOLE |

```
BEFORE:  ████████████████████████████████████████  8 open risks (4 Critical)
AFTER:   ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  0 open risks

Risk reduction: 100% — All 8 risks remediated via switch configuration
Downtime required: 0 — All changes applied live
```

The full register includes per-risk business impact, likelihood and severity ratings, CIS Cisco IOS Benchmark control IDs, NIST SP 800-53 mappings, and remediation verification with CLI proof links.

### 📄 GRC Assessment Reports (PDF)

Two professional assessment reports document the full lifecycle — finding the risks and verifying the fixes:

| Report | Description |
|--------|-------------|
| [**Initial Security Assessment**](reports/L2-SA-2026-001_Initial_Security_Assessment.pdf) | 14-page report: executive summary, 8 detailed findings, attack chain analysis, compliance gaps (0/13 controls passing), prioritized recommendations |
| [**Remediation Validation Report**](reports/L2-RV-2026-001_Remediation_Validation_Report.pdf) | 10-page report: before/after metrics, per-finding verification with CLI evidence, connectivity testing, compliance status (13/13 passing), residual risk analysis |

### 📋 Reusable Hardening Checklist

> **[Cisco Catalyst Switch — Layer 2 Hardening Checklist](docs/HARDENING-CHECKLIST.md)** — Print-ready, one-page reference with IOS commands, CIS control IDs, NIST mappings, and verification commands for each defense. Includes a copy-paste config template for access ports, trunk ports, and unused ports.

---

## 📋 What We Built

This lab contains **two versions** of the same enterprise network:

| Version | File | Description |
|---------|------|-------------|
| **Vulnerable** | `vulnerable-network.pkt` | Default Cisco configs — all 8 risks in the register above are OPEN |
| **Hardened** | `hardened-network.pkt` | All 6 defenses applied — every risk mitigated with CLI proof |

The side-by-side comparison shows exactly what changes between a network that would fail a security audit and one that passes — using **real Cisco IOS commands** you can inspect on the switches themselves.

All device configurations are available in the [`configs/`](configs/) folder for both versions:
- [`configs/vulnerable/`](configs/vulnerable/) — default state with no protections
- [`configs/hardened/`](configs/hardened/) — all 6 defenses applied with inline comments

---

## 🏗️ Network Topology

### Vulnerable Network — Default Configuration (No Protections)

The starting state: VLAN segmentation is in place, but every switch is running default security settings. No port security, no DHCP snooping, no ARP inspection, DTP active, CDP broadcasting, unused ports wide open.

![Vulnerable Network Topology](screenshots/topology-vulnerable.png)

### Hardened Network — All 6 Defenses Applied

The same topology after hardening. Each annotation shows the specific defense applied to that device. The attacker on Fa0/4 is now contained by port security, DAI, DHCP snooping, DTP disabled, and CDP off.

![Hardened Network Topology](screenshots/topology-hardened.png)

---

## 🔴 Attacker's Perspective — What Happens on the Vulnerable Network

An attacker with **nothing but a laptop running Kali Linux** plugged into a single open port can fully compromise this network in under 5 minutes. No credentials needed. No exploits. Just default switch configurations.

> Full attack chain walkthrough with ASCII diagrams: [`docs/ATTACK-SCENARIOS.md`](docs/ATTACK-SCENARIOS.md)

### Attack Chain Summary

```
 PHASE 1 (0:30)          PHASE 2 (1:00)          PHASE 3 (2:00)
 ┌─────────────┐         ┌─────────────┐         ┌──────────────┐
 │ CDP Recon   │────────►│ VLAN Hop    │────────►│ ARP Poison   │
 │ (passive)   │         │ via DTP     │         │ (MITM)       │
 │             │         │             │         │              │
 │ Learn every │         │ Access ALL  │         │ Intercept    │
 │ switch, IOS │         │ VLANs       │         │ all traffic  │
 │ version, IP │         │ (mgmt+srv)  │         │ steal creds  │
 └─────────────┘         └─────────────┘         └──────────────┘

 PHASE 4 (3:00)          PHASE 5 (4:00)          PHASE 6 (5:00)
 ┌─────────────┐         ┌─────────────┐         ┌──────────────┐
 │ DHCP Starve │────────►│ MAC Flood   │────────►│ STP Takeover │
 │ + Rogue DHCP│         │ (CAM overflow│         │ (Root Bridge)│
 │             │         │             │         │              │
 │ DoS + force │         │ Switch = hub│         │ Control L2   │
 │ traffic thru│         │ sniff all   │         │ topology     │
 │ attacker    │         │ unicast     │         │              │
 └─────────────┘         └─────────────┘         └──────────────┘
```

| Phase | Attack | Time | Skill Level | Impact | After Hardening |
|-------|--------|------|-------------|--------|-----------------|
| 1 | CDP Recon | 30 sec | None (passive) | Full infrastructure map | ✅ Blocked — CDP off on access ports |
| 2 | VLAN Hopping | 30 sec | Low | Access to all VLANs | ✅ Blocked — `nonegotiate` + static access |
| 3 | ARP Poisoning | 60 sec | Low | Credential theft (MITM) | ✅ Blocked — DAI validates ARP |
| 4 | DHCP Starvation | 60 sec | Low | Denial of service | ✅ Blocked — Snooping rate limit |
| 5 | MAC Flooding | 60 sec | Low | Passive eavesdropping | ✅ Blocked — Port security (max 2 MACs) |
| 6 | STP Takeover | 60 sec | Medium | Topology hijack | ✅ Blocked — BPDU Guard + Root Guard |

**All 6 attacks succeed on the vulnerable version. All 6 fail on the hardened version. The difference is switch configuration.**

---

### IP Addressing

| VLAN | Name | Subnet | Gateway |
|------|------|--------|---------|
| 10 | Management | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Users | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Servers | 192.168.30.0/24 | 192.168.30.1 |
| 999 | BLACKHOLE | — | — |

### Devices

| Device | Model | Role |
|--------|-------|------|
| R1-EDGE | Cisco 2911 | Inter-VLAN routing (router-on-a-stick) |
| SW-CORE1 | Cisco 3560-24PS | L3 core / distribution switch |
| SW-ACCESS1 | Cisco 2960-24TT | Access layer — User VLAN 20 |
| SW-ACCESS2 | Cisco 2960-24TT | Access layer — Server VLAN 30 |
| DHCP-SRV | Server-PT | DHCP + DNS (192.168.30.10) |
| WEB-SRV | Server-PT | Web server (192.168.30.20) |
| PC1–PC3 | PC-PT | User endpoints (DHCP clients) |

---

## ⚔️ Attacks & Defenses

Each attack has a dedicated write-up in the [`docs/`](docs/) folder with the vulnerability, real-world impact, exact IOS fix, and verification proof.

| # | Attack | Defense | Proof |
|---|--------|---------|-------|
| 1 | [DHCP Starvation](docs/01-dhcp-starvation.md) | DHCP Snooping | [Screenshot](screenshots/01-dhcp-snooping.png) |
| 2 | [ARP Spoofing / MITM](docs/02-arp-spoofing.md) | Dynamic ARP Inspection (DAI) | [Screenshot](screenshots/02-dai-arp-inspection.png) |
| 3 | [MAC Flooding](docs/03-mac-flooding.md) | Port Security (sticky MAC) | [Screenshot](screenshots/03-port-security.png) |
| 4 | [VLAN Hopping (DTP)](docs/04-vlan-hopping.md) | Switchport Nonegotiate | [Screenshot](screenshots/04-switchport-nonegotiate.png) |
| 5 | [CDP Reconnaissance](docs/05-cdp-recon.md) | CDP Disabled on Access Ports | [Screenshot](screenshots/05-cdp-disabled.png) |
| 6 | [STP Manipulation](docs/06-stp-manipulation.md) | BPDU Guard + Root Guard | [Screenshot](screenshots/06-vlan-blackhole.png) |

**Post-hardening connectivity test:** [Ping proof](screenshots/07-ping-after-hardening.png) — all defenses active, network fully functional.

---

## 📸 Evidence — CLI Proof of Each Defense

All screenshots taken from **SW-ACCESS1** in the hardened version. A hiring manager can verify every claim without opening Packet Tracer.

---

### Defense 1: DHCP Snooping — `show ip dhcp snooping`

DHCP Snooping enabled on VLAN 20. Trunk port (Fa0/1) trusted. Access ports untrusted with 10 pps rate limit — a DHCP starvation flood gets throttled and the attacker's port shuts down.

![DHCP Snooping](screenshots/01-dhcp-snooping.png)

---

### Defense 2: Dynamic ARP Inspection — `show ip arp inspection vlan 20`

DAI enabled and active on VLAN 20. Every ARP packet on access ports is validated against the DHCP snooping binding table. Spoofed ARP replies are dropped and logged — ARP poisoning / MITM is blocked.

![DAI](screenshots/02-dai-arp-inspection.png)

---

### Defense 3: Port Security — `show port-security interface fa0/4`

Port Security enabled with max 2 MAC addresses per port, sticky MAC learning, and violation mode set to **Shutdown**. If an attacker floods fake MACs (CAM table overflow), the port is immediately disabled.

![Port Security](screenshots/03-port-security.png)

---

### Defense 4: DTP Disabled — `show interfaces fa0/4 switchport`

Administrative Mode: **static access**. Negotiation of Trunking: **Off**. The port will never respond to DTP negotiation frames — VLAN hopping via trunk negotiation is impossible.

![Nonegotiate](screenshots/04-switchport-nonegotiate.png)

---

### Defense 5: CDP Disabled on Access Ports — `show cdp interface`

CDP only active on Fa0/1 (trunk uplink to core switch). All access ports (Fa0/2-24) have CDP disabled — an attacker plugged into a user port sees zero infrastructure information. No hostnames, no IOS versions, no management IPs.

![CDP Disabled](screenshots/05-cdp-disabled.png)

---

### Defense 6: VLAN 999 BLACKHOLE + BPDU Guard — `show vlan brief`

All unused ports (Fa0/5-24) assigned to VLAN 999 (BLACKHOLE) and administratively shut down. Active ports have BPDU Guard + PortFast — any rogue switch or STP attack tool triggers an immediate port shutdown. Root Guard on trunk uplinks prevents topology hijacking.

![VLAN Blackhole](screenshots/06-vlan-blackhole.png)

---

### ✅ Post-Hardening Connectivity Test — `ping 192.168.30.20`

After all 6 defenses are applied, PC1 (VLAN 20, 192.168.20.x) successfully pings WEB-SRV (VLAN 30, 192.168.30.20) — 3/4 replies. The network is **fully functional** with all hardening active. Security did not break connectivity.

![Ping Proof](screenshots/07-ping-after-hardening.png)

---

## 🛠️ How to Use

### Requirements
- [Cisco Packet Tracer 9.0+](https://www.netacad.com/cisco-packet-tracer) (free with Cisco NetAcad account)

### Steps
1. Clone this repo
2. Open `vulnerable-network.pkt` — inspect the topology, notice zero security
3. Open `hardened-network.pkt` — click any switch → CLI → run the verification commands
4. Read the [`docs/`](docs/) folder for attack explanations and defense rationale

---

## 📂 Repository Structure

```
network-hardening-lab/
├── README.md
├── LICENSE
├── vulnerable-network.pkt        ← Open this first
├── hardened-network.pkt           ← Then compare
├── reports/
│   ├── L2-SA-2026-001_Initial_Security_Assessment.pdf    ← GRC findings report
│   └── L2-RV-2026-001_Remediation_Validation_Report.pdf  ← Validation report
├── docs/
│   ├── RISK-REGISTER.md           ← GRC risk register with compliance mapping
│   ├── ATTACK-SCENARIOS.md        ← Full attack chain walkthrough
│   ├── HARDENING-CHECKLIST.md     ← Reusable one-page hardening checklist
│   ├── 01-dhcp-starvation.md      ← Individual attack & defense write-ups
│   ├── 02-arp-spoofing.md
│   ├── 03-mac-flooding.md
│   ├── 04-vlan-hopping.md
│   ├── 05-cdp-recon.md
│   └── 06-stp-manipulation.md
├── configs/
│   ├── vulnerable/                ← Default configs (no security)
│   │   ├── R1-EDGE.txt
│   │   ├── SW-CORE1.txt
│   │   ├── SW-ACCESS1.txt
│   │   └── SW-ACCESS2.txt
│   └── hardened/                  ← Hardened configs (all 6 defenses)
│       ├── R1-EDGE.txt
│       ├── SW-CORE1.txt
│       ├── SW-ACCESS1.txt
│       └── SW-ACCESS2.txt
└── screenshots/
    ├── topology-vulnerable.png    ← Network diagrams
    ├── topology-hardened.png
    ├── 01-dhcp-snooping.png       ← CLI proof screenshots
    ├── 02-dai-arp-inspection.png
    ├── 03-port-security.png
    ├── 04-switchport-nonegotiate.png
    ├── 05-cdp-disabled.png
    ├── 06-vlan-blackhole.png
    └── 07-ping-after-hardening.png
```

---

## 🛡️ Defense-in-Depth Roadmap (Phase 2)

This lab covers the **Layer 2 data plane** — the most common and most exploitable gap in SMB networks. A production deployment would layer additional controls on top. These are the next defenses to implement, with IOS commands ready to apply:

### Management Plane Hardening

The vulnerable configs use **Telnet** (cleartext) and **HTTP** for switch management. An attacker who captures management traffic (via any of the MITM attacks above) gets admin credentials in plaintext.

```
! SSH-only management access
hostname SW-ACCESS1
ip domain-name lab.local
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exec-timeout 5 0
username admin privilege 15 secret <strong-password>

! Disable insecure management protocols
no ip http server
no ip http secure-server
service password-encryption
enable secret <strong-password>

! Login brute-force protection
login block-for 120 attempts 3 within 60

! Legal banner (CIS requirement)
banner motd ^
*****************************************
*  AUTHORIZED ACCESS ONLY               *
*  All activity is monitored and logged  *
*****************************************
^
```

**Maps to:** CIS IOS 1.1.x (Management Plane) · NIST IA-2, AC-17

### 802.1X Port-Based Authentication (NAC)

Port Security limits **how many** devices connect. 802.1X controls **who** connects — requiring identity verification before the port even activates. This is the industry standard for zero-trust network access.

```
! Enable AAA for 802.1X
aaa new-model
aaa authentication dot1x default group radius
dot1x system-auth-control

! RADIUS server
radius-server host 192.168.30.10 key <shared-secret>

! Access port with 802.1X
interface fa0/4
 authentication port-control auto
 dot1x pae authenticator
 authentication violation restrict
```

**Maps to:** CIS IOS 2.5.x · NIST IA-2, AC-3 · MITRE T1557 (prevention)

### Storm Control

A broadcast storm (from a loop or MAC flood) can saturate a VLAN and bring down all hosts. Storm control rate-limits broadcast/multicast/unicast traffic per port.

```
interface range fa0/2-4
 storm-control broadcast level 20
 storm-control multicast level 20
 storm-control action shutdown
```

**Maps to:** CIS IOS 2.1.4 · NIST SC-5 (DoS Protection)

### IP Source Guard

DAI validates ARP packets. IP Source Guard goes further — it validates **all IP traffic** against the DHCP Snooping binding table, blocking spoofed source IPs at the port level.

```
interface range fa0/2-4
 ip verify source
```

**Maps to:** NIST SC-7, AC-4 · Requires DHCP Snooping enabled

### Logging & Monitoring

Prevention without detection is incomplete. These commands send security events to a central syslog server for SIEM integration.

```
! Syslog to central server
logging host 192.168.30.20
logging trap informational
logging source-interface vlan 10

! SNMP traps for security events
snmp-server community <string> RO
snmp-server enable traps port-security
snmp-server enable traps snmp linkdown linkup
snmp-server host 192.168.30.20 version 2c <string>

! Auto-recover err-disabled ports (with delay)
errdisable recovery cause psecure-violation
errdisable recovery cause bpduguard
errdisable recovery interval 300
```

**Maps to:** NIST SI-4 (System Monitoring), AU-3 · CIS IOS 3.x (Logging)

### Private VLANs (Micro-Segmentation)

Standard VLANs allow all hosts within the same VLAN to communicate freely. Private VLANs restrict host-to-host traffic within a VLAN — a server in VLAN 30 can reach the gateway but not other servers, limiting lateral movement after compromise.

```
vlan 301
 private-vlan isolated
vlan 30
 private-vlan primary
 private-vlan association 301
```

**Maps to:** NIST AC-4, SC-7 · MITRE T1557 (lateral movement prevention)

> **Why these aren't in the lab yet:** Some features have limited Packet Tracer support (802.1X, Private VLANs). Others (syslog, SNMP) need a receiving server to demonstrate fully. The 6 defenses implemented in this lab cover the **most critical and most commonly tested** Layer 2 controls — the ones that stop the attack chain before any of these Phase 2 controls are needed.

---

## 🎯 Skills Demonstrated

- **Risk assessment** — identifying Layer 2 threats and mapping them to business impact
- **GRC reporting** — professional PDF assessment reports with executive summaries, compliance mapping, and remediation validation
- **Compliance frameworks** — CIS Cisco IOS 15 Benchmark, NIST SP 800-53, MITRE ATT&CK mapping
- **VLAN segmentation** — inter-VLAN routing with 802.1Q router-on-a-stick architecture
- **DHCP infrastructure** — server configuration, relay (`ip helper-address`), and snooping
- **Switch hardening** — 6 Cisco IOS security features configured via CLI (not GUI)
- **Defense validation** — CLI verification commands proving each control is active
- **Security documentation** — risk register, attack scenarios, hardening checklist, before/after methodology
- **Network architecture** — topology design with management, user, and server VLAN separation

---

## 📜 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**mrblue223** — Cybersecurity student working toward PNPT certification, building hands-on labs to demonstrate real security skills.
