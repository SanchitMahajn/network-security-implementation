# Network Security Implementation

A secure, repeatable **network module** that connects IoT monitoring equipment in every Canadian province and territory back to its provincial office, and from there to head office in Ottawa. One standard kit per site, hardened against the common layer-2 and wireless attacks, priced at **$3,470 per module**.

Group project, Network Risk & Security (Group 7) at Mohawk College. **97%, the highest grade in the class.**

![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![IPsec](https://img.shields.io/badge/IPsec%20VPN-0A66C2?style=flat-square)
![RADIUS](https://img.shields.io/badge/RADIUS%20AAA-555?style=flat-square)

📄 **Full report:** [Network Security Implementation Project.pdf](Network%20Security%20Implementation%20Project.pdf)

---

## The brief

- Each module must connect **24 wired + 24 wireless** devices.
- Device traffic is mostly **FTP / HTTP**; remote control over **Telnet / SSH / HTTP**.
- Every module reports to its provincial office; every provincial office reports to **Ottawa**.
- Must stay affordable as it scales to 13 provinces and territories.

## Topology

```mermaid
flowchart TB
    OTT[["🏛️ Head office · Ottawa"]]

    subgraph PROV["Provincial office (×13)"]
        R1[Router R1]
        WLC[Wireless LAN Controller]
        RAD[(RADIUS server)]
    end

    subgraph MOD["Module (repeated per site)"]
        FW[ASA firewall<br/>zone-based]
        RT[Router]
        S1[Switch 1<br/>24 wired]
        S2[Switch 2]
        AP((Access point<br/>24 wireless))
    end

    OTT <== "IPsec site-to-site VPN<br/>AES-256" ==> R1
    R1 --- WLC
    R1 --- RAD
    R1 <== "IPsec" ==> FW
    FW --- RT --- S1 & S2
    S2 --- AP
    AP -. "managed by" .- WLC
    AP -. "authenticates via" .- RAD
```

## IP addressing

Each office gets its own `/26` (62 usable hosts), numbered so the third octet identifies the province:

| Province / territory | LAN range | WAN |
|---|---|---|
| Alberta | 192.168.1.1 – .62 | 1.1.1.1 |
| British Columbia | 192.168.2.1 – .62 | 2.2.2.2 |
| Manitoba | 192.168.3.1 – .62 | 3.3.3.3 |
| New Brunswick | 192.168.4.1 – .62 | 4.4.4.4 |
| Newfoundland and Labrador | 192.168.5.1 – .62 | 5.5.5.5 |
| Northwest Territories | 192.168.6.1 – .62 | 6.6.6.6 |
| Nova Scotia | 192.168.7.1 – .62 | 7.7.7.7 |
| Nunavut | 192.168.8.1 – .62 | 8.8.8.8 |
| Ontario | 192.168.9.1 – .62 | 9.9.9.9 |
| Prince Edward Island | 192.168.10.1 – .62 | 10.10.10.10 |
| Quebec | 192.168.11.1 – .62 | 11.11.11.11 |
| Saskatchewan | 192.168.12.1 – .62 | 12.12.12.12 |
| Yukon | 192.168.13.1 – .62 | 13.13.13.13 |

Subnet mask `255.255.255.192` everywhere. Within each office: `.1–.3` router interfaces, `.4–.5` switches, `.6` WLC, `.9` RADIUS, `.10–.62` access points. The per-device interface tables are in the report.

## Defence in depth

```mermaid
flowchart LR
    subgraph L2["Layer 2"]
        a1[Port security +<br/>MAC binding]
        a2[DHCP snooping]
        a3[Static ARP /<br/>isolation]
        a4[PortFast +<br/>BPDU Guard]
        a5[VLAN tagging,<br/>unused trunks off]
    end
    subgraph L3["Layer 3 / perimeter"]
        b1[Zone-based<br/>firewall · ASA]
        b2[ACLs]
        b3[IPsec VPN<br/>AES-256 + HMAC-MD5]
    end
    subgraph AAA["Access & management"]
        c1[RADIUS AAA]
        c2[IOS login<br/>enhancements]
        c3[Least privilege]
        c4[Logging]
    end
    subgraph WL["Wireless"]
        d1[WPA2 min,<br/>WPA3 preferred]
        d2[Staff / guest<br/>split]
        d3[Non-default SSIDs]
    end
    L2 --> L3 --> AAA --> WL
```

| Threat | Mitigation |
|---|---|
| ARP poisoning | Static ARP entries, switch security, segmentation |
| STP manipulation | PortFast with BPDU Guard on access ports |
| MAC flooding / spoofing | Port security with sticky / assigned MACs |
| DHCP spoofing | DHCP snooping, trusted uplinks only |
| VLAN hopping | Explicit VLAN tagging, unused trunk ports disabled |
| Login brute-force / DoS | Cisco IOS login enhancements (block-for, delays) |
| Data in transit | IPsec with AES-256 site-to-site; OpenVPN for remote users |
| Unwanted protocols / egress | ACLs and zone-based firewall policy |
| Rogue wireless / piggybacking | WPA2/WPA3, separate guest network, secured APs, WLC per province |
| Physical tampering | Restricted access to equipment |

## Why RADIUS over TACACS+

TACACS+ would have tied the network to Cisco hardware. RADIUS:

- works with a far wider range of vendors and IoT devices,
- records authentication and authorisation events,
- protects credentials in transit,
- with warning-and-above logging enabled, gives an audit trail per site.

## Cost

About **$3,470 of hardware per module**, cheap enough to roll the same kit out to every province. The line-item breakdown is in the report.
