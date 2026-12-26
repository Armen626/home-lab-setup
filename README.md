# Proxmox Home Lab for Network Security

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/proxmox-on-dark.svg"><img src="assets/icons/proxmox.svg" height="33" alt="Proxmox VE" title="Proxmox VE"></picture> &nbsp;&nbsp;
  <img src="assets/icons/cisco.svg" height="32" alt="Cisco" title="Cisco"> &nbsp;&nbsp;
  <img src="assets/icons/fortinet.svg" height="29" alt="Fortinet" title="Fortinet"> &nbsp;&nbsp;
  <img src="assets/icons/docker.svg" height="32" alt="Docker" title="Docker"> &nbsp;&nbsp;
  <img src="assets/icons/wazuh.svg" height="35" alt="Wazuh" title="Wazuh"> &nbsp;&nbsp;
  <img src="assets/icons/wireshark.webp" height="36" alt="Wireshark" title="Wireshark"> &nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/tenable-on-dark.svg"><img src="assets/icons/tenable.svg" height="36" alt="Tenable Nessus" title="Tenable Nessus"></picture> &nbsp;&nbsp;
  <img src="assets/icons/python.svg" height="34" alt="Python" title="Python">
</p>

I built this physical lab to practice network security and troubleshooting on real hardware. When I change a firewall rule, I can trace a request from a Windows workstation to an Apache container and use packet captures and logs to verify **which traffic got through and why**.

## Network topology

Two **Proxmox VE** hosts connect to a **Cisco Catalyst 3560CG** switch over 802.1Q trunks. A **FortiGate 50E** routes traffic between five VLANs and enforces the firewall policies. Each host uses a VLAN-aware `vmbr0` bridge, so I can move a VM between networks by changing its VLAN tag.

[![Network diagram showing the management PC, Cisco switch, FortiGate firewall, and two Proxmox hosts connected across five VLANs](assets/proxmox-home-lab.webp)](assets/proxmox-home-lab.webp)

[Open the full-resolution topology](assets/proxmox-home-lab.webp)

| VLAN | Subnet | What I’ll practice |
| --- | --- | --- |
| 10 · Management | `10.0.10.0/24` | Limit access to the switch, firewall, and Proxmox consoles to my management PC. |
| 20 · Servers | `10.0.20.0/24` | Configure Active Directory and DNS on Windows Server and run Apache in Docker on Ubuntu. |
| 30 · Endpoints | `10.0.30.0/24` | Join a Windows workstation to the domain and troubleshoot DNS, sign-in, and application access. |
| 40 · SOC | `10.0.40.0/24` | Collect events in Wazuh and track vulnerabilities with Nessus Essentials. |
| 50 · Testing | `10.0.50.0/24` | Run controlled exercises with Kali Linux and a Windows test VM, then verify that management services stay out of reach. |

## FortiGate 50E configuration

I wanted my Windows workstation to use Active Directory without giving it the same access as my management PC. I also needed a place to run security tests without exposing my servers or monitoring tools to every test VM.

### VLAN segmentation and DHCP

I configured a FortiGate VLAN interface for each of the five subnets above. Each interface uses the first usable address (`.1`) as its default gateway and has a separate DHCP pool from `.2` through `.254`. For example, a DHCP client on VLAN 30 receives an address in `10.0.30.2–10.0.30.254` and uses `10.0.30.1` as its gateway.

This cuts down on manual addressing errors. If a new workstation gets a `10.0.50.x` lease, I know to check its Proxmox VLAN tag and switch configuration before troubleshooting Active Directory.

### Inter-VLAN firewall policies

The VLANs separate devices at Layer 2. When a host initiates a connection to another VLAN, the FortiGate checks the source, destination, and service. Its implicit deny blocks new connections that match no allow rule.

| Source | Destination | Policy |
| --- | --- | --- |
| Management PC (10) | DC01 and Ubuntu Docker host (20) | Allow RDP to DC01 and SSH and Apache traffic to Ubuntu. |
| Management PC (10) | Wazuh and Nessus (40) | Allow SSH and HTTPS to both servers, plus the Nessus web console on TCP 8834. |
| Endpoints (30) | Servers (20) | Allow the Windows AD service group and ICMP. This rule covers both subnets. |
| DC01, Ubuntu Docker host, and WIN11 (20, 30) | Wazuh (40) | Allow the configured Wazuh agent service to the monitoring server. |
| Testing (50) | Servers (20), Endpoints (30), and SOC (40) | Deny all services from the entire testing subnet, including Kali and TestWin11. |

These rules limit lateral movement. For example, a compromised workstation can still reach domain services, but the RDP rule for DC01 only accepts connections from my management PC.

> **Policy order matters.** In the order shown in my configuration, policy 14 blocks VLAN 50 traffic to VLAN 40 before policy 19 can allow TestWin11 to reach Wazuh. To collect events from that VM while keeping the rest of VLAN 50 blocked, the host-specific Wazuh exception needs to come first.

### Internet access and NAT

I created a separate outbound policy for each VLAN and enabled source NAT on `wan1`. This lets lab machines download updates without requiring my home router to have routes back to all five private subnets. The WAN policies currently allow all outbound services, including from VLAN 50.

I left NAT disabled between VLANs so internal servers see the original client IP. That makes it easier to match a server log entry to the workstation that initiated the connection when I review a packet capture.

## Security tools in practice

- **Wazuh and Sysmon** — I’ll collect Windows and Linux events with Wazuh agents and forward FortiGate logs to Wazuh. To investigate an outbound connection, I’ll use Sysmon to identify the Windows process, then match the timestamp and destination to the firewall log.
- **Wireshark and tcpdump** — I’ll capture traffic on both sides of a connection to see whether a DNS query gets an answer, a TCP handshake completes, or the application returns an error.
- **Nessus Essentials** — I’ll review findings on my lab VMs, prioritize fixes based on severity and network exposure, then rescan the same hosts to verify the changes.


<sub>Tool logos from [Dashboard Icons](https://github.com/homarr-labs/dashboard-icons) · [Icon license](assets/icons/LICENSE)</sub>
