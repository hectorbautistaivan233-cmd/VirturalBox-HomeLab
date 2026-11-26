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






### B. Network Adjustments and Packet Loss
- Even after adjusting the initial network settings, the VMs are still experiencing packet loss.
- By default, VirtualBox sets adapters to **NAT**, placing each machine on its own isolated subnet.
- Each VM also runs a host-based firewall configured to block inbound traffic depending on its network profile (Public or Private).
-
- <img width="894" height="685" alt="Networking Adjustment still no reachable host 1" src="https://github.com/user-attachments/assets/8252fb84-aa94-4c5d-89f1-2b6e9fbf5c04" /><img width="777" height="895" alt="Networking Adjustment still no reachble host 2 win10" src="https://github.com/user-attachments/assets/b436ccb5-c491-45ce-b57e-05a277cfd3f6" />



