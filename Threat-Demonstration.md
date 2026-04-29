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

## Packet Analysis

Network traffic has been captured using Wireshark in order to observe communication between the client and the web server. The captured data has revealed that HTTP traffic is transmitted in plaintext

### Observations

- HTTP requests and responses were fully readable 
- The GET request and host information were visible 
- The webpage content was exposed in the captured traffics

### Security Risks

- Unencrypted HTTP traffic allows attackers to intercept data
- Sensitive information can be viewed or modified during transmission
- The system is vulnerable to man-in-the-middle attacks

### Summary

The analysis demonstrates that HTTP communication lacks encryption, making it insecure. This highlights the need for HTTPS to ensure confidentiality and integrity of transmitted data

## Security Impact
The exposure of HTTP traffic represents a significant security risk. Because the data is transmitted in plaintext, attackers can intercept and read sensitive information without needing advanced techniques. This compromises confidentiality and opens the possibility for man-in-the-middle attacks, where data can be altered during transmission.

>This vulnerability demonstrates how even basic misconfigurations can lead to serious security issues.

## Why This Matters
Understanding this vulnerability is critical because it reflects real-world scenarios where systems are deployed without proper encryption. Many attacks rely on exploiting these types of weaknesses, making it essential to identify and remediate them early in the security process.