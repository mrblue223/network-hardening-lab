# Attack 4: VLAN Hopping (DTP Exploitation)

## 🔴 The Attack

**VLAN Hopping** exploits Cisco's Dynamic Trunking Protocol (DTP) to trick a switch into forming a trunk link with an attacker's machine. Once trunked, the attacker can send tagged frames to any VLAN — bypassing VLAN segmentation entirely.

### How It Works
1. By default, Cisco switch ports run DTP in `dynamic auto` or `dynamic desirable` mode
2. Attacker sends DTP negotiation packets from their PC
3. Switch port forms a trunk link with the attacker
4. Attacker can now send 802.1Q-tagged frames to any VLAN
5. Attacker reaches the server VLAN, management VLAN — everything

### Real-World Impact
- Complete bypass of VLAN-based network segmentation
- Direct access to server and management VLANs
- Lateral movement across the entire Layer 2 network
- One of the easiest Layer 2 attacks to execute

### Tools
- `yersinia -G` → DTP → Enable Trunking
- Scapy (craft DTP frames)
- `frogger` (VLAN hopping tool)

---

## 🟢 The Defense: Switchport Nonegotiate + Static Access

Two-part fix: disable DTP negotiation and hard-set ports to access mode.

### How It Works
- **`switchport mode access`** — forces the port into access mode (cannot become a trunk)
- **`switchport nonegotiate`** — stops the port from sending or responding to DTP frames
- Combined: even if an attacker sends DTP packets, the switch ignores them completely
- **VLAN 999 BLACKHOLE** — unused ports are assigned to a dead VLAN and shut down

### IOS Configuration Applied

**SW-ACCESS1:**
```
interface range FastEthernet0/2-4
 switchport mode access
 switchport nonegotiate

! Unused ports → BLACKHOLE VLAN
interface range FastEthernet0/5-24
 switchport mode access
 switchport access vlan 999
 switchport nonegotiate
 shutdown
```

**SW-ACCESS2:**
```
interface range FastEthernet0/2-3
 switchport mode access
 switchport nonegotiate

interface range FastEthernet0/4-24
 switchport mode access
 switchport access vlan 999
 switchport nonegotiate
 shutdown
```

### Verification

```
show interfaces fa0/4 switchport
```

**Result:** Administrative Mode: static access, Negotiation of Trunking: Off. DTP is completely disabled.

![Nonegotiate Proof](../screenshots/04-switchport-nonegotiate.png)

Also verified with `show vlan brief` — all unused ports assigned to VLAN 999 (BLACKHOLE):

![VLAN Blackhole Proof](../screenshots/06-vlan-blackhole.png)

---

## 📚 References
- [Cisco VLAN Hopping Mitigation](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swvlan.html)
- MITRE ATT&CK T1599.001 — VLAN Hopping
