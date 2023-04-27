Name the three main components which make up PKI.
Certificate Authority - The trusted third party that issues digital certificates to entities that need them.
Registration Authority - This is responsible for authenticating the information provided by entities requesting digital certificates and validating their identities. 
Certificate Revocation List - This is a list of digital certificates that have been revoked before their expiration date.

How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.

PKI is a system that uses encryption to protect information when it travels over the internet. It has three main parts: a Certificate Authority (CA) that gives out certificates to show that a website is trustworthy, a Registration Authority (RA) that checks the information provided by websites, and a Certificate Revocation List (CRL) that keeps track of certificates that are no longer valid.

What is the main weakness of the PKI architecture?
When you visit a website with a secure connection, your browser and the website use PKI to keep your information private. But, the main weakness of PKI is that it relies on trusting the Certificate Authority. If a bad actor gets a fake certificate from a compromised CA, they can pretend to be the website and see your private information.


