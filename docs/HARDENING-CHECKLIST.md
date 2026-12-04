# Cisco Catalyst Switch — Layer 2 Hardening Checklist

> **Reusable one-page checklist** — Print this and apply it to any Cisco IOS access/distribution switch deployment.  
> Based on **CIS Cisco IOS 15 Benchmark v4.1.1** and **NIST SP 800-53 Rev. 5**.

| # | Defense | IOS Commands | CIS Control | NIST | Verify With |
|---|---------|-------------|-------------|------|-------------|
| 1 | **DHCP Snooping** | `ip dhcp snooping`<br>`ip dhcp snooping vlan <ids>`<br>`ip dhcp snooping information option` (on L3)<br>Trunk: `ip dhcp snooping trust`<br>Access: `ip dhcp snooping limit rate 10` | 2.1.1 | SC-7, SC-5 | `show ip dhcp snooping` |
| 2 | **Dynamic ARP Inspection** | `ip arp inspection vlan <ids>`<br>Trunk: `ip arp inspection trust`<br>_(Requires DHCP Snooping enabled first)_ | 2.1.2 | SC-7, SI-4 | `show ip arp inspection vlan <id>` |
| 3 | **Port Security** | `switchport port-security`<br>`switchport port-security maximum 2`<br>`switchport port-security mac-address sticky`<br>`switchport port-security violation shutdown` | 2.1.3 | AC-4, SC-7 | `show port-security interface <if>` |
| 4 | **Static Access Mode / Disable DTP** | `switchport mode access`<br>`switchport nonegotiate` | 2.2.1, 2.2.2 | AC-4, SC-7 | `show interfaces <if> switchport` |
| 5 | **Disable CDP on Access Ports** | `no cdp enable` _(per access interface)_<br>Keep CDP on trunk uplinks | 2.3.1 | SC-7, AC-4 | `show cdp interface` |
| 6 | **BPDU Guard + PortFast** | Access: `spanning-tree portfast`<br>`spanning-tree bpduguard enable`<br>Trunk: `spanning-tree guard root` | 2.4.1 | SC-7, SC-5, SI-4 | `show spanning-tree interface <if> detail` |
| 7 | **Unused Port Shutdown** | `switchport access vlan 999`<br>`shutdown`<br>_(Create VLAN 999 named BLACKHOLE first)_ | 2.2.3 | PE-4, AC-4 | `show vlan brief` |

---

## Quick-Apply Template (Access Port Range)

```
! === Create BLACKHOLE VLAN ===
vlan 999
 name BLACKHOLE

! === Access Port Hardening (e.g., Fa0/2-4) ===
interface range fa0/2-4
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 ip dhcp snooping limit rate 10
 no cdp enable
 spanning-tree portfast
 spanning-tree bpduguard enable

! === Trunk Port (e.g., Fa0/1) ===
interface fa0/1
 switchport mode trunk
 switchport nonegotiate
 ip dhcp snooping trust
 ip arp inspection trust
 spanning-tree guard root

! === Unused Ports (e.g., Fa0/5-24) ===
interface range fa0/5-24
 switchport mode access
 switchport access vlan 999
 shutdown

! === Global ===
ip dhcp snooping
ip dhcp snooping vlan 20,30
ip arp inspection vlan 20,30
```

---

## Post-Hardening Verification

| Check | Command | Expected Output |
|-------|---------|-----------------|
| DHCP Snooping active | `show ip dhcp snooping` | Enabled, VLANs listed |
| DAI active | `show ip arp inspection vlan 20` | Active, logging Deny |
| Port Security on | `show port-security` | SecureUp on each access port |
| DTP off | `show interfaces fa0/4 switchport` | Negotiation: Off |
| CDP disabled | `show cdp interface` | Only trunk port listed |
| BPDU Guard on | `show spanning-tree summary` | PortFast BPDU Guard enabled |
| Unused ports dead | `show vlan brief` | VLAN 999 has unused ports |
| Connectivity works | `ping <cross-vlan target>` | Replies received |

---

*Checklist version 1.0 — December 2026 — CIS IOS 15 Benchmark v4.1.1*
