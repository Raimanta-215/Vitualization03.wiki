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

The lab infrastructure is composed of two hypervisors (hyp0301 and hyp0302) and a firewall (fwns0301) that divise the network.

The firewall ensures the logical separation of the subnets and routing between the different zones of the laboratory.

Each hypervisor hosts a virtual machine connected via Linux Bridges, configured to support the VLAN of the VM zone (stuVmNet).
The two hypervisors are also interconnected via the stuMig (migration) and stuSan (storage) networks.

| Network Name | Purpose | IP Subnet (CIDR) | Default Gateway | Devices | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **stuMgm** | **Management Network** | `172.31.80.0/24` | `172.31.80.254` | Firewall MGMT interface, Hypervisor MGMT Interfaces, Jump Server | Used for administering the firewall and hypervisors. |
| **stuWan** | **WAN/Internet Access** | `172.31.90.0/24` | `172.31.90.254` | Firewall WAN interface | Provides access to the internet and the wider EPHEC network. |
| **stuVmNet** | **VM Network** | `10.3.0.0/24` | `10.3.0.254` | Firewall VMNet sub-interface (VLAN GID), VM network bridge on hypervisor, VMs | Used for guest VM traffic. |
| **stuMig** | **Migration Network** | - | - | Hypervisor Migration Interfaces | Reserved for VM migration traffic. |
| **stuSan** | **SAN Network** | - | - | Hypervisor SAN Interfaces | Reserved for Storage Area Network traffic. |

# Proxmox configuration

## Installation steps

### Installation of the pfSense firewall (fwns0301)
#### 1. Installation of pfSense (fwns0301)
Access the platform at [https://hyp-01.lab.ephec-ti.be](https://hyp-01.lab.ephec-ti.be) and start the virtual machine **fwns0301**.  
During installation, configure the following **static IP settings**:

- **WAN:** `172.31.90.3/24`  
- **Gateway:** `172.31.90.254`  
- **DNS:** `172.31.90.254`

Once the installation is complete, **reboot pfSense** to apply the configuration.

#### 2. Interface assignment
In the pfSense console menu, select **option 1 – Assign Interfaces**.  
Assign the interfaces as follows:

| Network | pfSense Interface | Device |
|----------|-------------------|---------|
| stuWan   | WAN               | vtnet0  |
| stuMgm   | LAN               | vtnet1  |
| stuVmNet | OPT1              | vtnet2  |

#### 3. IP configuration
In the console menu, select **option 2 – Set interface IP addresses**.  
 ** !!Do not enable DHCP at this stage.**

- **WAN:** `172.31.90.3/24`  
- **LAN:** `172.31.80.203/24`

#### 4. Access via the jump server
From the EPHEC environment, open a **Remote Desktop (RDP)** connection to the jump server.  
Then, in a browser (e.g. Firefox), access the pfSense web interface using the LAN IP:  
[https://172.31.80.203](https://172.31.80.203)

Log in with the default credentials and **immediately change the admin password** for security.

#### 5. Renaming interfaces
In **Interfaces → Assignments**, rename the interfaces as follows:

| Original | New Name | Purpose |
|-----------|-----------|----------|
| LAN       | MGM       | Management Network |
| OPT1      | VMNet     | Virtual Machine Network |

#### 6. VLAN creation
Go to **Interfaces → Assignments → VLANs** and create a VLAN on the **VMNet (OPT1)** interface:

- **VLAN Tag:** `30`  
- **IP Address:** `10.3.0.254/24`  
- **Enable** the interface

#### 7. Firewall rule configuration
In **Firewall → Rules**, add a rule on the new VLAN interface (OPT2):

| Parameter | Value |
|------------|--------|
| Action | Pass |
| Protocol | Any |
| Source | Any |
| Destination | Any |

This rule allows outbound traffic from the VM network to access the Internet.

#### 8. DHCP configuration
In **Services → DHCP Server → OPT2**, enable the DHCP server with the following configuration:

- **Range:** `10.3.0.50 – 10.3.0.100`  
- **Enable** the DHCP service on this interface

#### 9. Verification
- From the **jump server**, verify access to the pfSense web interface at `172.31.80.203`.  
- From **Proxmox**, open a shell and verify Internet connectivity with:

```bash
ping www.google.com

