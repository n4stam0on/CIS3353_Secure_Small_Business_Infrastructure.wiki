# Threat Demonstration
This section documents any attack scenarios that are performed against the vulnerable environment within this project

## Reconnaissance Activity

Kali Linux was used to perform reconnaissance against the Ubuntu Server in DMZ

## Nmap Scan Results

A service detection scan was performed against the Ubuntu Server

### Findings
- `Port 80/tcp` **open**
- **Service:** Apache HTTP Server
- **Version:** Apache `httpd 2.4.52`

## Security Risk

The scan confirms that the Ubuntu Server is exposing an HTTP service over `port 80`

- HTTP Traffic is unencrypted
- Data can be intercepted in transit
- The service is visible to an attacker on the network
- The system is intentionally vulnerable for demonstration purposes