# Basics: Certificates & Keys
***
## What's a Certificate?
***SSL certificates have a key pair: a public and a private key. These keys work together to establish an encrypted connection. The certificate also contains what is called the “subject,” which is the identity of the certificate/website owner.***  


<img src="https://assets.gcore.pro/docs/cdn/ssl-certificates/configure-your-own-ssl-certificate/ssl-certificate-data.png" width="610" height="600">

* ***Public Key (Certificate):*** This key is made available to everyone. It's used to encrypt information that can only be decrypted by the corresponding private key.
* ***Private Key (Key):*** This key is kept secret and is used to decrypt information that has been encrypted with the public key.
* ***Subject:***  This is the identity information contained within the certificate which verifies who owns the certificate. This typically includes:
  * ***Common Name (CN):*** The domain name of the website (e.g., www.example.com)
  * ***Organization (O):*** The legal name of the company or organization (e.g., Example Inc.)
  * ***Organizational Unit (OU):*** A department or division within the organization (e.g., IT Department)
  * ***Locality (L):*** The city where the organization is located (e.g., Anytown)
  * ***State or Province (ST):*** The state or province where the organization is located (e.g., California)
  * ***Country (C):*** The two-letter country code (e.g., US)


### CA Certificates
Typically, the most important part of an SSL certificate is that it is digitally signed by a trusted CA, (ie; Cloudflare, DigiCert, Let's Encrypt). Anyone can create a certificate, but browsers only trust certificates that come from an organization on their list of trusted CAs. Browsers come with a pre-installed list of trusted CAs, known as the Trusted Root CA store. In order to be added to the Trusted Root CA store and thus become a Certificate Authority, a company must comply with and be audited against security and authentication standards established by the browsers.

An SSL certificate issued by a CA to an organization and its domain/website verifies that a trusted third party has authenticated that organization’s identity. Since the browser trusts the CA, the browser now trusts that organization’s identity too. The browser lets the user know that the website is secure, and the user can feel safe browsing the site and even entering their confidential information.

### Self-Signed Certificates
While certificates signed by trusted CAs are crucial for production environments, development and sandbox ***(Trial)*** environments often utilize self-signed certificates. These certificates are generated internally and not signed by a recognized CA. This means the browser will not automatically trust them, and you'll typically see a warning message.

While browsers offer a way to bypass this warning and proceed, other software like Business Intelligence (BI) tools (e.g., Excel, Power BI, Tableau) often lack this mechanism. Consequently, to establish secure connections with these tools, ***the self-signed certificate must be manually installed on each client machine.*** This ensures that the BI tools recognize the certificate as trustworthy and can communicate securely with the development or sandbox environment.