1. Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.

* Here are six techniques that Mimikatz can utilize:

Pass-the-Hash (PtH): Mimikatz can extract password hashes stored in the Windows Security Account Manager (SAM) database or from memory. It then uses these hashes directly, bypassing the need for plaintext passwords, to authenticate to other systems.

Pass-the-Ticket (PtT): This technique involves extracting Kerberos tickets from memory, either from the Local Security Authority Subsystem Service (LSASS) process or by sniffing network traffic. These tickets can be reused to gain unauthorized access to other systems without the need for providing valid credentials.

Overpass-the-Hash (OtH): Similar to PtH, OtH involves using extracted password hashes to authenticate to other systems. However, instead of using the hashes directly, Mimikatz replaces the user's NTLM hash with a different hash, effectively swapping the original password hash and gaining unauthorized access.

Pass-the-Cache (PtC): This technique leverages cached credentials on a Windows system. When a user logs in, Windows caches their credentials locally to enable offline authentication in case of domain controller unavailability. Mimikatz can extract these cached credentials and use them to gain unauthorized access.

Pass-the-Domain (PtD): PtD involves obtaining the NTLM password hash of a domain user with administrative privileges. By obtaining the hash, Mimikatz can forge authentication requests to the domain controller and gain full control over the domain.

Golden Ticket: This technique exploits the Kerberos authentication system. By obtaining the necessary data from the domain controller (e.g., the Key Distribution Service Account Key), Mimikatz can create a forged ticket-granting ticket (TGT) with arbitrary privileges, granting the attacker persistent and unrestricted access to the domain.

2. What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

* Implementing Credential Guard: Credential Guard is a Windows 10 security feature that protects domain credentials and prevents Mimikatz from extracting them from the LSASS process memory. It leverages virtualization-based security to isolate sensitive credentials, making them inaccessible to unauthorized processes.

Enforcing strong credential policies: By enforcing strong password policies and using complex, unique passwords for each account, the effectiveness of credential-gathering techniques like PtH and OtH can be greatly reduced. Strong passwords increase the difficulty of cracking hashes and make it harder for Mimikatz to authenticate using compromised credentials.

Regularly patching and updating systems: Keeping operating systems, software, and security tools up to date helps protect against known vulnerabilities that Mimikatz and other similar tools may exploit. Regular patching reduces the risk of successful attacks by fixing security flaws and improving overall system resilience.

Implementing multi-factor authentication (MFA): MFA adds an extra layer of security by requiring users to provide additional proof of their identity, such as a one-time password or a biometric factor, in addition to their password. This mitigates the risk of Mimikatz attacks as even if the attacker obtains password hashes, they would still need the second factor to successfully authenticate.