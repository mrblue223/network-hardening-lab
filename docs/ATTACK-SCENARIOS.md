# 🔴 Attack Scenarios — Attacker's Playbook

> What an attacker sees, does, and steals on the **vulnerable** version of this network.
> Each scenario walks through the attack chain step-by-step, then shows how the hardened version stops it.

---

## Scenario 1: Full Network Takeover from a Single Wall Jack

**Attacker position:** Plugged into any open port on SW-ACCESS1 (Fa0/4)
**Time to execute:** Under 5 minutes
**Tools needed:** Laptop running Kali Linux

### Phase 1 — Passive Reconnaissance (0:00 - 0:30)

```
┌──────────────┐                    ┌──────────────┐
│   ATTACKER   │   CDP Multicast    │  SW-ACCESS1  │
│  Fa0/4       │◄───────────────────│  (default)   │
│              │                    │              │
│  Wireshark   │  "I am SW-ACCESS1  │  CDP every   │
│  listening   │   Model: 2960-24TT │  60 seconds  │
│              │   IOS: 15.0(2)     │              │
│              │   Mgmt: 192.168.10.5"             │
└──────────────┘                    └──────────────┘
```

**What the attacker learns (for free, without sending a single packet):**
- Every switch hostname, model, and IOS version on the network
- Management IP addresses
- Native VLAN configuration
- Interface and duplex details
- Complete infrastructure map

**Command:** `sudo wireshark -i eth0 -f "ether host 01:00:0c:cc:cc:cc"`

**On the hardened network:** CDP is disabled on all access ports (`no cdp enable`). The attacker sees nothing — zero CDP frames.

---

### Phase 2 — VLAN Hopping via DTP (0:30 - 1:00)

```
┌──────────────┐    DTP Desirable    ┌──────────────┐
│   ATTACKER   │────────────────────►│  SW-ACCESS1  │
│  Fa0/4       │                    │  Fa0/4       │
│              │◄───────────────────│  (dynamic    │
│  yersinia    │   "OK, trunk up"   │   auto)      │
│              │                    │              │
│  NOW TRUNKED │   Tagged frames    │  ALL VLANs   │
│  VLAN 10,20, │◄──────────────────►│  accessible  │
│  30 access   │                    │              │
└──────────────┘                    └──────────────┘
```

**What happens:**
1. Attacker sends DTP negotiation frames using `yersinia -G`
2. Switch port Fa0/4 is in `dynamic auto` mode (Cisco default)
3. Port becomes a trunk — attacker can now tag frames to ANY VLAN
4. Attacker sends 802.1Q-tagged frames to reach:
   - **VLAN 10** (Management) → switch/router admin access
   - **VLAN 30** (Servers) → database, web server, DHCP server

**Command:** `yersinia dtp -attack 1 -interface eth0`

**On the hardened network:** `switchport nonegotiate` + `switchport mode access` = DTP frames are ignored. Port stays access mode forever.

---

### Phase 3 — ARP Poisoning / Man-in-the-Middle (1:00 - 2:00)

```
┌──────────────┐                    ┌──────────────┐
│    VICTIM    │                    │   GATEWAY    │
│    PC1       │                    │  R1-EDGE     │
│ 192.168.20.50│                    │192.168.20.1  │
└──────┬───────┘                    └──────┬───────┘
       │  "Who has 192.168.20.1?"          │
       │                                   │
       ▼                                   │
┌──────────────┐                           │
│   ATTACKER   │  Fake ARP Reply:          │
│192.168.20.100│  "192.168.20.1 is at      │
│              │   AA:BB:CC:DD:EE:FF"      │
│              │──────────────────────►     │
│  bettercap   │                           │
│              │  Fake ARP Reply:          │
│  ALL TRAFFIC │  "192.168.20.50 is at     │
│  FLOWS HERE  │   AA:BB:CC:DD:EE:FF"     │
│              │──────────────────────►    │
└──────────────┘                           │
       ▲                                   │
       │          ALL TRAFFIC              │
       └───────────────────────────────────┘
              Victim ◄► Attacker ◄► Gateway
```

**What the attacker captures:**
- HTTP credentials (login forms, cookies)
- FTP/Telnet passwords in cleartext
- DNS queries (which sites the victim visits)
- Email content (SMTP/POP3/IMAP if unencrypted)
- File transfers

**Command:** `sudo bettercap -iface eth0 -eval "net.sniff on; arp.spoof on; set arp.spoof.targets 192.168.20.50"`

**On the hardened network:** Dynamic ARP Inspection validates every ARP packet against the DHCP snooping binding table. The spoofed ARP reply has no matching binding → **dropped**.

---

### Phase 4 — DHCP Starvation + Rogue DHCP (2:00 - 3:00)

