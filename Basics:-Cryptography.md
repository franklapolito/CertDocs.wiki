# Basics: Cryptography
***
## What is cryptography?
**Cryptography is the practice of developing and using coded algorithms to protect and obscure transmitted information so that it may only be read by those with the permission and ability to decrypt it. Put differently, cryptography obscures communications so that unauthorized parties are unable to access them.**

### Application: Web Security
When browsing secure websites, cryptography protects users from eavesdropping and man-in-the-middle (MitM) attacks. ***The Secure Sockets Layer (SSL) and Transport Layer Security (TLS) protocols rely on public key cryptography*** to protect data sent between the web server and client and establish secure communications channels.

![TLS](https://github.com/user-attachments/assets/9f5711f9-4dfd-4e9e-ba03-6e7f4c6d0532)

### Public Key Cryptography
Public key cryptography is a method of encrypting or signing data with two different keys and making one of the keys, the public key, available for anyone to use. The other key is known as the private key. Data encrypted with the public key can only be decrypted with the private key.

***Because of this use of two keys instead of one, public key cryptography is also known as asymmetric cryptography. It is widely used, especially for [TLS/SSL]***

![Untitled](https://github.com/user-attachments/assets/1919b1d8-cc8c-4721-bfa4-5634a93678cf)

### The Secure Sockets Layer (SSL) Protocol
SSL is a standard internet protocol for servers and browsers. SSL creates encrypted connections, which ensures that data transmitted between these systems is secure and private.

### Transport Layer Security (TLS) Protocol 
TLS is a standard internet protocol that encrypts email for privacy and secure delivery. TLS prevents unauthorized access of email when it's in transit over internet connections. TLS and SSL are often both referred to as SSL, but TLS is an updated, more secure version of SSL. 
