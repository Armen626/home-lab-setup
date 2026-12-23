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

## Security tools in practice

- **Wazuh and Sysmon** — I’ll collect Windows and Linux events with Wazuh agents and forward FortiGate logs to Wazuh. To investigate an outbound connection, I’ll use Sysmon to identify the Windows process, then match the timestamp and destination to the firewall log.
- **Wireshark and tcpdump** — I’ll capture traffic on both sides of a connection to see whether a DNS query gets an answer, a TCP handshake completes, or the application returns an error.
- **Nessus Essentials** — I’ll review findings on my lab VMs, prioritize fixes based on severity and network exposure, then rescan the same hosts to verify the changes.

## Troubleshooting a timeout across VLANs

My management PC on VLAN 10 couldn’t reach the Nessus console on VLAN 40 over TCP `8834`. On the Ubuntu VM, a local HTTPS `HEAD` request returned `405 Method Not Allowed`. That response showed the web service could answer locally. During the remote test, `tcpdump` on the VM showed no incoming connection attempt. That gave me a reason to trace the network path before changing Nessus settings.

I’ll use this case to practice tracing a connection at three points.

1. **Management PC** — Confirm the destination IP and use Wireshark to see whether the TCP SYN leaves the PC.
2. **Switch and firewall** — Verify the access VLAN and allowed VLANs on the trunks. Check which FortiGate policy matches the connection and whether the packet leaves toward VLAN 40.
3. **Nessus VM** — Check the VM’s VLAN tag, capture on the receiving interface, and verify which address Nessus listens on.

After the fix, I’ll confirm that the console opens from VLAN 10 and stays blocked from VLAN 50. I’ll document the root cause, the configuration change, and the before-and-after results.

## Planned AI integration

I plan to run a Python **Model Context Protocol (MCP)** server in Docker and connect it to **OpenAI Codex CLI**. I’ll start with read-only access to selected, redacted Wazuh alerts and Nessus findings.

For a workstation alert, I’ll ask Codex to build a timeline, cite the events behind each conclusion, and flag missing evidence. I’ll compare its summary with the original logs and packet captures before deciding what to change. Firewall changes and remediation will stay manual.

---

<sub>Tool logos from [Dashboard Icons](https://github.com/homarr-labs/dashboard-icons) · [Icon license](assets/icons/LICENSE)</sub>
