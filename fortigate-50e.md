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

[![FortiGate VLAN interfaces showing gateway addresses and DHCP ranges for VLANs 10 through 50](assets/fortigate-vlan-dhcp.png)](assets/fortigate-vlan-dhcp.png)

This cuts down on manual addressing errors. If a new workstation gets a `10.0.50.x` lease, I know to check its Proxmox VLAN tag and switch configuration before troubleshooting Active Directory.

## Inter-VLAN firewall policies

The VLANs separate devices at Layer 2. When a host initiates a connection to another VLAN, the FortiGate checks the source, destination, and service. Its implicit deny blocks new connections that match no allow rule.

| Source | Destination | Policy |
| --- | --- | --- |
| Management PC (10) | DC01 and Ubuntu Docker host (20) | Allow RDP to DC01 and SSH and Apache traffic to Ubuntu. |
| Management PC (10) | Wazuh and Nessus (40) | Allow SSH and HTTPS to both servers, plus the Nessus web console on TCP 8834. |
| Endpoints (30) | Servers (20) | Allow the Windows AD service group and ICMP. This rule covers both subnets. |
| DC01, Ubuntu Docker host, and WIN11 (20, 30) | Wazuh (40) | Allow the configured Wazuh agent service to the monitoring server. |
| Testing (50) | Servers (20), Endpoints (30), and SOC (40) | Deny all services from the entire testing subnet, including Kali and TestWin11. |

These rules limit lateral movement. For example, a compromised workstation can still reach domain services, but the RDP rule for DC01 only accepts connections from my management PC.

[![FortiGate policy list showing outbound NAT, inter-VLAN access rules, and the order of policies 14 and 19](assets/fortigate-firewall-policies.png)](assets/fortigate-firewall-policies.png)

> **Policy order matters.** In the policy order I documented, policy 14 blocks VLAN 50 traffic to VLAN 40 before policy 19 can allow TestWin11 to reach Wazuh. To collect events from that VM while keeping the rest of VLAN 50 blocked, the host-specific Wazuh exception needs to come first.

## Internet access and NAT

I created a separate outbound policy for each VLAN and enabled source NAT on `wan1`. This lets lab machines download updates without requiring my home router to have routes back to all five private subnets. The WAN policies currently allow all outbound services, including from VLAN 50.

I left NAT disabled between VLANs so internal servers see the original client IP. That makes it easier to match a server log entry to the workstation that initiated the connection when I review a packet capture.

[Back to the network topology](README.md#network-topology)
