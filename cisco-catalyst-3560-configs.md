# Cisco Catalyst 3560 switch configuration

[Lab topology](README.md#network-topology) · [FortiGate configuration](fortigate-50e.md)

I use the Catalyst for Layer 2 switching and the FortiGate for inter-VLAN routing. I limit each Proxmox trunk to the networks its workloads use.

Some IOS excerpts below use placeholders for interface IDs, VLANs, and addresses. They illustrate the configuration patterns in my lab.

## Port roles

| Connection | Mode | Purpose |
| --- | --- | --- |
| Management workstation | Access | Connect an untagged endpoint to the management network. |
| Proxmox hosts | 802.1Q trunk | Carry host management traffic and tagged VM traffic. |
| Firewall uplink | 802.1Q trunk | Carry the networks routed by the firewall. |

## Management workstation

I assigned the workstation to an access VLAN and enabled PortFast so the endpoint can begin forwarding traffic when the link comes up.

```text
interface <workstation-port>
 switchport access vlan <management-vlan>
 switchport mode access
 spanning-tree portfast
```

## Proxmox trunks

I use VLAN 10 as the native VLAN on both Proxmox trunks so each host can send and receive management traffic without VLAN tags. On each trunk, I allow VLAN 10 and only the tagged VLANs needed by that host’s VMs. The FortiGate routes traffic between VMs on different VLANs when firewall policies allow it.

When moving a VM between hosts, I check that the destination trunk carries the VM's VLAN before changing its placement.

```text
interface <host-port>
 switchport trunk encapsulation dot1q
 switchport trunk native vlan <management-vlan>
 switchport trunk allowed vlan <host-vlan-list>
 switchport mode trunk
 switchport nonegotiate
 spanning-tree portfast
```

The command `switchport nonegotiate` disables dynamic trunk negotiation. I check the operational spanning-tree state separately because the PortFast line alone does not confirm that PortFast is active on a trunk.

## Firewall uplink

I configured `Gi0/4` as an 802.1Q trunk to carry VLANs 10, 20, 30, 40, and 50 to the FortiGate. Each VLAN has a corresponding interface on the FortiGate that serves as its default gateway. The FortiGate routes traffic between VLANs when firewall policies permit it.

When troubleshooting this link, I compare the switch's native VLAN with the firewall's tagging configuration.

```text
interface Gi0/4
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30,40,50
 switchport mode trunk
 switchport nonegotiate
```

## Switch management

I assigned the switch a management address on a switch virtual interface (SVI).

```text
interface Vlan<management-vlan>
 ip address <switch-address> <subnet-mask>
!
ip default-gateway <management-gateway>
```

## Verification and troubleshooting

| Symptom | IOS command | What I check |
| --- | --- | --- |
| Workstation cannot reach the switch | `show vlan brief` | Confirm the access port belongs to the management VLAN. |
| Management address is unavailable | `show ip interface brief` | Check that the management SVI is up/up. |
| A VM loses connectivity after migration | `show interfaces trunk` | Look for the VM's VLAN in the allowed, active, and forwarding lists on the destination trunk. |
| A host link takes time to forward | `show spanning-tree interface <host-port> detail` | Check the port state and whether PortFast is operational. |
| Switch events are missing in Wazuh | `show logging` | Compare the destination counter before and after a known event. |

### Syslog delivery

The switch recorded outgoing messages for the configured collector. To verify end-to-end delivery, I still need to find the same event on the collector and in Wazuh. Matching the timestamp and switch hostname helps identify where forwarding stopped.
