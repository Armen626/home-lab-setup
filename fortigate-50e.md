# FortiGate 50E configuration

I wanted my Windows workstation to use Active Directory without giving it the same access as my management PC. I also needed a place to run security tests without exposing my servers or monitoring tools to every test VM.

## VLAN segmentation and DHCP

I configured five VLAN interfaces on the FortiGate. Each interface serves as the default gateway for its subnet and has its own DHCP pool.

| VLAN | Subnet | Gateway | DHCP range |
| --- | --- | --- | --- |
| 10 · Management | `10.0.10.0/24` | `10.0.10.1` | `10.0.10.2` – `10.0.10.254` |
| 20 · Servers | `10.0.20.0/24` | `10.0.20.1` | `10.0.20.2` – `10.0.20.254` |
| 30 · Endpoints | `10.0.30.0/24` | `10.0.30.1` | `10.0.30.2` – `10.0.30.254` |
| 40 · SOC | `10.0.40.0/24` | `10.0.40.1` | `10.0.40.2` – `10.0.40.254` |
| 50 · Security Testing | `10.0.50.0/24` | `10.0.50.1` | `10.0.50.2` – `10.0.50.254` |

<img width="2302" height="625" alt="SVIs on FortiGate" src="https://github.com/user-attachments/assets/32c3fec9-3c8e-4495-ad13-eb7904c38b0e" />


This cuts down on manual addressing errors. If a new workstation gets a `10.0.50.x` lease, I know to check its Proxmox VLAN tag and switch configuration before troubleshooting Active Directory.

## Inter-VLAN firewall policies

I use the FortiGate to control which hosts can initiate connections across VLANs. For example, WIN11 can use domain services on DC01, but only my management PC has an RDP rule for that server.

| Policy ID | Source | Destination | Action |
| --- | --- | --- | --- |
| 9 | Management PC (10) | Wazuh and Nessus (40) | Allow SSH, HTTPS and the custom Nessus service to both hosts. |
| 10 | Management PC (10) | Ubuntu Docker host (20) | Allow SSH and the Apache service. |
| 16 | Management PC (10) | DC01 (20) | Allow RDP. |
| 15 | WIN11 (30) | DC01 (20) | Allow the Windows AD service group and ICMP. |
| 17, 18, 19 | DC01 and Ubuntu Docker host (20), WIN11 (30), TestWin11 (50) | Wazuh (40) | Allow the configured Wazuh agent service. |
| 20, 12, 13, 14 | Security Testing (50) | Management (10), Servers (20), Endpoints (30) and SOC (40) | Deny all other connections from the testing subnet. |

**The Wazuh exception comes first.** I placed policy 19 above policy 14 so TestWin11 can send events to Wazuh without opening the rest of the SOC network to the testing VLAN. Kali has no matching exception.

I left NAT disabled between VLANs so internal servers see the original client IP. That helps me match a server log entry to the workstation that initiated the connection.

## Internet access and NAT

My home network and internet traffic share the same FortiGate uplink, `wan1`. I placed five deny rules (21–25) above the outbound policies, one for each VLAN. They block connections to the `Home-Network` address object before the FortiGate evaluates the broader internet rules. For example, VLAN 30 can use HTTPS for web browsing, but the same service is blocked when the destination is on my home network.

| Policy ID | Source VLAN | Outbound services on `wan1` | Source NAT |
| --- | --- | --- | --- |
| 2, 3, 5 | Management (10), Servers (20), SOC (40) | Allow DNS, HTTP, HTTPS and NTP. | Enabled |
| 4 | Endpoints (30) | Allow HTTP and HTTPS only. | Enabled |
| 6 | Security Testing (50) | Deny all services. | — |

I enabled source NAT for permitted internet traffic so my home router doesn't need a return route to each lab subnet. I also enabled logging on every explicit policy shown below, including the deny rules, so I can check which rule matched a connection during troubleshooting.

[![FortiGate policies showing the five home network deny rules, outbound services, NAT, inter-VLAN exceptions and logging](assets/fortigate-firewall-policies.png)](assets/fortigate-firewall-policies.png)

[Back to the network topology](README.md#network-topology)
