# Attack 5: CDP Reconnaissance

## 🔴 The Attack

**CDP (Cisco Discovery Protocol) Reconnaissance** passively captures CDP advertisements to map the entire network infrastructure — device models, IOS versions, IP addresses, VLAN assignments, and interface details.

### How It Works
1. CDP is enabled by default on all Cisco interfaces
2. CDP sends unencrypted, unauthenticated multicast advertisements every 60 seconds
3. Any device on the LAN can capture these frames
4. Attacker learns: hostname, model, IOS version, management IP, native VLAN, duplex settings
5. This information enables targeted exploits against specific IOS vulnerabilities

### Real-World Impact
- Complete infrastructure mapping without any active scanning
- IOS version → known CVE lookup → targeted exploitation
- Management IP disclosure → direct attack on switch/router management
- Native VLAN information → facilitates VLAN hopping
- Completely passive — generates zero alerts in IDS/IPS

### Tools
- `cdpsnarf` (passive CDP capture)
- Wireshark (filter: `cdp`)
- `yersinia -G` → CDP tab
- Any packet capture tool on a mirrored port

---

## 🟢 The Defense: Disable CDP on Access Ports

CDP should only run on infrastructure-to-infrastructure links (trunks between switches and routers), never on ports where end users or untrusted devices connect.

### How It Works
- **Disable CDP per-interface** on all access ports
- **Keep CDP enabled** on trunk ports (switch-to-switch, switch-to-router) for legitimate network management
- Attackers on access ports see zero CDP traffic

### IOS Configuration Applied

**SW-ACCESS1:**
```
interface range FastEthernet0/2-24
 no cdp enable
```

**SW-ACCESS2:**
```
interface range FastEthernet0/2-24
 no cdp enable
```

CDP remains active on Fa0/1 (trunk to SW-CORE1) for legitimate switch-to-switch communication.

### Verification

```
show cdp interface
```

**Result:** CDP only active on FastEthernet0/1 (trunk uplink) and the Gigabit interfaces. All access ports (Fa0/2-24) show no CDP activity.

![CDP Disabled Proof](../screenshots/05-cdp-disabled.png)

---

## 📚 References
- [Cisco CDP Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/cdp/configuration/15-mt/cdp-15-mt-book/nm-cdp-discover.html)
- MITRE ATT&CK T1018 — Remote System Discovery
