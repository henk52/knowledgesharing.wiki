# Introduction


* BSIMM -  (leasons learned)
* SAMM - Software A Maturity Model (OWASP)
* SDLC - Secure/Software Development Life Cycle
  * Requirements stage:
 * ID security and compliance objectives
 * Establish security standards
 * Perform risk assessments
 * Concider threat paths/ risk profile
 * Look into legal requirements.
  * Design
 * Analyze applications attack surface
 * perform threat modeling
 * document the applications security architecture
  * Development
 * Address security guidelines
 * code reviews
 * static analysis
  * Testing
 * perform dynamic analysis
 * review the applications attach surface
 * execute penetration tests
  * Prep for Deployment
 * performfinal security review
 * create an incident response plan
 * document compliance with the appropriate policies and standards
* SSF Software security 
* Threat model: 


OWASP Top 10

1. Architecture, design, and threat modeling
2. Authentication verification requirements
3. Session management verification requirements
4. Access control verification requirements
5. Malicious input handling verification requirements
6. Output encoding/escaping
7. Cryptography at rest verification requirements
8. Error handling and loggin verification requirements
9. Data protection verification requirements
10. Communication security verification requirements
11. HTTP security configuration verification requirements
12. Security configuration verification requirements
13. Malicious controls verification requirements
14. Internal security verification requirements
15. Business logic verification requirements
16. Files and resources verification requirements
17. Mobile verification requirements
18. Web services verification requirements
19. Configuration

See also: CWE/SANS Top 25

## SAMM

* Governance
  * Strategy and metrics
  * Compliance and policy
  * Training
* Intelligence
  * Attack models
  * Securrity features anddesign
  * Standards and requirements
* SSDL Touchpoints
  * Architecture analysis
  * Code review
  * Security testing
* Deployment
  * Penetration testing
  * Software environment
  * configuration management
  * Vulnerability management

