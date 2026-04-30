## Before vs After Comparison

### Before Hardening
- HTTP (port 80) exposed
- Data transmitted in plaintext
- SSH allowed password-based authentication
- No strict firewall segmentation

### After Hardening
- HTTPS (port 443) enabled
- Data encrypted using TLS
- SSH restricted to key-based authentication
- Firewall rules enforce segmentation

## Summary

The implemented security controls significantly reduced the attack surface and improved the security posture of the network. Sensitive data is now protected in transit, and access between systems is properly controlled.