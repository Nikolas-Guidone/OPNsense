# OPNsense

## Current Interfaces

- WAN
- LAN
- Isolated Sandbox
- Attack
- Traffic Generator

## Current VM's / LXC's running

- Pihole (WAN)
- NPM (WAN)
- Jellyfin (WAN)
- Traffic Generator 1 (Traffic Gen)
- Traffic Generator 2 (Traffic Gen)
- LAN Scan (WAN)
- OPNsense
- Sandbox (Isolated)
- Kali Attack Box (Attack)
- Metasploitable Target (Attack)


# Homelab Network Segmentation & Security Lab (Proxmox + OPNsense)

A self-hosted virtual lab built on Proxmox, using OPNsense to segment production services, an isolated pentesting range, a malware analysis sandbox, and a traffic-generation environment for tuning intrusion detection — all without putting any real household traffic through the firewall.

## Table of Contents
- [Overview](#overview)
- [Hardware](#hardware)
- [Architecture](#architecture)
- [Network Segments](#network-segments)
- [Firewall Rule Design Philosophy](#firewall-rule-design-philosophy)
- [Intrusion Detection / Prevention (Suricata)](#intrusion-detection--prevention-suricata)
- [Offensive Security Range](#offensive-security-range)
- [Isolated Malware Analysis Sandbox](#isolated-malware-analysis-sandbox)
- [Traffic Generation for Baseline Tuning](#traffic-generation-for-baseline-tuning)
- [Real-Network Auditing](#real-network-auditing)
- [Challenges & Lessons Learned](#challenges--lessons-learned)
- [Skills Demonstrated](#skills-demonstrated)
- [Roadmap](#roadmap)

## Overview

This lab exists to practice network segmentation, firewall rule design, and detection engineering in a way that can't accidentally impact a live household network. The guiding principle from day one: **OPNsense is a tool sitting in Proxmox, not a device in the path of real traffic, until I deliberately decide otherwise.**

The router's gateway has never been repointed at OPNsense. Every isolated segment below is a virtual construct that OPNsense routes and firewalls on its own — real devices (phones, laptops, IoT, etc.) never touch it.

## Hardware

| Component | Spec |
|---|---|
| Hypervisor | Proxmox VE |
| CPU | AMD Ryzen 5 5500 |
| GPU | Nvidia GTX 1060 6GB (passed through to a media server LXC) |
| RAM | 16GB |
| Storage | 512GB NVMe, `local-lvm` |
| DHCP | `dnsmasq`, one scope per VLAN |

## Architecture

```mermaid
flowchart TB
    Internet((Internet))
    Router[Home Router<br/>192.168.1.1]
    Internet --> Router

    subgraph RealLAN["vmbr0 — Real Home LAN (192.168.1.0/24)"]
        direction LR
        ProxHost[Proxmox Host<br/>mgmt IP]
        Jellyfin[Jellyfin LXC]
        HA[Home Assistant]
        NmapBox[nmap Scanning LXC]
        WAN[OPNsense WAN<br/>DHCP client only]
    end
    Router --- RealLAN

    subgraph OPN["OPNsense VM"]
        direction TB
        LANif[LAN — vmbr1<br/>192.168.20.0/24]
        OPT1if[OPT1 — vmbr2<br/>10.30.0.0/24]
        OPT2if[OPT2 — vmbr3<br/>10.40.0.0/24]
        OPT3if[OPT3 — vmbr4<br/>10.50.0.0/24]
    end
    WAN -.NAT out via WAN.-> OPN

    LANif --- LabVMs[General lab VMs]
    OPT1if --- Sandbox[Malware Sandbox<br/>no egress, no SSH]
    OPT2if --- Attack[Kali + Metasploitable<br/>pentest range]
    OPT3if --- TrafficGen[traffic-gen LXCs<br/>baseline noise for Suricata]
```

*Rendered directly by GitHub's native Mermaid support — no image export needed.*

## Network Segments

| Bridge | OPNsense Role | Subnet | Physical NIC | Internet Egress | Home LAN Access | Purpose |
|---|---|---|---|---|---|---|
| `vmbr0` | WAN (DHCP client) | 192.168.1.0/24 | ✅ Yes | N/A (this *is* the real network) | N/A | Real home LAN. Proxmox mgmt, Jellyfin, Home Assistant, nmap auditing box |
| `vmbr1` | LAN | 192.168.20.0/24 | ❌ No | ✅ Filtered (DNS/HTTP/HTTPS only) | ❌ Blocked | General-purpose lab VMs |
| `vmbr2` | OPT1 | 10.30.0.0/24 | ❌ No | ❌ Blocked entirely | ❌ Blocked | Isolated malware analysis sandbox |
| `vmbr3` | OPT2 | 10.40.0.0/24 | ❌ No | ✅ Allowed (for updates) | ❌ Blocked | Offensive security / pentest range |
| `vmbr4` | OPT3 | 10.50.0.0/24 | ❌ No | ✅ Allowed | ❌ Blocked | Synthetic traffic generation for IDS/IPS tuning |

### Why real services live on `vmbr0` instead of behind OPNsense

Jellyfin, Home Assistant, and the nmap auditing LXC are intentionally **not** behind OPNsense. They need direct, flat-network reachability to real household devices (smart TVs, HA integrations, every host on the /24 for scanning). Putting them behind OPNsense would mean routing real-device traffic through a firewall that was never meant to carry it. Instead, they sit on `vmbr0` as ordinary DHCP clients — identical in network posture to a phone or laptop.

## Firewall Rule Design Philosophy

A few principles applied consistently across every OPT interface:

- **Default deny, explicit allow.** Every isolated segment starts from "block everything" and only opens what's needed (e.g., DNS/HTTP/HTTPS for the general lab LAN; nothing at all for the sandbox).
- **Block RFC1918 + bogon ranges on segments that shouldn't reach other lab VLANs.** This is what actually prevents a compromised host on one VLAN (say, the pentest range) from pivoting into another (the sandbox, or worse, the real LAN) — without it, inter-VLAN routing is only prevented by omission, not by an active rule.
- **Rule order matters — first match wins.** OPNsense evaluates top-down. A block rule placed above an allow rule silently swallows traffic that should have passed, with no error shown anywhere.
- **Explicit gateway-allow exceptions.** Blanket RFC1918 blocks will also catch the segment's own OPNsense gateway IP (e.g., `10.40.0.1` falls inside `10.0.0.0/8`). Each isolated segment needed an explicit "allow to gateway" rule placed above the RFC1918 block.
- **Temporary rules get tracked and removed.** Bootstrapping a new isolated VM (e.g., initial `apt` package installs) sometimes needs a broader temporary allow. These are documented as temporary and torn down once setup is complete — least privilege as an ongoing discipline, not a one-time setup step.

## Intrusion Detection / Prevention (Suricata)

Deployed via OPNsense's built-in Suricata integration rather than a separate VM — it sits inline on traffic natively.

**Rollout, staged deliberately rather than flipped on all at once:**

1. **Enable in IDS mode only** (alert, no blocking) across WAN/LAN/OPT interfaces, with promiscuous mode on and syslog alerting enabled.
2. **Load rulesets scoped to the actual environment** rather than every available category — Emerging Threats Open (ET Open), Abuse.ch SSL Blacklist, Abuse.ch Feodo Tracker (botnet C2), plus PT Research Attack Detection specifically on the sandbox/pentest segments. Enabling irrelevant rule categories (e.g., ICS/SCADA rules with zero industrial equipment on the network) only costs CPU cycles and adds noise without adding signal.
3. **Run IDS-only for a tuning window** (several days to weeks) to surface false positives — media server P2P-pattern rules, local DNS resolver noise, NFS traffic between the hypervisor and the NAS — and suppress them per-source rather than disabling the rule wholesale.
4. **Transition to IPS (inline blocking) only after the alert stream is clean.** Interface policy set to "Security" for WAN/LAN and "Max-detect" on the sandbox segment, where verbosity is a feature rather than noise.

An important nuance validated during setup: **in IDS mode, nothing is ever blocked, regardless of ruleset breadth.** Suricata inspects a copy of traffic; attacks against the pentest range succeed identically whether 50 or 50,000 rules are loaded. Blocking only becomes possible after the explicit move to IPS mode, and only for rules with a drop/reject action — which is exactly why the pentest range is useful for validating whether specific signatures actually fire, not just whether traffic is blocked.

## Offensive Security Range

- **Kali Linux 2026.1** (`10.40.0.114`) and **Metasploitable 2** (`10.40.0.181`) on the isolated `vmbr3` / OPT2 segment.
- Metasploitable intentionally has no QEMU guest agent — a hard requirement to keep the guest agent disabled, consistent with the "purposely vulnerable, don't touch it" nature of the target.
- Verified isolation with a simple three-point ping test: reach the OPNsense gateway ✅, reach the real home gateway ❌ (blocked by the RFC1918 rule), reach the public internet ✅ (for package updates). This same three-point check is reused across every new isolated segment as a fast sanity test.

## Isolated Malware Analysis Sandbox

- Ubuntu Server 24.04 LXC on `vmbr2` / OPT1 (10.30.0.0/24), fully isolated: no internet egress, no home LAN reachability, no SSH — console access only, by design.
- Firewall ruleset: explicit blocks for the home network, the general lab LAN, all IPv6, and all internet egress.
- Tooling: ClamAV for signature-based scanning, with test detection validated via the official EICAR-style `clamav-testfiles` package (intentionally-flagged files, not malware itself).
- Planned next step: air-gapped access via a dedicated jump box with hardware-backed MFA (YubiKey), rather than exposing the sandbox directly.

## Traffic Generation for Baseline Tuning

An IDS tuned against zero traffic teaches nothing — false positives only become informative when there's a realistic "normal" baseline to compare against. `vmbr4` / OPT3 (10.50.0.0/24) hosts two purpose-built LXCs:

- `traffic-gen-01` (10.50.0.20): scripted curl/DNS/ICMP loops on cron, generating steady benign traffic.
- `traffic-gen-02` (10.50.0.21): planned for SSH/FTP traffic patterns.

Same rule pattern as the pentest range (RFC1918 + bogon block, explicit gateway allow, internet allowed) so this segment's traffic can never leak into any other lab VLAN or the real network — it exists purely to give Suricata something realistic to alert (or not alert) on.

## Real-Network Auditing

A dedicated nmap LXC on `vmbr0` audits the actual home `/24` from a normal-client vantage point — since OPNsense never routes real traffic, scanning the real network has to happen from a box that's actually on it, not from behind the firewall. Kept deliberately single-purpose (nmap only, console-managed, nothing else installed) to minimize blast radius given it has flat, unrestricted visibility into every device on the real LAN.

## Challenges & Lessons Learned

- **OPNsense's interface-level "Block private networks" / "Block bogon networks" checkboxes silently drop traffic before any custom firewall rule is even evaluated.** Easy to forget these exist when troubleshooting rules that "should" be working.
- **Subnet mask typos are invisible until DHCP breaks.** An OPT interface set to `/32` instead of `/24` looked correct at a glance but broke the entire DHCP scope for that segment.
- **LXCs inherit the Proxmox host's DNS resolver unless explicitly overridden** (`pct set <id> -nameserver <ip>`) — otherwise containers on an isolated VLAN quietly bypass the segment's intended DNS path.
- **Outbound NAT is automatic and easy to take for granted.** OPNsense auto-creates outbound NAT per interface, rewriting source IPs so isolated VLANs reach the internet through WAN.
- **Rule order bugs look identical to rule *logic* bugs.** More than once, a correctly-written rule failed simply because a broader block rule above it caught the traffic first.

## Skills Demonstrated

`Network segmentation & VLAN design` · `Firewall rule design (default-deny, least privilege)` · `NAT & routing fundamentals` · `IDS/IPS deployment & tuning (Suricata)` · `Virtualization (Proxmox)` · `Linux system administration (Debian/Ubuntu LXCs)` · `Offensive security lab construction` · `Malware analysis sandboxing methodology` · `Systematic network troubleshooting`

## Roadmap

- [ ] Transition Suricata from IDS to IPS mode once the alert baseline is clean
- [ ] Build `traffic-gen-02` for SSH/FTP baseline traffic
- [ ] Air-gapped jump box (YubiKey MFA) for sandbox access
- [ ] Deliberately route 1–2 real test devices through OPNsense to validate real-world firewall behavior, without touching the rest of the household network
- [ ] Central logging/alerting (Wazuh or Grafana/Loki) across all segments
