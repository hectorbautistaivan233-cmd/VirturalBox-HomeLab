# Active Directory & DNS Troubleshooting Homelab

## Environment Overview
* **Domain Controller:** Windows Server 2016 (`WIN2016` / `192.168.1.41`)
* **Domain Name:** `ITDigital.org`
* **Client Machine:** Windows 10 Pro (`DesktopOne`)

## Phase 1: Reproducing the Domain Join Error
Attempting to join `DesktopOne` to `ITDigital.org` fails because the client cannot locate the Domain Controller over DNS.

![Domain Join Error] (Lab%20error%201%20pic.JPG)
