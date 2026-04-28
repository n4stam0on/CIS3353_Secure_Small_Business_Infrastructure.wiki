# Cryptography Plan

## TLS Implementation
- Replace HTTP with HTTPS
- Use SSL/TLS certificates to encrypt the data in transit

> TLS (Transport Layer Security) is used to encrypt communication between the client and server. By replacing HTTP with HTTPS, all transmitted data is protected from interception and tampering

### Technical Explanation
TLS begins with a handshake process where the client and server exchange cryptographic keys using asymmetric encryption. Once the connection is established, symmetric encryption is used for efficient and secure communication. This ensures confidentiality and integrity of transmitted data

## SSH Key Authentication
- Disable password-based login
- Use key-based authentication

> SSH key-based authentication replaces traditional password login with cryptographic key pairs

### Technical Explanation
A public/private key pair is generated on the client machine. The public key is stored on the server, while the private key remains securely on the client. During authentication, the server verifies the client using this key pair, eliminating the need for passwords and significantly reducing the risk of brute-force attacks

## Encryption Validation
- Verify HTTPS using browser indicators
- Confirm encrypted communication between systems

> Encryption validation ensures that all implemented cryptographic controls are functioning correctly

### Technical Explanation 
Using packet capatures tools such as Wireshark, network traffic is analyzed to confirm that data is encrypted and unreadable. This step verifies that HTTPS is properly configured and that sensitive information is no longer transmitted in plaintext