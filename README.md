# 🔒 Network Hardening Lab — Layer 2 Attack & Defense

> A Cisco Packet Tracer lab demonstrating 6 common Layer 2 attacks and the switch-level defenses that stop them. Built as a portfolio project for network security roles.

![Cisco](https://img.shields.io/badge/Cisco-Packet_Tracer_9.0-1BA0D7?logo=cisco)
![Layer 2](https://img.shields.io/badge/Focus-Layer_2_Security-red)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📋 Overview

This lab contains **two versions** of the same enterprise network:

| Version | File | Description |
|---------|------|-------------|
| **Vulnerable** | `vulnerable-network.pkt` | No Layer 2 protections — wide open to common attacks |
| **Hardened** | `hardened-network.pkt` | All 6 defenses applied — with CLI proof screenshots |

The goal: show side-by-side how a network goes from exploitable to secure using **real Cisco IOS commands** — not theory, not slides, actual switch configurations you can inspect.

---

## 🏗️ Network Topology

```
                    ┌─────────────────┐
                    │    R1-EDGE      │
                    │  Cisco 2911     │
                    │  Router-on-Stick│
                    └───────┬─────────┘
                            │ Gig0/0 (802.1Q Trunks)
                            │  .10 → VLAN 10 (Mgmt)
                            │  .20 → VLAN 20 (Users)
                            │  .30 → VLAN 30 (Servers)
                    ┌───────┴─────────┐
                    │   SW-CORE1      │
                    │  Cisco 3560     │
                    │  L3 Core Switch │
                    ├────────┬────────┤
                    │        │        │
              Fa0/1 │        │ Fa0/2  │
          ┌─────────┴──┐  ┌──┴────────┐
          │ SW-ACCESS1  │  │ SW-ACCESS2│
          │ Cisco 2960  │  │ Cisco 2960│
          │ VLAN 20     │  │ VLAN 30   │
          ├─────────────┤  ├───────────┤
          │ Fa0/2: PC1  │  │ Fa0/2:DHCP│
          │ Fa0/3: PC2  │  │ Fa0/3:WEB │
          │ Fa0/4: PC3  │  │           │
          │ Fa0/5-24: ⛔│  │ Fa0/4-24:⛔│
          └─────────────┘  └───────────┘
```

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

## 📸 Evidence Screenshots

All screenshots taken from the **hardened** version CLI to prove each defense is active:

| File | Command | What It Proves |
|------|---------|----------------|
| `01-dhcp-snooping.png` | `show ip dhcp snooping` | Snooping enabled on VLAN 20, trunk trusted, access ports rate-limited |
| `02-dai-arp-inspection.png` | `show ip arp inspection vlan 20` | DAI enabled and active on VLAN 20 |
| `03-port-security.png` | `show port-security interface fa0/4` | Port security enabled, max 2 MACs, violation shutdown |
| `04-switchport-nonegotiate.png` | `show interfaces fa0/4 switchport` | Negotiation of Trunking: Off — DTP disabled |
| `05-cdp-disabled.png` | `show cdp interface` | CDP only on Fa0/1 (trunk) — disabled on all access ports |
| `06-vlan-blackhole.png` | `show vlan brief` | VLAN 999 BLACKHOLE — unused ports Fa0/5-24 assigned and shut down |
| `07-ping-after-hardening.png` | `ping 192.168.30.20` | 3/4 replies — network works through all hardening |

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
├── docs/
│   ├── 01-dhcp-starvation.md      ← Attack & defense write-ups
│   ├── 02-arp-spoofing.md
│   ├── 03-mac-flooding.md
│   ├── 04-vlan-hopping.md
│   ├── 05-cdp-recon.md
│   └── 06-stp-manipulation.md
├── screenshots/
│   ├── 01-dhcp-snooping.png       ← CLI proof screenshots
│   ├── 02-dai-arp-inspection.png
│   ├── 03-port-security.png
│   ├── 04-switchport-nonegotiate.png
│   ├── 05-cdp-disabled.png
│   ├── 06-vlan-blackhole.png
│   └── 07-ping-after-hardening.png
└── configs/                       ← (Optional) exported configs
    ├── vulnerable/
    └── hardened/
```

---

## 🎯 Skills Demonstrated

- VLAN segmentation and inter-VLAN routing (802.1Q / router-on-a-stick)
- DHCP relay configuration (`ip helper-address`)
- Layer 2 threat identification and mitigation
- Cisco IOS switch hardening (real CLI, not GUI)
- Network documentation and professional reporting
- Before/after security comparison methodology

---

## 📜 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**mrblue223** — Cybersecurity student working toward PNPT certification, building hands-on labs to demonstrate real security skills.