```
┌──────────────┐  DHCP Discover x1000   ┌──────────────┐
│   ATTACKER   │  (random spoofed MACs) │  DHCP-SRV    │
│              │────────────────────────►│ 192.168.30.10│
│  dhcpig      │                        │              │
│              │  Pool: 192.168.20.50   │  Pool empty! │
│              │        to .254         │  No IPs left │
│              │  = 205 fake leases     │              │
└──────┬───────┘                        └──────────────┘
       │
       │  NOW: Attacker starts rogue DHCP server
       │
       ▼
┌──────────────┐  DHCP Offer:           ┌──────────────┐
│   ATTACKER   │  Gateway: 192.168.20.100│   NEW VICTIM │
│  ROGUE DHCP  │  (attacker's IP)       │   (any PC)   │
│              │────────────────────────►│              │
│  ALL traffic │                        │  Trusts the  │
│  routes thru │◄───────────────────────│  rogue DHCP  │
│  attacker    │  "My gateway is the    │              │
│              │   attacker now"        │              │
└──────────────┘                        └──────────────┘
```

**What happens:**
1. Attacker floods DHCP Discovers with random MACs → pool exhausted
2. Legitimate users get 169.254.x.x (APIPA) — no network access (DoS)
3. Attacker starts own DHCP server with attacker's IP as the gateway
4. New devices get the attacker as their default gateway → full MITM

**Command:** `sudo pig.py eth0` then `sudo dnsmasq --dhcp-range=192.168.20.50,192.168.20.254`

**On the hardened network:** DHCP Snooping rate-limits access ports to 10 packets/sec. A flood of 1000 DHCPs triggers the rate limit → port shuts down. Rogue DHCP responses from untrusted ports are dropped.

---

### Phase 5 — MAC Flood + Passive Sniffing (3:00 - 4:00)

```
┌──────────────┐  155,000 random MACs/min  ┌──────────────┐
│   ATTACKER   │──────────────────────────►│  SW-ACCESS1  │
│              │                           │              │
│  macof       │  CAM table: 8192 entries  │  TABLE FULL  │
│              │  Attacker fills all of it │              │
│              │                           │  FAIL-OPEN   │
│              │                           │  = HUB MODE  │
└──────────────┘                           └──────┬───────┘
                                                  │
                    ALL unicast traffic            │
                    now BROADCAST to               │
                    every port                     │
                                                  │
       ┌──────────────────────────────────────────┤
       │                    │                     │
┌──────▼───────┐  ┌────────▼─────┐  ┌────────────▼──┐
│    PC1       │  │    PC2       │  │   ATTACKER    │
│  (normal)    │  │  (normal)    │  │  Wireshark    │
│              │  │              │  │  SEES ALL     │
│              │  │              │  │  TRAFFIC      │
└──────────────┘  └──────────────┘  └───────────────┘
```

**What happens:**
1. `macof` sends 155,000 frames/minute with random source MACs
2. Switch CAM table (8K-16K entries) overflows in seconds
3. Switch can no longer associate MACs to ports → broadcasts everything
4. Attacker passively captures all unicast traffic on the VLAN

**Command:** `sudo macof -i eth0`

**On the hardened network:** Port Security limits each port to 2 MAC addresses. The 3rd MAC triggers violation mode **Shutdown** → port immediately disabled.

---

### Phase 6 — STP Root Bridge Takeover (4:00 - 5:00)

```
                LEGITIMATE ROOT BRIDGE
                ┌──────────────┐
                │  SW-CORE1    │
                │  Priority:   │
                │  32768       │  ◄── Current root
                └──────┬───────┘
                       │
                ┌──────┴───────┐
                │  SW-ACCESS1  │
                └──────┬───────┘
                       │
       ATTACKER sends BPDUs with Priority: 0
                       │
                ┌──────▼───────┐
                │   ATTACKER   │
                │  Priority: 0 │  ◄── NEW root bridge!
                │              │
                │  ALL Layer 2 │
                │  traffic now │
                │  flows HERE  │
                └──────────────┘
```

**What happens:**
1. Attacker sends BPDUs with bridge priority 0 (lowest possible)
2. All switches recalculate spanning tree (30-50 second outage)
3. Attacker's device becomes root bridge
4. All traffic paths reroute through the attacker
5. Repeat = continuous network outages (DoS)

**Command:** `yersinia stp -attack 4 -interface eth0`

**On the hardened network:** BPDU Guard on access ports → any BPDU received = port immediately **err-disabled**. Root Guard on trunk ports → superior BPDU = port goes root-inconsistent. Attacker cannot influence STP.

---

## 📊 Attack Summary

| Phase | Attack | Time | Skill Level | Impact | Hardened? |
|-------|--------|------|-------------|--------|-----------|
| 1 | CDP Recon | 30 sec | None (passive) | Infrastructure mapping | ✅ Blocked |
| 2 | VLAN Hopping | 30 sec | Low | Full network access | ✅ Blocked |
| 3 | ARP Poisoning | 60 sec | Low | Credential theft (MITM) | ✅ Blocked |
| 4 | DHCP Starvation | 60 sec | Low | Denial of service + MITM | ✅ Blocked |
| 5 | MAC Flooding | 60 sec | Low | Passive eavesdropping | ✅ Blocked |
| 6 | STP Takeover | 60 sec | Medium | Topology hijack | ✅ Blocked |

**Total time for full compromise: under 5 minutes.**
**Total tools needed: a laptop running Kali Linux.**
**Total authentication required: zero.**

> Every one of these attacks succeeds on the vulnerable version and fails on the hardened version. The difference is 6 switch configurations.
