# Cisco Catalyst 3560 switch configuration
I used a Cisco Catalyst 3560 to mainly configure trunk and access ports between Proxmox nodes and my management pc to my FortiGate 50E, segmenting traffic between broadcast domains. I have also configured syslog to forward to a central syslog server, which I will briefly go over more in depth in a later post


## Full Configuration

<img width="656" height="936" alt="Screenshot 2026-12-28 231450" src="https://github.com/user-attachments/assets/9883c47c-ce81-4124-afa0-0de12630e501" />
<img width="1401" height="532" alt="Screenshot 2026-12-29 002627" src="https://github.com/user-attachments/assets/3efe269f-3ac8-4e45-bcb3-8c694080574d" />



## Port roles

| Connection | Mode | Purpose |
| --- | --- | --- |
| Management workstation | Access | Connect an untagged endpoint to the management network. |
| Proxmox hosts | 802.1Q trunk | Carry host management traffic and tagged VM traffic. |
| Firewall uplink | 802.1Q trunk | Carry the networks routed by the firewall. |

## Management workstation

I assigned the workstation to an access port on VLAN 10 and enabled PortFast so the endpoint can begin forwarding traffic when the link comes up, this skips the listening and learning state during STP convergence

```text
interface Gi0/1
 switchport access vlan 10
 switchport mode access
 spanning-tree portfast
```

## Proxmox trunks

I use VLAN 10 as the native VLAN on both Proxmox trunks so each host can send and receive management traffic without VLAN tags. On each trunk, I allow VLAN 10 and only the tagged VLANs needed by that host’s VMs. The FortiGate routes traffic between VMs on different VLANs when firewall policies allow it.

```text
interface Gi0/2 
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10, 20, 30
 switchport mode trunk
 switchport nonegotiate
 spanning-tree portfast
```

```text
interface Gi0/3
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10, 40, 50
 switchport mode trunk
 switchport nonegotiate
 spanning-tree portfast
```

The command `switchport nonegotiate` disables dynamic trunk negotiation. 

## Firewall uplink

I configured Gi0/4 as a trunk port to carry 802.1q tagged traffic from all VLANs to FortiGate. Each VLAN on the FortiGate has a corresponding interface that serves as the default gateway. The FortiGate routes traffic between VLANs when firewall policies permit it.

```text
interface Gi0/4
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10, 20, 30, 40, 50
 switchport mode trunk
 switchport nonegotiate
```

## Switch management

I assigned the switch a management address on a switch virtual interface (SVI) and configured the appropriate gateway for VLAN 10. 

```text
interface vlan 10
 ip address 10.0.10.2 255.255.255.0
!
ip default-gateway 10.0.10.1
```

## Verification and troubleshooting

| Symptom | IOS command | What I check |
| --- | --- | --- |
| Workstation cannot reach the switch | `show vlan brief` | Confirm the access port belongs to the management VLAN. |
| Management address is unavailable | `show ip interface brief` | Check that the management SVI is up/up. |
| A VM loses connectivity after migration | `show interfaces trunk` | Look for the VM's VLAN in the allowed, active, and forwarding lists on the destination trunk. |
| Switch events are missing in Wazuh | `show logging` | Compare the destination counter before and after a known event. |

### Syslog delivery

The switch recorded outgoing messages for the configured collector. To verify end-to-end delivery, I still need to find the same event on the collector and in Wazuh. Matching the timestamp and switch hostname helps identify where forwarding stopped.