### Security best practices
* Input validation
  * Document the data flow
  * keep it centralized
  * keep it balanced (security vs user experience(e.g. dont reject input if you could handle it automatically, like removing extra spaces)
  * Use a library
  * order of validation
 * cononicalization
 * whitelist validation
 * encoding

* Least privilege
  * what
 * Reduces the attack surface
 * Limits capability after a succesfull attack
  * how
 * Using limited-user account context
 * removing write priv for web app users
 * conf fw toonly allow https (or HTTP)
 * Setting file permissions that prevent modification of web content files
  * methode
 * Start with nothing; 
 * Segment your application; eaysily role base thingy
 * Grant temporary priv and revoke upon completion
 * Have stkeholder buy in


* Defence in depth
  * E.g.
 * Implemnet a web app firewall
 * Implement web server and other platform protections
 * Hardening the server's OS
 * Properly validating all applicaation input
 * Setting database constraints to ensure proper data ormats
 * creating audit logs to track application operations

* Cryptography
  * In transit
  * at rest
  * integrity
  * confidentiality

## SW security vs network security

* SW security
  * Propriaty protocols
* Network security
  * FW
  * intrusion detection system

### Requirements stage:
* ID security and compliance objectives
* Establish security standards
* Perform risk assessments
* Concider threat paths/ risk profile
* Look into legal requirements.


#### Legislation in the US

* Sarbanes Oxley(SOX): penalties for exposing or falsifying financial data.
* Gramm-Leach Bliley ACT(GLBA): Protect consumers' personal financial information held by financial institutions.
* General Data Protection Regulation(GDPR): personal data protection.
* Health Insureance Portability and Accountability Act(HIPAA)
 * Health Information Technology for Economic and Clinical Halth Act(HITECH): requirements for sec and priv of health care info.
* Payment Card Industry Data Security Standard(PCI-DSS)
  * Payment Aplication Data Security Standard(PA-DSS)

Ask the questions:
* What specific assets need to be protected?
* What are your compliance requirements?
* What are your quality-of-service requirements?
* What data is considered confidential?

# Secure programming


* Security through obscurity is a no-go
* Formal process to handle product vulnerabilities
  * Work with SCH team
  * Have a fast track for particularly nasty risks
* Learn from past mistakes
* Use defense in depth instead of relying on firewalls alone
* Patching is not sufficient protection
  * Patch efficient, make it less of a hassle to the customer.
* Security features can add business value

* Security is both a product quality issue and a product differentiator.

* Contain failures
* Ensure features are constrained, don't give out info of erro....
* Think like an abuser
* Intended behavior, actual behavior, traditional bugs, most secrity bugs.

* Tonny robbins test, Enforcefull statements.

* Crypto faerie dust.

## Security elements
* Confidentiality (privacy): The right information is available to only the right people. Can you validate user?
* Integrity: Information is correct, protected from unauthorized change. Only authorized people can modify the data or system.
* Availability: Systems and data are available when needed. Systems are resistant to denial of service attacks.

## STRIDE Model

* Spoofing: Lying about identity.
* Tampering: Destroying or changing data
* Repudiation: Denying action has been done.
* Information disclosure: Copying sensitive/private data
* Denial of service: Blocking intended functionality
* Elevation of privilege: Obtaining unauthorized rights.


## Understanding security
* Security is a characteristic of all products and systems.
  * Confidentiality + Integrity + Availability = Trustworthiness.
* Security is an ongoing process to mitigate risks and correct discovered issues.
* Security is adversarial; attacks are continuous
* Think like a customer - what are their expectations
* Think like an attacker - how could a product be misused.


## inform the Customer

* Provide customers with information on how to maintain security in regards to the product
* Tell the customer What are the security risks and consequences.


## Roles in Product security

* Architects and designers
  * Understand requirements and threats
  * Design adequate countermeasures.
* Supply chain
  * Ensure our vendors deliver secure products.
  * Rapidly resolve discovered vulnerabilities.

## Commitment to Quality

* Continue to improve and apply your security knowledge
* Strive for security at every point in the product life cycle.
  * Business case, requiremetns, design, build, test, run
* Respond rapidly to discovered vulnerabilities.


## Abuser profile

* Intelligent
* Creative
* Lots of time
* Bored



## Product based security defense

* #1 Rule - You're never secure, you mitigate risk.
* Function - Security is a function, not a box
* Not a Silver Bullet - The answer is not always IPS/IDS or Firewall
* Parasitic Industry - A lot of high tech insurance FUD by security vendors selling appliances
* Splintered Market - with products becoming features in perimeter unified threat management appliances eventually to be eaten by switches and routers
* Host vs. Perimeter -  Host based and perimeter based. Perimeter gives false sense of security
* Attacks are aimed at hosts - mobiles or directly at network devices
* Host based security - does not stop at OSS. every box with a CPU, memory, OS needs to be secured

### Cost vs. Risk

* Remember Rule #1
* Understand the risk management mindset
* All risks can be mitigated for a price 
* Security teams will always build "what if" attack scenarios.  It’s their job
* Identify the likelihood of the threat 
* What are the costs associated with risk mitigation
* Business leaders willing to accept risk?
* Remember business leaders make business decisions
* The "Gray Zone" of security

When you get wild scenarios, then estimate the price for mitigating it.
Cost vs. Tradeoff.

### Policy vs. Controls

* Roles, rules and responsibilities are policy
   * The Customer decide the policies.
* Controls and engines give flexibility to meet different policies
* Every operator policy is different
* Best practices and templates can be supplied to give guidance toward policy
* Do not assume we are writing or enforcing policy 

### Reactive process
* Programs to identify exploits
  * Vulnerability scanning / SQA testing
  * CERT, Bugtraq, and other security sites
* Create database to track deployed software in all products
* Map database to customer contacts under maintenance for rapid communications
* Rapid response to customers with software updates to patch devices with ratings associated with affected vulnerabilities
* 24-hours to mitigate risk, bulk of time spent patching vs. tracking 


### Host Based Management  Access Control Lists (ACL)  (1st line of defense)


* ACL vs. Firewall - Management plane ACLs (not confused with ACLs in-line or stateful firewalls)
* No Stateful Requirement - Traffic destined to the host does not require stateful inspection engine.
* Protect Open Sockets - First line of host based defense to permit/deny/redirect specific source IP addresses to specific open TCP/UDP/ICMP ports that are listening on the host
* ACL Rules - Ability to permit, deny, redirect, log on a per access list line basis and can see matches per rule and export by Syslog or SNMP traps.
* Paradigm Shift - All IP services are disabled by default. Port scanning yields no ports open with default platforms. 

### Host Based  Denial of Service (DoS) Protection  (2nd Line of Defense)

* Intelligent Rate Limiting - not the same as host based IDS/IPS.
* Protect the CPU/memory - to survive and serve real requests vs. hacking requests. Intelligence vs. bulk shedding.
* 2 Buffer Schemes - Use of temporary buffers vs. single buffer ability to protect against draining the CPU/memory resources on the host. 
  * When syn comes in, put the ip address in a buffer, and don't take any more from that ip address untill the handshake is done.
* Unauthorized characters - are scrubbed (i.e. shell meta characters) and not allowed to get to the CPU
* Spoofed address tracking – showing number of packets matching in syslog/SNMP style logs/traps

### AAA Client and Server Services (User-to Machine)

* AAA - Authentication, Authorization, and Accounting
* Centralized AAA - System can delegate the password policy with AAA client using TACACS+ or RADIUS
* Open Standards – Use of these protocols prevents you from being locked into a specific vendors implementation
* Local AAA - Optional fallback to local AAA services in case of remote reachability problems to central AAA servers
* Local Password Encryption - Admin passwords on local database encrypted using password encryption technique using one way algorithm
* Token Based Systems – AAA server can optionally communicate with systems on the back-end (e.g. RSA ACE Server)


### Securing Management

* Securing Legacy Protocols – SSH vs. Telnet, SNMP v2c vs. SNMPv3, FTP vs. S-FTP, RCP vs. SCP, etc..
* TACACS+ Centralizes RBAC – can centralize management AAA, command level authorization, accounting and audit trails where Radius or Diameter cannot
* Local RBAC – 16 privilege levels, users can be restricted to specific contexts, command level authorization
* Emergency Recovery – needs to be standardized.  Customers will lock themselves out from the systems.
* Configurable MOTD – Message of the Day banners must be configurable, no default message provided
* Evil Packets - Directed broadcast, ICMP redirects, ICMP unreachables, ICMP mask reply messages, proxy arp, and source routing can be disabled on the host 

### Machine-to-Machine Signaling

* Transport Layer Security - All signaling protocols between machines can optionally be wrapped with transport layer security
* Not VPNs - Not re-creating a VPN any-to-any secure tunnel topology
* Control vs. Data Planes – different uses depending on where and for what purpose this type of control is being used
* Transport Primitives – IPSec, SSL, TLS, SSH and MD-5 hash using PSK


### Logging

* Fault Management - Network events are logged via Syslog or SNMP traps
* ACL Logging - ACL counters and logging (header recording)
* Packet sampling - to investigate attacks vs. promiscuous sniffing
* Debugging - Onboard extensive debugging capabilities used for troubleshooting security incidents
* Persistent Command Logging - keeps track of commands across power cycle

### Perimeter Security

* Flawed - No such concept as "trusted" any longer
* First Line - Still can be a useful first line of defense in a layered security model
* Unified Appliance - Product specific appliances are becoming features in unified perimeter security platforms eventually into IP routers and switches
* No Substitution - Never use perimeter devices in place of host based security
* Part of a solution – reseller/integrator status
* Products vs. Function – Makes people believe that a box can solve their security needs – thereby vendors can make a product and an industry around security

### Meet The Parasites

* Stateful packet/session inspection (Firewall) appliances
* Session Border Controller (Layer 5 firewall) appliances
* Virtual Private Networking (VPN) with IPSec/SSL concentrators
* Signature based Network Intrusion Prevention and Detection (NIPS/NIDS) Systems
* Network Behavior Anomaly Detection (NBAD) appliances
* Distributed Denial of Service (DDoS) Prevention appliances
* SPAM/SPIT (Spam over Internet Telephony) prevention appliances
* Anti-virus Detection appliances


### Security Questions

* What are you protecting against?
* What is the likelihood of the attack?
* Do you always need a perimeter device?
* What host based controls make sense?
* How are those controls configured?
* Will it affect performance or usability?
* Are you enabling or mandating security policy?
* Are you secure?