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

<img width="826" height="780" alt="image" src="https://github.com/user-attachments/assets/c3f32446-5ec7-4256-bbcc-6d548cd91f61" />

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
<img width="769" height="433" alt="image" src="https://github.com/user-attachments/assets/8327e1d1-286d-4e59-b6fb-775aaae7dc69" />

Once the installation is complete, **reboot pfSense** to apply the configuration.

<img width="769" height="433" alt="image" src="https://github.com/user-attachments/assets/38ef338a-6a4d-4dba-bd42-0d7d490566d3" />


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

<img width="694" height="665" alt="image" src="https://github.com/user-attachments/assets/a856d8f0-6ee8-43a1-a683-955e28898836" />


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

<img width="873" height="458" alt="image" src="https://github.com/user-attachments/assets/d6ce6173-a1cb-4537-a016-7e6556575e4b" />

#### 6. VLAN creation
Go to **Interfaces → Assignments → VLANs** and create a VLAN on the **VMNet (OPT1)** interface:

- **VLAN Tag:** `30`  
- **IP Address:** `10.3.0.254/24`  
- **Enable** the interface

<img width="802" height="859" alt="image" src="https://github.com/user-attachments/assets/c7aa52f5-89bc-46f3-990b-1ba75e706f8f" />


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
- From **Proxmox**, open a shell and verify Internet connectivity with: ping www.google.com

---

### Installation of Proxmox VE
#### 1. Installation
Access the platform at [https://hyp-01.lab.ephec-ti.be](https://hyp-01.lab.ephec-ti.be) and start the virtual machine **hyp0301** (then repeat for **hyp0302**).

During installation:

1. Choose the **installation with GUI** to simplify management.  
2. Select the **8 GB disk** as the installation target.  
3. Configure the **network settings** as follows:
   - **IP Address:** `172.31.80.32/24`
   - **Gateway:** `172.31.80.254`
   - **DNS:** `172.31.80.254`
   - **FQDN:** `hyp0301.lab.ephec-ti.be`
4. Complete the installation and **reboot** the server.

Once installed, access the Proxmox web interface via a **Remote Desktop (RDP)**:  
[https://172.31.80.32:8006](https://172.31.80.32:8006). The username is **root**. 

#### 2. Network configuration

In the Proxmox GUI:

1. Go to ** hyp0301 → Network**.
2. **Create a new Linux Bridge** named `vmnets`:
   - **IPv4/CIDR:** *Leave empty (no IP)*  
   - **VLAN Aware:** Enabled  
   - **Bridge ports:** the physical interface connected to `stuVmNet`

This bridge will handle all virtual machine traffic.

#### 3. Storage configuration

1. Navigate to **Disks → ZFS**.  
2. Create a **ZFS Mirror (RAID 1)** volume using the two available disks.  
3. Name the storage pool `ZFS`.  

<img width="596" height="330" alt="image" src="https://github.com/user-attachments/assets/f9179de5-2e6a-4dcf-9f9d-172391be3e46" />

This configuration increases fault tolerance and ensures better performance for VM storage.


#### 4. ISO image import

1. In **Storage → local (hyp0301) → ISO Images**, click **Download from URL**.  
2. Download the **Debian 13 NetInstall ISO**:
https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso
3. The ISO file will be used to install the first virtual machine.

#### 5. VLAN configuration

To allow VM connectivity on VLAN 30:

1. Create a **VLAN sub-interface** on the `vmnets` bridge:
   - **Name:** `vmnets.30`
   - **VLAN Tag:** `30`
   - **IPv4 Address:** `10.3.0.253/24`
2. Click **Apply Configuration** to activate the bridge.

<img width="769" height="284" alt="image" src="https://github.com/user-attachments/assets/93a09fef-dc88-44ea-ad40-c919627302f1" />

#### 6. Virtual machine deployment

1. Click **Create VM** in the Proxmox interface.  
2. Configure the VM with the following parameters:

| Parameter | Value |
|------------|--------|
| **Node** | hyp0301 |
| **ISO Image** | debian-13.1.0-amd64-netinst.iso |
| **Network Device** | Bridge: `vmnets`, VLAN Tag: `30`, Firewall: Disabled |
<img width="769" height="568" alt="image" src="https://github.com/user-attachments/assets/9500c935-597c-440a-b4b1-50e7afa78f7c" />
<img width="745" height="553" alt="image" src="https://github.com/user-attachments/assets/a4e671a9-4efe-44d1-8390-048414a69cb4" />

<img width="749" height="563" alt="image" src="https://github.com/user-attachments/assets/f7da50b2-53d8-45ed-81bb-4f940a6198d7" />

3. Proceed with the Debian installation normally.


#### 7. Validation and testing

After installation, open a **shell** from Proxmox or connect to the VM via console.

Verify network connectivity:

ping 10.3.0.254       # Test pfSense VLAN gateway
ping 8.8.8.8          # Test external connectivity
ping www.google.com   # Test DNS resolution

---
## Troubleshooting

| **Problem** | **Probable Cause** | **Solution** |
|--------------|--------------------|---------------|
| No Internet access from the VM | Wrong VLAN tag or missing firewall rule | Check the VLAN tag, interface configuration, and pfSense firewall rules. |
| pfSense not accessible from the jump server | Incorrect IP or gateway configuration | Verify the Management (MGM) interface IP and gateway settings. |
| DHCP not working | VLAN interface not enabled | Enable the OPT2 interface and restart the DHCP service. |
| Proxmox network not displayed | Bridge configuration not applied | Click "Apply Configuration" in the Network tab to activate the bridge. |
| Remote login failed (wrong password) | User password was changed or forgotten | Open the VM **console** from the hypervisor and run the command `passwd` to reset the user password. |
| Cannot ping pfSense (10.3.0.254) from Proxmox | Firewall rule not allowing ICMP or VLAN misconfiguration | Check that pfSense has an **allow all** rule on VLAN 30 (OPT2) and that the VLAN tag matches on both sides. |