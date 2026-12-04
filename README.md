# Active Directory Domain Join & Network Troubleshooting Lab

## Environment Overview
* **Domain Controller:** Windows Server 2016 (`WIN2016` / `192.168.1.41`)
* **Domain Name:** `ITDigital.org`
* **Client Machine:** Windows 10 Pro (`DesktopOne`)

## Phase 1: Attempting to join DesktopOne (WIN10) to ITDigital.org Domain  
Attempting to join `DesktopOne` to `ITDigital.org` fails because DesktopOne cannot track ITDigital.org via DNS. 

![Domain Join Error](Lab%20error%201%20pic.JPG) 




### a. Misconfigured Network Configurations (CLI) ##
* **Diagnostic Command:** Ran `ipconfig /all` on both virtual machines to inspect IPv4 addresses, subnet masks, default gateways, and DNS server assignments.
* **Subnet Mismatch:** The Windows 10 client (`152.123.12.1 /16`) and Windows Server 2016 Domain Controller (`192.168.1.41 /24`) are configured on separate networks, blocking communication between the two machines.
* **DNS Misconfiguration:** The client's DNS server is pointing to `192.211.32.3` instead of the Domain Controller (`192.168.1.41`), preventing Active Directory name resolution.

<img width="703" height="545" alt="Networking miconfig windows 10 pc pic" src="https://github.com/user-attachments/assets/4300a4a9-e8b6-4f25-8bcf-a20525a02a77" />
<img width="805" height="591" alt="Network Misconfig 2016 server pic" src="https://github.com/user-attachments/assets/a71f1b09-5bec-4e4e-bfab-44f949398dfa" />






### b. Network Adjustments and Packet Loss
- Even after adjusting the initial network settings, the VMs are still experiencing packet loss.
- By default, VirtualBox sets adapters to **NAT**, placing each machine on its own isolated subnet.
- Each VM also runs a host-based firewall configured to block inbound traffic depending on its network profile (Public or Private).

<img width="800" height="574" alt="Network reconfig still no success ping from WIN10 to SERVER 2016" src="https://github.com/user-attachments/assets/9dddf94d-dc95-4df5-8647-f4d5ace7768a" />
<img width="922" height="721" alt="Network reconfig still no success ping from 2016 TO WIN10" src="https://github.com/user-attachments/assets/1a344ee9-0436-45c5-8f20-42b6beece532" />




## Phase 2: Pingable Machine After Network Adapter and Firewall Resolutions

* **VirtualBox Internal Network:** Switched both VMs from the default `NAT` adapter to `Internal Network`, placing them on the same isolated virtual switch for direct communication.
* **Granular Windows Firewall Rule:** Preserved Windows 10 firewall protections by enabling only `File and Printer Sharing (Echo Request - ICMPv4-In)` via `wf.msc > Inbound Rules`, matching Windows Server 2016's default ICMP behavior.
* **Private Network Profile:** Changed both VMs from the default `Public` profile to `Private` via `secpol.msc` so they recognize each other as trusted devices on the local network.

### *The Results of the Reconfigurations*

<img width="1559" height="743" alt="WIN10 FIREWALL RE-CONFIG" src="https://github.com/user-attachments/assets/41f95aa8-1855-47c8-a0cf-8e642b314732" />
<img width="1131" height="777" alt="Successful ping from 2016 TO WIN10" src="https://github.com/user-attachments/assets/67e054e7-eed3-420a-bac1-31e5fe75cb0b" />
<img width="867" height="568" alt="successful ping from WIN10 to SEVER 2016" src="https://github.com/user-attachments/assets/26a43483-8922-48a0-9160-20f0959182b9" />


## Phase 3: Domain Joining WIN10 to SERVER 2016 AD DS

* **Domain Join Initiation:** With the network adapter, `Private` profiles, and firewall rules properly configured, I initiated the domain join process from `DesktopOne` (`WIN10`).
* **DNS Resolution & Authentication:** Pointing `WIN10`'s Preferred DNS to `WIN2016` enabled proper DNS name resolution for `ITDigital.org`, allowing the workstation to locate the Domain Controller and authenticate successfully.

### *Result:*
<img width="1177" height="591" alt="Successful Domain Join WIN10 TO SERVER2016" src="https://github.com/user-attachments/assets/a084096c-b471-4c31-8076-0f231c480a4e" />

### a. Confirmation of Successful Join on SERVER 2016 AD DS

- **Active Directory Verification:** Below is the confirmation of the successful domain join of `DesktopOne` (`WIN10`) via **Active Directory Users and Computers (ADUC)** on `SERVER 2016` (`ITDigital.org`).
<img width="1048" height="493" alt="confirmation of domain join from WIN10 to 2016" src="https://github.com/user-attachments/assets/25dfc430-9742-4a5b-9d89-061cd49ef2f1" />











