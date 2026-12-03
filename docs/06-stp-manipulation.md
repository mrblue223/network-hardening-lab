# Attack 6: STP Manipulation

## 🔴 The Attack

**STP (Spanning Tree Protocol) Manipulation** sends fake BPDU (Bridge Protocol Data Unit) frames to become the root bridge on the network. As root bridge, the attacker controls the network's Layer 2 topology — all traffic flows through them.

### How It Works
1. Attacker sends BPDUs with a lower bridge priority than the legitimate root bridge
2. All switches recalculate their spanning tree topology
3. Attacker's device becomes the root bridge
4. Traffic paths shift — frames now flow through the attacker
5. Attacker can intercept, modify, or drop traffic at will

### Real-World Impact
- Man-in-the-middle at the Layer 2 topology level
- Network instability during STP reconvergence (30-50 seconds of downtime)
- Repeated attacks cause constant topology changes → denial of service
- Difficult to detect without specific STP monitoring
- Affects the entire Layer 2 domain, not just one VLAN

### Tools
- `yersinia -G` → STP → Claiming Root Role
- Scapy (craft BPDU frames with low priority)
- `stp-spoof` (custom tools)

---

## 🟢 The Defense: BPDU Guard + PortFast + Root Guard

Three-layer defense that protects the STP topology from rogue devices.

### How It Works

**BPDU Guard:**
- If an access port receives a BPDU → the port is immediately **err-disabled**
- End-user ports should never send BPDUs — only switches do
- Prevents rogue switches or attacker tools from injecting BPDUs

**PortFast:**
- Access ports transition immediately to forwarding state (skips STP listening/learning)
- Prerequisite for BPDU Guard to function properly
- Also improves DHCP timing for legitimate endpoints

**Root Guard:**
- Applied on trunk ports (switch-to-switch links)
- If a superior BPDU is received → the port goes into **root-inconsistent** state
- Prevents a downstream switch from becoming root bridge
- Protects the legitimate root bridge hierarchy

### IOS Configuration Applied

**SW-ACCESS1:**
```
! BPDU Guard + PortFast on access ports
interface range FastEthernet0/2-24
 spanning-tree portfast
 spanning-tree bpduguard enable

! Root Guard on trunk uplink
interface FastEthernet0/1
 spanning-tree guard root
```

**SW-ACCESS2:**
```
interface range FastEthernet0/2-24
 spanning-tree portfast
 spanning-tree bpduguard enable

interface FastEthernet0/1
 spanning-tree guard root
```

### Verification

The VLAN brief screenshot shows the complete port assignment — access ports are locked to their VLANs with PortFast + BPDU Guard, and unused ports are in VLAN 999 BLACKHOLE (shut down).

![VLAN/Port Assignment](../screenshots/06-vlan-blackhole.png)

Additionally, the post-hardening ping test proves the network remains fully functional with all STP protections in place:

![Connectivity Proof](../screenshots/07-ping-after-hardening.png)

---

## 📚 References
- [Cisco STP Security Features](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swstp.html)
- MITRE ATT&CK T1557 — Adversary-in-the-Middle
