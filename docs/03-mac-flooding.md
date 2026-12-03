# Attack 3: MAC Flooding (CAM Table Overflow)

## 🔴 The Attack

**MAC Flooding** overwhelms a switch's CAM (Content Addressable Memory) table with thousands of fake MAC addresses. When the table is full, the switch can't learn new MACs and falls back to **hub mode** — broadcasting all frames to all ports.

### How It Works
1. Attacker sends thousands of Ethernet frames with random source MACs
2. Switch CAM table fills up (typical limit: 8,000–16,000 entries)
3. Switch can no longer associate MACs to ports
4. All unicast traffic is flooded to every port on the VLAN
5. Attacker now sees all traffic on the VLAN — passive sniffing

### Real-World Impact
- Passive eavesdropping on all VLAN traffic
- Credential capture without ARP spoofing
- Network performance degradation (every frame is broadcast)
- Precursor to more advanced MITM attacks

### Tools
- `macof` (dsniff suite) — floods ~155,000 random MAC entries per minute
- Scapy (custom MAC flood scripts)
- `yersinia`

---

## 🟢 The Defense: Port Security (Sticky MAC)

Port Security limits the number of MAC addresses learned on a port. Sticky MAC learning remembers the first MACs seen and locks the port to those addresses.

### How It Works
- **Maximum MACs** — set to 2 (the legitimate device + 1 spare)
- **Sticky learning** — dynamically learns the first MAC and saves it to running config
- **Violation mode: Shutdown** — if a third MAC appears, the port is disabled
- Requires manual `shutdown` / `no shutdown` to re-enable (admin intervention)

### IOS Configuration Applied

**SW-ACCESS1:**
```
interface range FastEthernet0/2-4
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

**SW-ACCESS2:**
```
interface range FastEthernet0/2-3
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

### Verification

```
show port-security interface fa0/4
```

**Result:** Port Security enabled, max 2 MAC addresses, violation mode Shutdown, 0 security violations.

![Port Security Proof](../screenshots/03-port-security.png)

---

## 📚 References
- [Cisco Port Security Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swtrafc.html)
- MITRE ATT&CK T1557 — Adversary-in-the-Middle
