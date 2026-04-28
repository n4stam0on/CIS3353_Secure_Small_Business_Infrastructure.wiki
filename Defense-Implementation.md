# Defense Implementation
This section outlines any security measures that are implemented to protect the system after any attack demonstrations

**Planned Improvements Include:**
- TLS/HTTPS implementation
- SSH Key-based authentication
- pfSense firewall hardening
- Validation through follow-up scanning and testing

## Security Implementation Rationale
The implemented security controls are designed to address the vulnerabilities identified during the attack demonstration phase

- HTTPS was implemented to replace insecure HTTP communication and protect data in transit
- SSH key-based authentication was enforced to eliminate password-based attacks
- pfSense firewall rules were configured to enforce strict network segmentation, limiting communication between network zones

These controls follow key security principles such as least privilege, defense in depth and secure communication