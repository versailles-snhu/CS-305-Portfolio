# CS 305 Software Security Portfolio

## Client Summary & Software Requirements
My client was Artemis Financial, a financial consulting, savings, and retirement planning firm transitioning its customer-facing tools onto a modernized web application platform. Because the company handles sensitive client financial records and personally identifiable information, they needed to secure data in transit over HTTPS, verify file integrity using cryptographic checksums, validate user inputs, and remediate vulnerabilities in third-party open-source dependencies to maintain client trust and regulatory compliance.

## Finding Vulnerabilities & The Value of Secure Coding
I did well combining line by line manual code reviews with automated OWASP Dependency-Check scans to uncover both application level flaws, such as hardcoded database credentials, unvalidated REST inputs, and plaintext HTTP traffic, and outdated transitive dependencies. Coding securely is essential because it prevents costly data breaches, protects customer privacy, and supports compliance with financial regulations like GLBA and PCI DSS while safeguarding the company’s reputation and operational stability.

## Challenging and Helpful Parts of the Vulnerability Assessment
The most challenging part of the assessment was configuring the OWASP Dependency Check Maven plugin and reviewing hundreds of transitive CVE findings to distinguish genuine security risks from false positives. The most helpful part was using the Vulnerability Assessment Process Flow Diagram alongside a structured manual code review checklist, which made it much easier to map architectural weaknesses to specific security areas and remediation steps.

## Increasing Layers of Security & Future Mitigation Decisions
I increased layers of security by generating a 2,048-bit RSA key pair and self signed X.509 certificate (`keystore.jks`), configuring `application.properties` to enforce HTTPS/TLS on port `8443`, and implementing a SHA-256 checksum endpoint (`/hash`) in Spring Boot using Java’s `MessageDigest` API. In future projects, I will use threat modeling, OWASP Top 10 standards, NIST cryptographic guidelines, and automated dependency scanning to prioritize high-severity vulnerabilities and choose effective mitigations.

## Ensuring Functionality & Security After Refactoring
After refactoring the application, I ran the Spring Boot server and functional unit tests (`./mvnw test`) to confirm clean compilation with zero runtime errors, and verified in the browser that `https://localhost:8443/hash` loaded securely over HTTPS with the expected SHA-256 output. I then re-ran the OWASP Dependency-Check static scan to confirm that my refactored code introduced zero new security vulnerabilities.

## Helpful Resources, Tools, and Coding Practices
The most helpful tools and practices from this course were Java’s `MessageDigest` and `StandardCharsets` libraries for SHA-256 hashing, `keytool` for generating X.509 certificates and keystores, OWASP Dependency-Check with `suppression.xml` for auditing and filtering third party vulnerabilities, and externalizing sensitive configuration properties rather than hardcoding secrets in source code.

## Artifacts to Show Future Employers
I would show future employers my **Artemis Financial Practices for Secure Software Report** (`CS305 - Project Two Report.docx`) alongside this GitHub repository, as they demonstrate my ability to configure SSL/TLS encryption, implement SHA-256 cryptographic hashing in Java, execute static vulnerability testing, and clearly communicate security remediation plans.
