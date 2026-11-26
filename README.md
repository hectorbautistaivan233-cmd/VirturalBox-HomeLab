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
* **Subnet Mismatch:** The Windows 10 client (`152.123.12.1 /16`) and Windows Server 2016 Domain Controller (`192.168.124.1 /24`) are configured on separate networks, blocking communication between the two machines.
* **DNS Misconfiguration:** The client's DNS server is pointing to `192.211.32.3` instead of the Domain Controller (`192.168.124.1`), preventing Active Directory name resolution.


<img width="1840" height="843" alt="Network Misconfiguration pic 2 correct correct" src="https://github.com/user-attachments/assets/177dc816-a41a-4f67-b9d7-262665a49924" />

