FINAL PENETRATION TESTING REPORT

Mediroza General Hospital

Networkwalks Cybersecurity Internship – Week 4

---

Project Information

Detail| Description
Project Title| Mediroza General Hospital – Penetration Testing
Organization| Networkwalks
Client| Mediroza General Hospital
Batch| B084
Week| Week 4
Assessment Type| Black-Box Penetration Testing
Target| https://medirozahospital.com
Duration| 5 Days
Testing Environment| Kali Linux

1. Executive Summary

This report presents the findings of a black-box penetration-testing assessment of Mediroza General Hospital's web application, conducted as part of the Networkwalks Cybersecurity Internship, Week 4, Batch B084.

The primary objective was to identify security weaknesses, assess the patient portal, examine PDF document protection, investigate exposed organizational information, and evaluate the potential impact of identified vulnerabilities.

The assessment covered reconnaissance, authentication testing, SQL injection assessment, patient PDF access, PDF encryption analysis, metadata inspection, and investigation of an exposed database backup.

Seven security findings were documented, including username enumeration, SQL injection in the patient login interface, insufficient protection of patient PDF documents, weak PDF passwords, sensitive metadata disclosure, directory listing, and exposure of confidential organizational information.

The assessment demonstrates how multiple weaknesses can combine to expose sensitive information and create significant risks for a healthcare organization.

2. Scope and Authorization

2.1 Target Information

Property| Details
Target Domain| medirozahospital.com
Target URL| https://medirozahospital.com
Application| Hospital Web Application
Assessment Type| Black-Box
Testing Platform| Kali Linux

2.2 Scope

The assessment covered:

- Public website reconnaissance.
- Patient portal authentication.
- Login input validation.
- Patient PDF document protection.
- PDF encryption assessment.
- PDF metadata analysis.
- Exposed directories and backup files.
- Staff and shareholder information exposure.

2.3 Rules of Engagement

- Testing was limited to the designated target domain.
- Social engineering was excluded.
- Denial-of-service testing was excluded.
- Testing outside the agreed scope was prohibited.
- Sensitive information was to be handled confidentially.

3. Testing Environment and Tools

3.1 Operating Environment

- Kali Linux
- Kali Linux Terminal
- Firefox Web Browser

3.2 Tools and Utilities

Tool| Purpose
WHOIS| Domain registration information
DIG| DNS enumeration
cURL| HTTP requests and web response analysis
Nmap| Network and TLS assessment
OpenSSL| SSL/TLS certificate inspection
Firefox| Web application testing
Grep| HTML and response analysis
Networkwalks Hash Calculator| PDF hash extraction
Networkwalks Password Cracker| PDF password assessment
John the Ripper wordlist| Wordlist-based PDF password assessment
qpdf| PDF decryption and document processing
ExifTool| PDF metadata extraction
wget| File retrieval
ChatGPT| SQL data organization and presentation

4. Methodology

The penetration-testing assessment was divided into four milestones.

1. Initial Access – Assessment of the patient portal and patient PDF access.
2. PDF Encryption Assessment – Examination of password protection on three PDF reports.
3. Deep Reconnaissance – Metadata analysis and investigation of exposed organizational information.
4. Final Reporting – Documentation of vulnerabilities, risk ratings, evidence, and remediation recommendations.

5. Milestone 1 – Initial Access

5.1 Reconnaissance

The initial reconnaissance phase examined the target website and its publicly accessible resources.

The robots.txt file contained the following directory entries:

- "/patient/"
- "/staff/"
- "/old/"

These entries provided useful reconnaissance information about application areas and directories requiring further assessment.

5.2 Patient Portal Identification

The patient portal was identified at:

"https://medirozahospital.com/patient/login.php"

The portal provides a login interface intended for accessing laboratory reports and patient results.

5.3 Username Enumeration

The login interface was assessed for differences in authentication error messages.

The application returned different responses for an unknown username and an existing username with an incorrect password.

Finding: Username Enumeration

Risk Rating: Medium

Impact: An attacker may identify valid usernames, making subsequent account-targeting attacks easier.

