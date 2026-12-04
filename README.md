# MEDIROZA-WEEK4-PENETRATION-TESTING
Week 4 Black-Box Web Application Security Assessment – Mediroza General Hospital | Networkwalks Internship | Batch B084 
Mediroza General Hospital – Penetration Testing Report

«Educational Project: Networkwalks Cybersecurity Internship – Week 4
Batch: B084
Assessment Type: Black-Box Web Application Penetration Testing
Target: Mediroza General Hospital
Report Classification: Educational Security Assessment»

---

Project Overview

Item| Details
Project| Networkwalks – Week 4 Penetration Testing
Client| Mediroza General Hospital
Assessment Type| Black-Box Web Application Assessment
Target Domain| "medirozahospital.com"
Testing Platform| Kali Linux
Duration| 5 Days
Batch| B083

Executive Summary

This project documents a security assessment of the Mediroza General Hospital web application as part of the Networkwalks Cybersecurity Internship.

The assessment focused on publicly accessible application components, web technologies, DNS configuration, TLS security, HTTP security headers, and the patient and staff login interfaces.

Initial reconnaissance identified the patient portal, staff login page, CMS version information, and several security configuration observations.

Further authenticated testing and report-access verification require the hospital-approved access procedure. No successful login bypass or retrieval of confidential patient records is claimed in this report.

Scope and Methodology

In Scope

- Public website reconnaissance.
- DNS and WHOIS information gathering.
- Web server and technology identification.
- TLS configuration assessment.
- HTTP security-header review.
- Patient portal inspection.
- Staff login interface inspection.
- Documentation of security observations.

Out of Scope

- Denial-of-service testing.
- Social engineering.
- Testing unrelated domains or systems.
- Publishing confidential patient information.
- Publishing passwords, tokens, or private records.

Methodology

The assessment followed these stages:

1. Information gathering and reconnaissance.
2. DNS and domain analysis.
3. Web server identification.
4. TLS and HTTP security assessment.
5. Patient portal inspection.
6. Staff portal inspection.
7. Security findings documentation.
8. Risk assessment and remediation recommendations.

Tools Used

Tool| Purpose
Kali Linux| Penetration-testing environment
WHOIS| Domain registration information
DIG| DNS record enumeration
CURL| HTTP requests and response inspection
Nmap| TLS cipher assessment
OpenSSL| SSL/TLS certificate inspection
Firefox| Web application inspection
Grep| HTML and response analysis
ExifTool| PDF metadata inspection, when approved reports are available
qpdf| PDF encryption assessment, when approved reports are available

Reconnaissance Results

1. Domain Information

- Domain: "medirozahospital.com"
- Registrar: NameCheap
- DNS Provider: Namecheap Hosting
- DNSSEC: Unsigned
- Domain registration information: Privacy protected

2. DNS Information

Record| Observed Value
A| "199.188.201.16"
NS| "dns1.namecheaphosting.com"
NS| "dns2.namecheaphosting.com"
MX| Jellyfish hosting mail servers
SPF| SPF TXT record observed

3. Web Server Information

Property| Observation
HTTP Status| 200 OK
Web Server| LiteSpeed
Application Technology| PHP
PHP Version Header| 8.2.36
CMS| Mediroza CMS 1.4.2
Protocol| HTTP/2

4. SSL/TLS Assessment

The TLS certificate inspection showed:

- Certificate subject: "medirozahospital.com"
- Issuer: SSL.com TLS Issuing RSA CA R1
- TLS 1.2 supported
- TLS 1.3 supported
- Strong AES-GCM and ChaCha20-Poly1305 cipher suites observed.
- Some CBC cipher suites were also enabled.

Observation: The TLS configuration supports modern protocols, but the enabled CBC cipher suites should be reviewed.

Security Findings Summary

No.| Finding| Preliminary Rating
1| Missing security headers in homepage response| Low / Informational
2| CMS version information disclosure| Low
3| Session cookie hardening observations| Informational
4| Publicly discoverable login interfaces| Informational
5| CSRF protection requires further verification| Needs verification
6| TLS CBC cipher suites enabled| Low

