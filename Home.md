Cybersecurity Basics

What is cybersecurity? This is the practice of protecting a system and its data from unauthorized access.

CIA triad

- Confidentiality: Only authorized people can access data (IAM, principle of least privilege)
- Integrity: Data is not tampered with. (Hashing)
- Availability: Data is available whenever it is needed. (Anti-DDOS systems)
- Non repudiation: Logging. Changes made to data should be traceable and whoever made the change should not be able to deny it.
- Authentication: Verifying a users credentials and making sure they can only access the resources they should.

Types of attacks
- Malware: Malicious software e.g viruses (they don't self propagate), worms (self propagate), spyware (spy on your activities), ransomware
- Phishing: This is the act of using emails to trick unsuspecting individuals to give out information (spear-phishing targets executives)
- MItM: An attacker eavesdrops during a session, alters the messages being sent.
- DOS: Overwhelming a system with much more traffic than it can handle
- SQLi: Web-based attacks targeting vulnerabilities




Application Security

Application security is the practice of making software secure by design, development, and deployment. It focuses on finding, fixing, and preventing security vulnerabilities in software applications.

OWASP Top 10

Broken Access Control

This is the number 1 on the OWASP 10. It simple terms, it refers to users having access outside of what was intended. Examples:

1. A user being able to access another users account by simply changing the user id (IDOR).
2. Accessing an admin page without being an Admin.

How to fix:
1. Deny all requests by default and enforce principle of least privilege
2. Include checks to verify if the resource belongs to the current user.
3. Avoid using '*' for CORS settings, instead, specify which sites you want to allow to access your server.

Cryptographic Failures

This refers to the use of no encryption or deprecated encryption or hashing standards. Examples:

1. Using no encryption during data in transit and at rest.
2. Using outdated hashing standards (SHA1, MD5)
3. Hardcoding credentials

How to prevent
1. Use strong cryptographic and hashing algorithms (SHA 256)
2. Use HTTP + TLS with forward secrecy (HTTPS)
3. Use secure cookies
4. Use salting when storing passwords at rest.

Injection

Injection is a broad class of security vulnerabilities where untrusted input is inserted ("injected") into a program in such a way that it alters the intended behavior of that system. The system treats the input as a command or query

Types of injection:
1. SQL/No SQL injection
2. XSS

SQLi
This is a vulnerability where an attacker manipulates a SQL query to modify or dump data from the DB (login, retrieve sensitive information) etc

XSS
This is a vulnerability where an attacker is able to inject javascript directly into a website viewed by others.

Types:
1. Stored: Stored in
2. Reflected
3. DOM based

How to mitigate injection attacks.
1. Do not trust user supplied or client side inputs (input sanitization, parameterized queries)
2. Use CSP
3. Use secure frameworks (React, Angular)

Insecure Design






