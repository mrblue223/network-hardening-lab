# Attack 2: ARP Spoofing / Man-in-the-Middle

## 🔴 The Attack

**ARP Spoofing** (ARP Poisoning) sends fake ARP replies to associate the attacker's MAC address with the gateway's IP. All traffic from the victim flows through the attacker — a classic man-in-the-middle (MITM).

### How It Works
1. Attacker sends gratuitous ARP replies: "192.168.20.1 is at AA:BB:CC:DD:EE:FF" (attacker's MAC)
2. Victim's ARP cache updates — now thinks the attacker IS the gateway
3. All victim traffic routes through the attacker's machine
4. Attacker can sniff credentials, modify packets, or drop traffic

### Real-World Impact
- Credential theft (HTTP, FTP, Telnet, SMTP passwords in cleartext)
- Session hijacking
- DNS spoofing (redirect users to phishing sites)
- Complete traffic interception on the local subnet

### Tools
- `arpspoof` (dsniff suite)
- `ettercap -T -M arp`
- `bettercap`
- Scapy (custom ARP packets)

---

## 🟢 The Defense: Dynamic ARP Inspection (DAI)

DAI validates ARP packets against the DHCP snooping binding table. If an ARP reply doesn't match a known IP-to-MAC binding, the switch drops it.

### How It Works
- Requires DHCP Snooping to be enabled first (builds the binding table)
- **Trusted ports** (trunks) pass ARP without inspection
- **Untrusted ports** (access) have every ARP packet checked against the binding table
- Spoofed ARP = dropped + logged

### IOS Configuration Applied

**SW-ACCESS1:**
```
ip arp inspection vlan 20
interface FastEthernet0/1
 ip arp inspection trust
```

**SW-CORE1:**
```
ip arp inspection vlan 20,30
interface GigabitEthernet0/1
 ip arp inspection trust
interface range FastEthernet0/1-2
 ip arp inspection trust
```

### Verification

```
show ip arp inspection vlan 20
```

**Result:** DAI enabled and active on VLAN 20. ACL logging set to Deny — spoofed ARP packets are dropped.

![DAI Proof](../screenshots/02-dai-arp-inspection.png)

---

## 📚 References
- [Cisco DAI Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swdynarp.html)
- MITRE ATT&CK T1557.002 — ARP Cache Poisoning
