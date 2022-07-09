## Motivation
We are seeing an escalation of threats from sophisticated actors attempting to gain access to confidential user data. As a result worldwide regulatory organizations are starting to tighten regulations with regard to storage of consumer data e.g. CCPA (California) , GDPR(Europe).

One area of concern when complying with these standards is storage of secrets used by backend applications. Currently available solutions have one or more of the following issues
* Difficult to administer, 
* Specific to a (cloud) platform, and or
* Do not provide strong security guarantees. 

## Overview
LetsConfide deals with securing secrets, and mitigating risks associated with storing them. Typically applications serving as backends to web/mobile apps, use secrets to authenticate and/or secure communications with various entities. 
Examples of secrets used by software include 
* Cryptographic keys 
  * RSA private keys securing TLS communication,
  * Private keys for securing single sign-on systems (e.g. SAML)
  * Data encryption keys
* Credentials for connecting to various services
  * Microservices
  * Databases  

LetsCoinfide helps secure secrets using TPMs (Trusted Platform Module), a cryptographic device found in modern computer systems.  
Advantages of using TPMs are
* Private keys not released to host system
* Use of private keys allowed only if the system is not compromised 
* TPMs are ubiquitous in modern computer systems 

A unique feature of LetsConfide is the use of the hardware root of trust. This means an attacker will not be able to access stored secrets, even if they are able to gain access to your system, short of being granted appropriate privileges by an administrator. For example an attacker with physical access to the hardware could try to boot the system with a live operating system (using a bootable disk), however the TPM root of trust mechanism will prevent use of any LetsConfide private keys.


## Alternatives 
There are free/commercial alternatives to LetsConfide. This section will give an overview of some of them, their operation and describe shortcomings when compared to LetsConfide.

With the exception of cloud based secret stores most secret stores depend on a master secret (a private key) stored somewhere on the file system, which means a vulnerability that gives access to the file system could allow attackers to gain access to your master secret and decrypt all associated secrets. This is especially concerning because vulnerabilities where attackers gain access to disk are common for example XXE vulnerability in a 3rd party application (XXE is a OWASP to 10 security risk), leaked backup drives, incorrect disposal of disk drives etc.   

### Weblogic encrypted connection properties
Weblogic is a Java application server used for deploying backend Java applications. Various credentials for key-stores and  database passwords are stored as encrypted properties. However this does not give strong security guarantees as associated properties are encrypted using a master key stored on the file system (“WebLogic Server home /server/lib” directory). 

### Cloud Secret stores 
Various cloud providers such as AWS, Google and Azure provide secret stores. These platforms have good hardware based security guarantees, typically using HSMs (Hardware Security Modules). However these solutions are limited to paid customers running applications deployed on the respective cloud platform.
### Docker secrets 
Docker is an application container that emulates a desired operating system configuration suitable for the application or service running within the container.

Docker secrets are limited to use with docker swarms (a system for managing multiple docker containers), they do not  provide strong security guarantees as the secrets (stored in Raft logs) are encrypted using a master key stored on the file system (usually found under /var/lib/docker/swarm/certificates/swarm-node.key).

### HashiCorp Vault

A secrets manager by HasiCorp, that uses a client-server architecture. An  application that needs access to a secret connects to the vault server to retrieve secrets, connecting applications are authenticated using an ephemeral password that expires after a certain period of time (typically three weeks), this means that the application needs to store the ephemeral (temporary) password as plain-text.   

This approach does not provide strong security guarantees as it opens up a window of opportunity for a leaked ephemeral password to be used, and introduces additional administrative overhead for vault server management and for key rotation.  

## Summary
In summary the LetsConfide project was motivated by global trends, and the inability to find alternatives that give strong security guarantees for storing secrets on behalf of backend applications with minimal systems requirement and administrative overhead .