Recommendation: Use a generic authentication error message that does not disclose whether the username or password was incorrect.

5.4 SQL Injection

The login functionality was assessed for unsafe handling of user input.

The application returned a database SQL syntax error during the assessment. The documented solution reported that the login mechanism was vulnerable to SQL injection and that authentication could be bypassed.

Finding: SQL Injection – Login Bypass

Risk Rating: Critical

Impact: Authentication bypass may allow unauthorized access to restricted application functionality and sensitive patient reports.

Recommendation:

- Use prepared statements.
- Implement parameterized SQL queries.
- Validate and sanitize user input.
- Avoid exposing database errors to users.
- Conduct secure code reviews.

5.5 Patient PDF Access

Following the documented authentication-bypass test, the patient portal displayed three PDF reports.

The three designated files were:

1. "patient_report_1.pdf"
2. "patient_report_2.pdf"
3. "patient_report_3.pdf"

Finding: Insufficient Protection of Patient PDF Documents

Risk Rating: High

Impact: Sensitive patient documents may be exposed when application authentication and document-access controls are insufficient.

Recommendation:

- Store sensitive documents outside the public web root.
- Require server-side authorization for every document request.
- Apply patient-specific access permissions.
- Maintain access logs.
- Use appropriate document encryption.

6. Milestone 2 – PDF Encryption Assessment

6.1 Objective

The second milestone assessed the password protection applied to the three designated PDF reports.

The objective was to evaluate the strength of PDF passwords and determine whether weak password choices could compromise document confidentiality.

6.2 PDF Hash Assessment

The PDF reports were assessed using the Networkwalks Hash Calculator to obtain password-verification hashes.

The resulting hashes were evaluated using the Networkwalks Password Cracker and the supplied wordlists.

6.3 Assessment Results

PDF File| Result
patient_report_1.pdf| Password recovered
patient_report_2.pdf| Password recovered
patient_report_3.pdf| Password recovered using the supplied JTR wordlist

The third report was not matched using the initial built-in wordlist. The supplied JTR wordlist subsequently produced a match.

6.4 PDF Decryption

The documented assessment used qpdf to create an unlocked working copy of the third report for subsequent metadata inspection.

Finding: Weak PDF Password Protection

Risk Rating: High

Impact: Weak document passwords may allow unauthorized parties to recover access to protected PDF content.

Recommendations:

- Use strong, unique passwords.
- Avoid common or predictable passwords.
- Apply appropriate encryption settings.
- Protect passwords through secure distribution channels.
- Review document access and storage policies.

7. Milestone 3 – Deep Reconnaissance

7.1 PDF Metadata Analysis

The unlocked third PDF report was examined using ExifTool.

The metadata revealed two important fields:

Metadata Field| Observed Information
Author| j.malik
Comments| DB backup moved to /old before site migration, do not delete

This information provided a clue about an old database backup directory.

7.2 Directory Investigation

The "/old/" directory had already been identified during the initial reconnaissance through robots.txt.

The investigation documented directory listing enabled in this location.

The following database backup was identified:

"mediroza_db_backup_2019.sql"

Finding: Exposed Directory Listing and Forgotten Database Backup

Risk Rating: Critical

Impact: Publicly accessible database backups may expose sensitive application information and confidential organizational records.

Recommendations:

- Disable directory listing.
- Remove forgotten backup files from public web directories.
- Store backups in restricted locations.
- Apply access controls to backup storage.
- Establish regular backup-management procedures.

7.3 Database Information Analysis

The documented solution identified two relevant database tables:

- "staff"
- "shareholders"

The staff table contained organizational information, including:

- Staff names.
- Job titles.
- Departments.
- Monthly salaries.

The shareholders table contained:

- Shareholder names.
- Share percentages.
- Share classes.

These records represented sensitive organizational information requiring protection.

7.4 Metadata and Staff Record Correlation

The metadata author "j.malik" was correlated with the staff information identifying Jameel Malik as the IT Systems Administrator.

The metadata comment and the staff record together provided a documented connection to the forgotten database backup.

Finding: Exposure of Confidential Staff and Shareholder Information

