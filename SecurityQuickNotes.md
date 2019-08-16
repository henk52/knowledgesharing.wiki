# Introduction


* SDLC - Secure Development Life Cycle
  * Requirements stage:
    * ID security and compliance objectives
    * Establish security standards
    * Perform risk assessments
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
* SAMM - Software A Maturity Model (OWASP)
* BSIMM -  (leasons learned)
* SSF Software security 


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

