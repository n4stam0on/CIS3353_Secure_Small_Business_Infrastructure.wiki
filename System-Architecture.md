# System Architecture
This section describes our network setups, including WAN, LAN, and DMZ segmentation using pfSense

## Network Overview

The lab environment is segmented into three network zones using pfSense:
- **WAN:** External Network access through NAT
- **LAN:** Internal Windows client network (`192.168.1.0/24`)
- **DMZ:** Ubuntu Server and Kali attacker network (`192.168.2.0/24`)

>This segmented architecture is designed to isolate different parts of the network to reduce risk. The LAN represents trusted internal users, while the DMZ hosts externally accessible services. By separating these zones, potential attacks can be contained and prevented from spreading across the entire network.

## Components

- **pfSense**
> - **WAN** interface is connected to internet (**NAT**)
> - **LAN** interface for internal client access
> - **OPT1** interface for **DMZ** segmentation

- **Windows 10**
> - Connected to **LAN**
> - Used to verify user access to the DMZ web server

- **Ubuntu Server**
> - Connected to **DMZ**
> - Hosts Apache Web Server and MariaDB database
> - Configured in an intentionally insecure state for testing

- **Kali Linux**
> - Connected to **DMZ**
> - Used as the attacker machine for reconnaissance and scanning

>Each component in the environment plays a specific role in both demonstrating vulnerabilities and implementing security controls. The pfSense firewall acts as the central control point for traffic filtering and segmentation, while the Ubuntu server hosts services that are secured throughout the project. Kali Linux is used to simulate attacker behavior and validate security weaknesses.