Risk Rating: Critical

Impact: Exposure of salary and shareholder information may create privacy, financial, and organizational risks.

Recommendations:

- Restrict database backup access.
- Encrypt backups at rest.
- Apply least-privilege access controls.
- Remove confidential information from public directories.
- Monitor access to sensitive organizational records.

8. Consolidated Findings

The assessment documented seven security findings.

No.| Vulnerability| Location| Severity
1| Username Enumeration| Patient Login| Medium
2| SQL Injection – Login Bypass| Patient Login| Critical
3| Insufficient Patient PDF Access Protection| Patient Reports| High
4| Weak PDF Password Protection| PDF Reports| High
5| Sensitive PDF Metadata Disclosure| Patient Report 3| Medium
6| Directory Listing and Forgotten Backup| "/old/"| Critical
7| Confidential Staff and Shareholder Data Exposure| Database Backup| Critical

9. Overall Risk Assessment

The findings demonstrate several weaknesses affecting the confidentiality and security of the hospital's web application and associated information.

The most significant risks involve:

- Authentication bypass through SQL injection.
- Exposure of patient PDF reports.
- Public availability of a database backup.
- Disclosure of confidential organizational records.

The combination of these weaknesses increases the potential impact on patient privacy and organizational confidentiality.

10. Recommendations and Remediation

The following remediation actions are recommended.

10.1 Username Enumeration

- Display generic login error messages.
- Avoid revealing whether usernames exist.
- Apply account protection and monitoring.

10.2 SQL Injection

- Use prepared statements and parameterized queries.
- Validate input on the server.
- Avoid dynamic SQL construction using untrusted input.
- Disable detailed database error messages in production.

10.3 Patient PDF Access Control

- Keep confidential PDFs outside the public web root.
- Enforce authorization for each report request.
- Verify patient ownership before serving documents.
- Maintain audit logs.

10.4 PDF Encryption

- Use strong, unique passwords.
- Apply suitable encryption.
- Avoid common passwords.
- Protect password distribution.

10.5 PDF Metadata

- Remove unnecessary metadata before document distribution.
- Avoid storing internal notes or employee identifiers in patient documents.
- Review metadata during document-release procedures.

10.6 Database Backup Protection

- Disable directory listing.
- Remove backup files from public directories.
- Store backups in restricted locations.
- Encrypt sensitive backups.
- Review backup exposure regularly.

10.7 Organizational Information Protection

- Restrict access to staff and shareholder records.
- Apply least-privilege permissions.
- Monitor access to sensitive data.
- Establish secure data-retention procedures.

11. Evidence and Documentation

The following evidence should accompany the final submission.

No.| Evidence| Related Milestone
1| robots.txt reconnaissance| M1
2| Patient login interface| M1
3| Username enumeration results| M1
4| SQL injection assessment evidence| M1
5| Three designated PDF reports| M1
6| PDF hash assessment results| M2
7| PDF password assessment results| M2
8| PDF decryption verification| M2
9| PDF metadata output| M3
10| Exposed backup directory evidence| M3
11| Staff and shareholder data analysis| M3
12| Final findings and remediation| M4

12. Conclusion

The Mediroza General Hospital penetration-testing project examined weaknesses across authentication, document protection, metadata management, directory configuration, and database backup security.

The assessment documented seven findings with risk ratings ranging from Medium to Critical.

The findings demonstrate that weaknesses in different application components can combine to create significant security risks. In particular, insecure authentication, insufficient document protection, and publicly exposed backups can affect the confidentiality of healthcare and organizational information.

The recommended remediation measures focus on secure authentication, proper authorization, strong document encryption, metadata sanitization, and restricted backup storage.

This project provided practical experience in reconnaissance, web application security assessment, PDF encryption analysis, metadata inspection, database information review, and professional vulnerability reporting.

---

13. Project Details

Organization: Networkwalks
Internship: Cybersecurity Internship
Project: Mediroza General Hospital Penetration Testing
Week: 4
Batch: B084
Assessment Type: Black-Box Penetration Testing
Platform: Kali Linux


