# Attack 1: DHCP Starvation

## 🔴 The Attack

**DHCP Starvation** floods the network with fake DHCP Discover messages, each using a spoofed MAC address. The DHCP server's address pool gets exhausted — no legitimate client can get an IP.

### How It Works
1. Attacker runs a tool like `yersinia` or `dhcpig`
2. Thousands of DHCP Discover packets flood the network with random source MACs
3. DHCP server assigns IPs to each fake request until the pool is empty
4. Real users get no IP → network denial of service
5. Attacker can then set up a **rogue DHCP server** to redirect traffic (MITM)

### Real-World Impact
- Complete denial of service for new devices joining the network
- If combined with a rogue DHCP server: man-in-the-middle attack
- Affects every device that relies on DHCP (most endpoints)

### Tools
- `yersinia -G` (GUI mode → DHCP → DHCP Starvation)
- `dhcpig` (Python)
- Scapy (custom scripts)

---

## 🟢 The Defense: DHCP Snooping

DHCP Snooping builds a binding table of legitimate DHCP leases and blocks DHCP traffic from untrusted ports.

### How It Works
- **Trusted ports** (uplinks/trunks) can send DHCP server responses
- **Untrusted ports** (access ports) can only send DHCP client requests
- Rate limiting caps how many DHCP packets per second an access port can send
- If a port exceeds the limit → it gets shut down

### IOS Configuration Applied

**SW-ACCESS1:**
```
ip dhcp snooping
ip dhcp snooping vlan 20
interface FastEthernet0/1
 ip dhcp snooping trust
interface range FastEthernet0/2-4
 ip dhcp snooping limit rate 10
```

**SW-CORE1:**
```
ip dhcp snooping
ip dhcp snooping vlan 20,30
interface GigabitEthernet0/1
 ip dhcp snooping trust
interface range FastEthernet0/1-2
 ip dhcp snooping trust
```

### Verification

```
show ip dhcp snooping
```

**Result:** DHCP snooping enabled on VLAN 20, Fa0/1 trusted (trunk), access ports untrusted with 10 pps rate limit.

![DHCP Snooping Proof](../screenshots/01-dhcp-snooping.png)

---

## 📚 References
- [Cisco DHCP Snooping Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swdhcp82.html)
- PNPT / TCM Security — Network Security Module