These are preliminary observations, not confirmed exploitable vulnerabilities.

Detailed Findings

Finding 1 – Security Headers

Observation:

The inspected homepage response did not show the following headers:

- Strict-Transport-Security
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy

Potential Impact:

Missing security headers may reduce browser-side protection against certain web attacks.

Recommendations:

- Configure an appropriate Content-Security-Policy.
- Enable Strict-Transport-Security.
- Configure X-Content-Type-Options.
- Apply suitable clickjacking protection.
- Configure a suitable Referrer-Policy.

Finding 2 – CMS Version Disclosure

Observation:

The public HTML source disclosed:

"Mediroza CMS 1.4.2"

Potential Impact:

Technology and version information can help attackers identify potentially relevant weaknesses.

Recommendations:

- Remove unnecessary version information from public HTML.
- Keep CMS components updated.
- Perform regular vulnerability assessments.

Finding 3 – Session Cookie Configuration

Observation:

The patient login response included a PHP session cookie with the Secure attribute.

The HttpOnly and SameSite attributes were not observed in the inspected response.

Potential Impact:

Insufficient cookie protection may increase the risk of session exposure or cross-site request issues.

Recommendations:

- Enable HttpOnly.
- Configure an appropriate SameSite policy.
- Retain Secure for HTTPS sessions.
- Review session expiration and regeneration.

Finding 4 – Public Login Interfaces

Observation:

Two separate login interfaces were identified:

- Patient Portal: "/patient/login.php"
- Staff Login: "/staff/login.php"

Both forms use POST requests and accept username and password fields.

Potential Impact:

Public login interfaces are expected application components. Their authentication and authorization controls require further assessment.

Recommendations:

- Apply secure password handling.
- Implement rate limiting and account protection.
- Use appropriate multi-factor authentication.
- Enforce server-side authorization.

Finding 5 – CSRF Protection Requires Verification

Observation:

No hidden CSRF token was visible in the inspected patient login HTML form.

Potential Impact:

If CSRF protection is absent, certain application actions may be vulnerable to cross-site request forgery.

Recommendations:

- Implement server-side CSRF token validation where required.
- Use appropriate SameSite cookie settings.
- Verify protection through approved testing.

Finding 6 – TLS Cipher Configuration

Observation:

TLS 1.2 and TLS 1.3 were supported. Some CBC cipher suites were also observed.

Potential Impact:

Legacy cipher suites may provide weaker security than modern authenticated-encryption alternatives.

Recommendations:

- Prefer AES-GCM and ChaCha20-Poly1305.
- Review and disable unnecessary legacy cipher suites.
- Regularly review TLS configuration.

Patient Portal Assessment

The publicly accessible patient portal was inspected.

Portal URL:

"https://medirozahospital.com/patient/login.php"

Observed form properties:

Property| Value
Method| POST
Action| login.php
Username Field| username
Password Field| password
Password Type| password
Autocomplete| off

No report IDs or PDF download links were visible in the unauthenticated page.

Further testing of report authorization and retrieval requires the approved hospital access procedure.

Risk Assessment

Severity| Preliminary Findings
Critical| 0
High| 0
Medium| 0
Low / Informational| 5
Requires Verification| 1

These ratings are preliminary and should be updated if further testing confirms additional vulnerabilities.

Remediation Roadmap

Priority| Recommendation
1| Review patient portal authentication and authorization
2| Improve session cookie security
3| Configure missing HTTP security headers
4| Remove unnecessary CMS version disclosure
5| Review TLS cipher configuration
6| Verify CSRF protection
7| Conduct follow-up security assessment

Disclaimer

This repository is an educational security assessment prepared for the Networkwalks Cybersecurity Internship.

Testing must remain within the agreed authorization and scope. Confidential patient records and sensitive hospital information must not be published in a public repository.

---

Project: Networkwalks Cybersecurity Internship
Week: 4
Batch: B084
Platform: Kali Linux
Assessment: Mediroza General Hospital
