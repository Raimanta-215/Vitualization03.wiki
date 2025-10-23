```bash
<img width="880" height="460" alt="image" src="https://github.com/user-attachments/assets/5d936c7b-114d-49df-8a3c-1f108a0a8d61" />
<img width="773" height="373" alt="image" src="https://github.com/user-attachments/assets/38997d54-7df9-4d3f-b741-8f3ee09a4db7" />

<img width="883" height="723" alt="image" src="https://github.com/user-attachments/assets/02f73fcc-7b3e-442e-916c-56378fce7350" />
```

# Lab 1 -  Documentation : Proxmox intsallation and discovery
date : 24/10/2025
group 3
Participating students :  Pierrard Marie, Macedon Raisa, SCHOONYANS Ann-Lore

# Current Ifrastructure State

`image du plan global`

## Network Diagram and addressing scheme

the lab infrastructure is composed of two hypervisors (hyp0301 and hyp0302) and a firewall (fwns0301) that divise the network.

| Network Name | Purpose | IP Subnet (CIDR) | Default Gateway | Devices | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **stuMgm** | **Management Network** | `172.31.80.0/24` | `172.31.80.254` | Firewall MGMT interface, Hypervisor MGMT Interfaces, Jump Server | Used for administering the firewall and hypervisors. |
| **stuWan** | **WAN/Internet Access** | `172.31.90.0/24` | `172.31.90.254` | Firewall WAN interface | Provides access to the internet and the wider EPHEC network. |
| **stuVmNet** | **VM Network** | `10.3.0.0/24` | `10.3.0.254` | Firewall VMNet sub-interface (VLAN GID), VM network bridge on hypervisor, VMs | Used for guest VM traffic. |
| **stuMig** | **Migration Network** | - | - | Hypervisor Migration Interfaces | Reserved for VM migration traffic. |
| **stuSan** | **SAN Network** | - | - | Hypervisor SAN Interfaces | Reserved for Storage Area Network traffic. |

# Proxmox configuration

## Installation steps
