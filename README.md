# Fortinet Device Management with FortiManager

A multi-site firewall lab in GNS3. One FortiManager manages three FortiGates (HQ, Branch 1 and Branch 2) from a single place: device onboarding, an ADOM, and per-site policy packages pushed to each firewall.

Team project for the Fortinet Cyber Security track (DEPI / NTI), built over four weeks.
Full write-up with screenshots: [project document (PDF)](Fortinet%20Centralized%20Device%20Management%20_%20project%20document.pdf).

## Topology

```
                     Cloud / WAN (192.168.254.0/24, DHCP)
             ┌──────────────────┼──────────────────┐
     FortiGate HQ         FortiGate Branch 1   FortiGate Branch 2
     WAN .135             WAN .133             WAN .134
     LAN 10.10.10.1/24    LAN 10.20.20.1/24    LAN 10.30.30.1/24
         │
     FortiManager 10.10.10.10  (GUI published through a VIP on HQ)
```

| Appliance | Version |
| --- | --- |
| FortiManager | 7.2.10 |
| FortiGate HQ / Branch 1 / Branch 2 | 7.0.9 |

## What we built

1. **Topology and addressing:** imported the appliances into GNS3, set WAN (DHCP) and LAN interfaces on each site.
2. **Firewall policies on each FortiGate:** LAN → WAN for Internet access, plus WAN → LAN so FortiManager can reach the branches. On HQ, a **VIP** publishes the FortiManager GUI to the WAN side.
3. **Reachability checks before onboarding:** branches → HQ and FortiManager, HQ → branch public IPs, and FortiManager → every FortiGate.
4. **ADOM:** created a dedicated administrative domain to group the three firewalls.
5. **Device onboarding:** added and authorized HQ, Branch 1 and Branch 2 in Device Manager (FGFM).
6. **Central policy:** one policy package per site (`HQ-Package`, `Branch1-Package`, `Branch2-Package`), built in FortiManager and installed on each FortiGate.

## Problems we hit

- **Version compatibility:** the FortiManager ADOM version has to match the FortiOS version of the managed FortiGates, or onboarding and policy install fail.
- **Connectivity:** FortiManager could not register the branches until WAN → LAN policies and the VIP were in place. We verified each path with ping before onboarding.

## Skills practiced

FortiGate policy and VIP configuration · FortiManager ADOMs, Device Manager and policy packages · FGFM management protocol · network troubleshooting in GNS3.

## Team

Nourseen Tarek, Rodina Hesham, Lamess Mamdoh, Hazem Wagdy, Abdullah Waleed, Mohamed Omar. Instructor: Eng. Hamada Hegazy.
