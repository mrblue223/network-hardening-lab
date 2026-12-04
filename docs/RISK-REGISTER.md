# Risk Register — Layer 2 Security Assessment

**Assessment Date:** December 2026
**Scope:** Layer 2 switch infrastructure — SW-CORE1, SW-ACCESS1, SW-ACCESS2
**Methodology:** Manual configuration review against CIS Cisco IOS Benchmark + NIST SP 800-53 (SC-7, AC-4, SI-4)
**Assessor:** mrblue223
**Classification:** Internal Use Only

---

## Executive Summary

A Layer 2 security assessment was conducted against the enterprise switch infrastructure. The assessment identified **8 risks** stemming from default Cisco IOS configurations with no hardening applied. Of these:

- **4 Critical** — direct path to data breach or full network compromise
- **3 High** — denial of service or unauthorized network access
- **1 Medium** — information disclosure enabling further attack chain

All 8 risks are exploitable by an attacker with **physical access to a single network port**, requiring **no credentials** and **minimal technical skill**. The estimated time to full network compromise is **under 5 minutes** using freely available tools.

**Recommendation:** Immediate remediation of all Critical and High findings. See [Remediation Status](#remediation-status) for applied fixes.

---

## Risk Scoring Methodology

### Likelihood Scale

| Rating | Definition |
|--------|------------|
| **Very High** | Exploitable with zero skill; passive or single-command attack; default state enables it |
| **High** | Exploitable with basic tools (Kali Linux default toolset); no authentication required |
| **Medium** | Requires specific knowledge or multi-step attack; tools less commonly known |
| **Low** | Requires advanced skills, insider knowledge, or physical access to restricted areas |

### Impact Scale

| Rating | Definition |
|--------|------------|
| **Critical** | Full network compromise, mass credential theft, unauthorized access to all VLANs/systems |
| **High** | Denial of service affecting all users, unauthorized access to a single VLAN, data exposure |
| **Medium** | Information disclosure that enables further attacks but does not directly compromise data |
| **Low** | Minor information disclosure with limited operational impact |

### Risk Rating Matrix

| | Low Impact | Medium Impact | High Impact | Critical Impact |
|---|---|---|---|---|
| **Very High Likelihood** | Medium | High | **Critical** | **Critical** |
| **High Likelihood** | Low | Medium | High | **Critical** |
| **Medium Likelihood** | Low | Medium | Medium | High |
| **Low Likelihood** | Low | Low | Medium | Medium |

---

## Risk Register

### R-001: DHCP Pool Exhaustion

| Field | Detail |
|-------|--------|
| **Risk ID** | R-001 |
| **Category** | Availability |
| **Threat** | DHCP Starvation Attack |
| **Threat Actor** | Internal attacker, compromised endpoint, rogue device |
| **Attack Vector** | Flood DHCP Discover messages with spoofed MAC addresses to exhaust the DHCP pool |
| **Affected Assets** | DHCP-SRV (192.168.30.10), all DHCP clients on VLAN 20 |
| **Business Impact** | New devices cannot obtain IP addresses. Employee onboarding fails. Guest/visitor access denied. Help desk tickets surge. |
| **Likelihood** | **High** — single tool (`dhcpig`), no authentication, executes in seconds |
| **Impact** | **High** — denial of service for all new connections |
| **Risk Rating** | **HIGH** |
| **MITRE ATT&CK** | — |
| **CIS Control** | CIS Cisco IOS 2.1.1 — Enable DHCP Snooping |
| **NIST SP 800-53** | SC-7 (Boundary Protection), SC-5 (Denial of Service Protection) |
| **Remediation** | Enable DHCP Snooping on VLANs 20, 30. Set trunk ports as trusted. Rate-limit access ports to 10 pps. |
| **Status** | ✅ **REMEDIATED** — See [Defense 1](../README.md#defense-1-dhcp-snooping--show-ip-dhcp-snooping) |

---

### R-002: Rogue DHCP Server Deployment

| Field | Detail |
|-------|--------|
| **Risk ID** | R-002 |
| **Category** | Confidentiality, Integrity |
| **Threat** | Rogue DHCP Server (follows R-001) |
| **Threat Actor** | Internal attacker |
| **Attack Vector** | After exhausting legitimate DHCP, attacker starts rogue DHCP server advertising attacker-controlled gateway |
| **Affected Assets** | All endpoints on VLAN 20, potentially VLAN 30 |
| **Business Impact** | All new device traffic routes through attacker. Full man-in-the-middle. Credential theft. DNS hijacking redirects users to phishing sites. Customer data exposure triggers breach notification requirements. |
| **Likelihood** | **High** — natural follow-up to R-001; `dnsmasq` one-liner |
| **Impact** | **Critical** — full traffic interception, credential theft, potential data breach |
| **Risk Rating** | **CRITICAL** |
| **MITRE ATT&CK** | — |
| **CIS Control** | CIS Cisco IOS 2.1.1 — Enable DHCP Snooping |
| **NIST SP 800-53** | SC-7, AC-4 (Information Flow Enforcement) |
| **Remediation** | DHCP Snooping blocks DHCP server responses from untrusted (access) ports. Only trusted trunk ports can relay server responses. |
| **Status** | ✅ **REMEDIATED** — See [Defense 1](../README.md#defense-1-dhcp-snooping--show-ip-dhcp-snooping) |

---

### R-003: ARP Cache Poisoning / Man-in-the-Middle

| Field | Detail |
|-------|--------|
| **Risk ID** | R-003 |
| **Category** | Confidentiality, Integrity |
| **Threat** | ARP Spoofing / ARP Poisoning |
| **Threat Actor** | Internal attacker, compromised endpoint |
| **Attack Vector** | Send gratuitous ARP replies associating attacker's MAC with the gateway IP. Victim's ARP cache updates — all traffic flows through attacker. |
| **Affected Assets** | All endpoints on the same VLAN, default gateway |
| **Business Impact** | Real-time credential theft (HTTP, FTP, Telnet, SMTP). Session hijacking. Data modification in transit. Financial transaction manipulation. Regulatory violations (PCI-DSS, HIPAA, PIPEDA). |
| **Likelihood** | **High** — `bettercap` and `ettercap` are point-and-click tools included in Kali |
| **Impact** | **Critical** — silent credential theft with no user-visible indicators |
| **Risk Rating** | **CRITICAL** |
| **MITRE ATT&CK** | T1557.002 — ARP Cache Poisoning |
| **CIS Control** | CIS Cisco IOS 2.1.2 — Enable Dynamic ARP Inspection |
| **NIST SP 800-53** | SC-7, SI-4 (Information System Monitoring) |
| **Remediation** | Enable Dynamic ARP Inspection (DAI) on VLANs 20, 30. DAI validates ARP packets against DHCP snooping binding table. Spoofed ARP replies with no valid binding are dropped. |
| **Status** | ✅ **REMEDIATED** — See [Defense 2](../README.md#defense-2-dynamic-arp-inspection--show-ip-arp-inspection-vlan-20) |

---

### R-004: CAM Table Overflow / Network Eavesdropping

| Field | Detail |
|-------|--------|
| **Risk ID** | R-004 |
| **Category** | Confidentiality |
| **Threat** | MAC Flooding (CAM Table Overflow) |
| **Threat Actor** | Internal attacker |
| **Attack Vector** | Flood switch with frames using random source MACs. CAM table (8K-16K entries) fills. Switch fails open to hub mode — all unicast traffic broadcast to all ports. |
| **Affected Assets** | All endpoints on the VLAN, switch forwarding plane |
| **Business Impact** | Passive eavesdropping on all VLAN traffic. Credential capture without active MITM (harder to detect). Network performance degradation. Potential regulatory finding if sensitive data is captured. |
| **Likelihood** | **High** — `macof` generates 155,000 frames/min; CAM overflow in seconds |
| **Impact** | **High** — passive credential capture + performance degradation |
| **Risk Rating** | **HIGH** |
| **MITRE ATT&CK** | T1557 — Adversary-in-the-Middle |
| **CIS Control** | CIS Cisco IOS 2.1.3 — Configure Port Security |
| **NIST SP 800-53** | AC-4, SC-7 |
| **Remediation** | Enable Port Security with maximum 2 MAC addresses per port. Use sticky MAC learning. Set violation mode to Shutdown. |
| **Status** | ✅ **REMEDIATED** — See [Defense 3](../README.md#defense-3-port-security--show-port-security-interface-fa04) |

---

### R-005: VLAN Segmentation Bypass

| Field | Detail |
|-------|--------|
| **Risk ID** | R-005 |
| **Category** | Confidentiality, Integrity, Availability |
| **Threat** | VLAN Hopping via DTP Negotiation |
| **Threat Actor** | Internal attacker |
| **Attack Vector** | Send DTP (Dynamic Trunking Protocol) frames to negotiate a trunk link with the switch. Once trunked, send 802.1Q-tagged frames to any VLAN. |
| **Affected Assets** | ALL VLANs — Management (10), Users (20), Servers (30) |
| **Business Impact** | Complete bypass of network segmentation. Direct access to server VLAN (databases, DHCP, web servers). Access to management VLAN (switch/router admin interfaces). Renders all VLAN-based access controls ineffective. Audit failure on network segmentation controls. |
| **Likelihood** | **High** — DTP is enabled by default on all Cisco switch ports (`dynamic auto`) |
| **Impact** | **Critical** — total network segmentation failure |
| **Risk Rating** | **CRITICAL** |
| **MITRE ATT&CK** | T1599.001 — VLAN Hopping |
| **CIS Control** | CIS Cisco IOS 2.2.1 — Set Access Mode, 2.2.2 — Disable DTP |
| **NIST SP 800-53** | AC-4 (Information Flow Enforcement), SC-7 |
| **Remediation** | Set all access ports to `switchport mode access` + `switchport nonegotiate`. Assign unused ports to VLAN 999 (BLACKHOLE) and administratively shut them down. |
| **Status** | ✅ **REMEDIATED** — See [Defense 4](../README.md#defense-4-dtp-disabled--show-interfaces-fa04-switchport) |

---

### R-006: Infrastructure Information Disclosure

| Field | Detail |
|-------|--------|
| **Risk ID** | R-006 |
| **Category** | Confidentiality |
| **Threat** | CDP (Cisco Discovery Protocol) Passive Reconnaissance |
| **Threat Actor** | Internal attacker, any device on the LAN |
| **Attack Vector** | Passively capture CDP multicast advertisements. CDP broadcasts device hostname, model, IOS version, management IP, native VLAN, and interface details every 60 seconds — unencrypted, unauthenticated. |
| **Affected Assets** | All Cisco devices with CDP enabled (all, by default) |
| **Business Impact** | Complete infrastructure mapping with zero detection risk. IOS version disclosure enables targeted CVE exploitation. Management IP disclosure enables direct attacks on network device admin interfaces. Facilitates planning of all other attacks in this register. |
| **Likelihood** | **Very High** — completely passive; requires only Wireshark or `cdpsnarf`; generates zero IDS alerts |
| **Impact** | **Medium** — information disclosure (no direct compromise, but enables all other attacks) |
| **Risk Rating** | **HIGH** |
| **MITRE ATT&CK** | T1018 — Remote System Discovery |
| **CIS Control** | CIS Cisco IOS 2.3.1 — Disable CDP on Access Ports |
| **NIST SP 800-53** | SC-7, AC-4 |
| **Remediation** | Disable CDP on all access ports (`no cdp enable`). Keep CDP enabled only on trunk ports for legitimate switch-to-switch/router communication. |
| **Status** | ✅ **REMEDIATED** — See [Defense 5](../README.md#defense-5-cdp-disabled-on-access-ports--show-cdp-interface) |

---

### R-007: Spanning Tree Topology Hijack

| Field | Detail |
|-------|--------|
| **Risk ID** | R-007 |
| **Category** | Availability, Confidentiality |
| **Threat** | STP Root Bridge Takeover |
| **Threat Actor** | Internal attacker with BPDU crafting capability |
| **Attack Vector** | Inject BPDUs with a lower bridge priority than the legitimate root bridge. All switches recalculate STP topology. Attacker becomes root bridge — all Layer 2 traffic reroutes through attacker. |
| **Affected Assets** | Entire Layer 2 domain (all switches, all VLANs) |
| **Business Impact** | 30-50 second network outage during each STP reconvergence. Man-in-the-middle at the infrastructure level. Repeated attacks cause continuous network instability (DoS). Difficult to detect without specific STP monitoring. |
| **Likelihood** | **Medium** — requires BPDU crafting knowledge (`yersinia stp -attack 4`) |
| **Impact** | **Critical** — infrastructure-level MITM + denial of service |
| **Risk Rating** | **CRITICAL** |
| **MITRE ATT&CK** | T1557 — Adversary-in-the-Middle |
| **CIS Control** | CIS Cisco IOS 2.4.1 — Enable BPDU Guard |
| **NIST SP 800-53** | SC-7, SC-5, SI-4 |
| **Remediation** | Enable BPDU Guard + PortFast on all access ports. Enable Root Guard on trunk uplinks. Access ports receiving BPDUs are immediately err-disabled. |
| **Status** | ✅ **REMEDIATED** — See [Defense 6](../README.md#defense-6-vlan-999-blackhole--bpdu-guard--show-vlan-brief) |

---

### R-008: Unauthorized Physical Network Access

| Field | Detail |
|-------|--------|
| **Risk ID** | R-008 |
| **Category** | Confidentiality, Integrity, Availability |
| **Threat** | Unused Port Exploitation |
| **Threat Actor** | Unauthorized individual, visitor, contractor, cleaning staff |
| **Attack Vector** | Plug into any unused wall jack (office, conference room, lobby, hallway). Port is active on VLAN 1 (default) with no restrictions — instant network access. |
| **Affected Assets** | All unused switch ports (Fa0/5-24 on SW-ACCESS1, Fa0/4-24 on SW-ACCESS2) |
| **Business Impact** | Unauthorized network access from any unused port. Launching point for all other attacks in this register. Physical security gap — an unlocked wall jack is an unlocked door to the network. Insurance and compliance implications (failure to secure physical network access). |
| **Likelihood** | **Very High** — physical ports exist in offices, conference rooms, lobbies; no tools needed |
| **Impact** | **High** — full network access as launching point for all other attacks |
| **Risk Rating** | **HIGH** |
| **MITRE ATT&CK** | — |
| **CIS Control** | CIS Cisco IOS 2.2.3 — Assign Unused Ports to Unused VLAN |
| **NIST SP 800-53** | PE-4 (Access Control for Transmission Medium), AC-4 |
| **Remediation** | Assign all unused ports to VLAN 999 (BLACKHOLE) and administratively shut them down. No traffic can enter or leave these ports. |
| **Status** | ✅ **REMEDIATED** — See [Defense 6](../README.md#defense-6-vlan-999-blackhole--bpdu-guard--show-vlan-brief) |

---

## Risk Summary Dashboard

### Before Remediation (Vulnerable Network)

| Rating | Count | Risk IDs |
|--------|-------|----------|
| 🔴 **Critical** | 4 | R-002, R-003, R-005, R-007 |
| 🟠 **High** | 3 | R-001, R-004, R-008 |
| 🟡 **Medium** | 1 | R-006 |
| 🟢 **Low** | 0 | — |
| **Total Open Risks** | **8** | |

### After Remediation (Hardened Network)

| Rating | Count | Risk IDs |
|--------|-------|----------|
| 🔴 Critical | 0 | — |
| 🟠 High | 0 | — |
| 🟡 Medium | 0 | — |
| 🟢 **Remediated** | **8** | R-001 through R-008 |
| **Total Open Risks** | **0** | |

### Risk Reduction

```
BEFORE:  ████████████████████████████████████████  8 open risks (4 Critical)
AFTER:   ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  0 open risks

Risk reduction: 100%
Critical risks eliminated: 4/4
Time to remediate: < 1 hour (switch configuration only)
Network downtime required: 0 (all changes applied live)
```

---

## Compliance Mapping

| Framework | Control | Finding | Status |
|-----------|---------|---------|--------|
| **CIS Cisco IOS 15** | 2.1.1 — DHCP Snooping | Not configured | ✅ Fixed |
| **CIS Cisco IOS 15** | 2.1.2 — Dynamic ARP Inspection | Not configured | ✅ Fixed |
| **CIS Cisco IOS 15** | 2.1.3 — Port Security | Not configured | ✅ Fixed |
| **CIS Cisco IOS 15** | 2.2.1 — Set Access Mode | Ports in dynamic auto | ✅ Fixed |
| **CIS Cisco IOS 15** | 2.2.2 — Disable DTP | DTP active (default) | ✅ Fixed |
| **CIS Cisco IOS 15** | 2.2.3 — Unused VLAN for Unused Ports | Ports on VLAN 1, active | ✅ Fixed |
| **CIS Cisco IOS 15** | 2.3.1 — Disable CDP on Access Ports | CDP on all ports (default) | ✅ Fixed |
| **CIS Cisco IOS 15** | 2.4.1 — Enable BPDU Guard | Not configured | ✅ Fixed |
| **NIST SP 800-53** | AC-4 — Information Flow Enforcement | VLAN hopping possible | ✅ Fixed |
| **NIST SP 800-53** | SC-5 — DoS Protection | DHCP/STP attacks possible | ✅ Fixed |
| **NIST SP 800-53** | SC-7 — Boundary Protection | Layer 2 boundaries not enforced | ✅ Fixed |
| **NIST SP 800-53** | SI-4 — System Monitoring | No L2 anomaly detection | ✅ Fixed |
| **NIST SP 800-53** | PE-4 — Transmission Medium Access | Unused ports active | ✅ Fixed |

---

## Remediation Status

All 8 risks were remediated through switch configuration changes. No hardware changes, firmware upgrades, or network downtime were required.

| Risk ID | Finding | Defense Applied | Verification | Evidence |
|---------|---------|-----------------|--------------|----------|
| R-001 | No DHCP Snooping | DHCP Snooping + rate limiting | `show ip dhcp snooping` | [Screenshot](../screenshots/01-dhcp-snooping.png) |
| R-002 | No rogue DHCP protection | DHCP Snooping (untrusted ports) | `show ip dhcp snooping` | [Screenshot](../screenshots/01-dhcp-snooping.png) |
| R-003 | No ARP validation | Dynamic ARP Inspection | `show ip arp inspection vlan 20` | [Screenshot](../screenshots/02-dai-arp-inspection.png) |
| R-004 | No MAC limits | Port Security (max 2, sticky, shutdown) | `show port-security interface fa0/4` | [Screenshot](../screenshots/03-port-security.png) |
| R-005 | DTP enabled | `switchport nonegotiate` + static access | `show interfaces fa0/4 switchport` | [Screenshot](../screenshots/04-switchport-nonegotiate.png) |
| R-006 | CDP on all ports | `no cdp enable` on access ports | `show cdp interface` | [Screenshot](../screenshots/05-cdp-disabled.png) |
| R-007 | No STP protection | BPDU Guard + PortFast + Root Guard | `show vlan brief` | [Screenshot](../screenshots/06-vlan-blackhole.png) |
| R-008 | Unused ports active on VLAN 1 | VLAN 999 BLACKHOLE + shutdown | `show vlan brief` | [Screenshot](../screenshots/06-vlan-blackhole.png) |

**Post-remediation connectivity verification:** [Ping test](../screenshots/07-ping-after-hardening.png) — all defenses active, network fully operational.

---

## Appendix A: Tools Referenced

| Tool | Purpose | Platform |
|------|---------|----------|
| `yersinia` | DTP, DHCP, STP, CDP attacks | Kali Linux |
| `bettercap` | ARP spoofing, MITM, network sniffing | Kali Linux |
| `ettercap` | ARP poisoning, traffic capture | Kali Linux |
| `macof` | MAC flooding (CAM table overflow) | Kali Linux (dsniff) |
| `dhcpig` / `pig.py` | DHCP starvation | Kali Linux |
| `cdpsnarf` | Passive CDP capture | Kali Linux |
| Wireshark | Packet capture and protocol analysis | Cross-platform |
| `dnsmasq` | Rogue DHCP server | Linux |

## Appendix B: Configuration Files

Full device configurations for both network versions are available in the repository:

- **Vulnerable (pre-remediation):** [`configs/vulnerable/`](../configs/vulnerable/)
- **Hardened (post-remediation):** [`configs/hardened/`](../configs/hardened/)
