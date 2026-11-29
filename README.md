# Active Directory & DNS Troubleshooting Homelab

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






