# PENETRATION_TESTING_REPORT_WEEK_4

# WEB APPLICATION PENETRATION TESTING REPORT

### Black-Box Penetration Testing

**W4-PM-FINAL | CYBERSECURITY | NETWORKWALKS**

| Field | Details |
|---|---|
| Pentester Name | Nandhita Mahato |
| Program | NetworkWalks Cybersecurity Internship |
| Batch | B084 |
| Module | Week 4 – Black-Box Penetration Testing |
| Target | Mediroza General Hospital |
| Operating System | Kali Linux |
| Virtual Environment | Oracle VirtualBox |
| Assessment Type | Black-Box Web Application Penetration Testing |
| Milestones | M1, M2, M3 and M4 |

---

# 1. LIABILITY DISCLAIMER

This project was conducted as part of the NetworkWalks Cybersecurity Internship for educational and practical learning purposes.

The activities documented in this repository were performed within the scope and instructions of the training assignment.

The techniques and tools discussed in this report are intended for authorised security testing and educational purposes only.

Sensitive patient information, personal records, passwords, session tokens, and confidential database contents are not included in this public documentation.

# 2. INTRODUCTION

This report documents the practical activities performed during Week 4 of the NetworkWalks Cybersecurity Internship.

The assignment focused on black-box penetration testing of the Mediroza Hospital web application.

The assessment involved identifying exposed resources, examining web application functionality, investigating input-handling behaviour, retrieving the three designated PDF reports, analysing PDF encryption, performing password recovery, and investigating an exposed database backup.

The project was divided into four milestones:

- **M1 – Website Attack:** Identify web application entry points and retrieve three designated patient laboratory report PDFs.
- **M2 – PDF Decryption:** Analyse PDF encryption and perform authorised password recovery.
- **M3 – Database Exposure:** Investigate exposed staff and shareholder database information.
- **M4 – Final Documentation:** Prepare a professional penetration-testing report with findings, evidence, risks, and recommendations.

# 3. TOOLS AND TECHNOLOGIES USED

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration-testing environment |
| WHOIS | Domain registration information gathering |
| WhatWeb | Web technology fingerprinting |
| cURL | HTTP requests, responses, and header inspection |
| Burp Suite Community Edition | HTTP request and response analysis |
| Gobuster | Directory and resource discovery |
| ExifTool | PDF metadata extraction |
| qpdf | PDF encryption inspection and decryption |
| John the Ripper / PDF password recovery tools | Offline password recovery |
| SHA-256 | File integrity verification |
| xdg-open | Opening decrypted PDF documents |
| Oracle VirtualBox | Virtualised testing environment |

# 4. METHODOLOGY AND ACTIVITIES PERFORMED

## 4.1 Footprinting and Reconnaissance

The first phase involved collecting information about the target domain.

WHOIS was used to gather domain registration information. WhatWeb was used to identify technologies associated with the target web application.

cURL was used to inspect HTTP response headers and understand the server's responses.

These activities helped establish an initial understanding of the target web application.

### Screenshot Evidence

![WHOIS Information](who_is.png)

![cURL Headers](curl_I.png)

![cURL Response](curl_s.png)

## 4.2 Web Application Assessment Using Burp Suite

Burp Suite Community Edition was used to intercept and analyse HTTP requests and responses exchanged between the browser and the target web application.

The HTTP History feature was used to examine the communication between the client and server.

The patient portal, login functionality, and user-input handling were investigated as part of the web application assessment.

### Screenshot Evidence

![Burp Suite](burpsuite.png)

![HTTP History](http_history.png)

## 4.3 SQL Injection Testing

SQL injection testing was performed to investigate whether user-controlled input could affect the application's database queries.

Burp Suite was used to examine and modify HTTP requests during the testing process.

The application was assessed for improper handling of user input and potential SQL injection behaviour. The identified SQL injection finding was documented as part of the web application security assessment.

### Screenshot Evidence

![SQL Injection Testing](sql_injection.png)

![SQL Injection Additional Evidence](sql_injection_page1.png)

## 4.4 Patient Portal and PDF Report Retrieval – M1

The patient-related directories and application entry points were investigated during M1.

The assessment involved examining the patient directory, reports directory, login page, and related application resources.

Three designated patient laboratory report PDFs were successfully retrieved as part of the assigned exercise.

These files were subsequently used for the PDF encryption and password-recovery activities in M2.

### Screenshot Evidence

![Patient Directory](patient_index.png)

![Patient Report 1](patient%20report1.png)

![Patient Report 2](patient%20report2.png)

![Patient Report 3](patient%20report3.png)

## 4.5 PDF Encryption Analysis and Password Recovery – M2

The three retrieved PDF reports were examined to identify their encryption status and protection mechanisms.

PDF analysis tools were used to inspect the files and investigate their encryption.

During the password-recovery process, the initially available wordlist was insufficient to recover the required passwords.

An additional wordlist provided through NetworkWalks was downloaded and used for the authorised offline password-recovery exercise.

Using the additional wordlist, the required password recovery was successfully completed.

The final Report 3 workflow included:

1. Identifying the PDF file location.
2. Inspecting PDF encryption using qpdf.
3. Performing offline password recovery using the additional NetworkWalks wordlist.
4. Recovering the required password.
5. Decrypting Report 3 using qpdf.
6. Saving an unlocked copy as `report3_open.pdf`.
7. Opening the decrypted PDF using `xdg-open`.
8. Extracting and examining PDF metadata using ExifTool.
9. Calculating SHA-256 hashes for file integrity documentation.

### Screenshot Evidence

![PDF Encryption Analysis](qpdf.png)

![Additional Wordlist](wordlist.png)

![PDF Metadata Extraction](exiftool.png)

![Report Hash](report1_hash.png)

## 4.6 Exposed Database Backup Investigation – M3

During the assessment, an exposed database backup was identified within an accessible directory.

The database backup file was downloaded and examined as part of the assigned investigation.

The SQL backup contained database structures associated with staff and shareholder information.

The investigation focused on identifying the exposed database tables and understanding the categories of information stored within them.

The discovery demonstrated the risks associated with storing database backups in publicly accessible web directories.

Sensitive personal records and confidential information have intentionally been excluded from this repository.

### Screenshot Evidence

![Database Backup](mediroza_db.png)

![Database Backup Additional Page](mediroza_db_page2.png)

![Shareholder Database Information](mediroza_shareholders.png)

# 5. SECURITY FINDINGS AND RISK ANALYSIS

The following table summarises the security issues investigated and identified during the assessment.

| No. | Finding | Potential Impact | Risk |
|---|---|---|---|
| 1 | Information disclosure through reconnaissance | May help attackers understand the target infrastructure | Low |
| 2 | Exposed web application directories | May disclose application resources and unintended files | High |
| 3 | SQL Injection vulnerability | May allow unauthorised database access or manipulation, depending on demonstrated impact | High |
| 4 | Exposed database backup | May disclose internal database structures and sensitive information | Critical |
| 5 | Patient report exposure | May result in unauthorised access to confidential documents if access controls are inadequate | Critical |
| 6 | Weak PDF password protection | May allow offline password recovery using suitable wordlists | Medium |

**Note:** Risk ratings represent potential severity and should be finalised according to the verified evidence and actual impact demonstrated during testing.

# 6. RECOMMENDATIONS

Based on the observations made during the assessment, the following security improvements are recommended:

1. **Secure sensitive directories:** Disable public directory listing and restrict access to internal application resources.
2. **Protect database backups:** Never store database backup files in publicly accessible web directories.
3. **Prevent SQL injection:** Use parameterised queries, prepared statements, and proper server-side input handling.
4. **Strengthen access controls:** Ensure patient reports and confidential documents are accessible only to properly authorised users.
5. **Improve password security:** Use strong passwords and appropriate encryption for confidential PDF documents.
6. **Review server configuration:** Disable unnecessary information disclosure and remove exposed backup files.
7. **Monitor sensitive resources:** Regularly audit application directories and publicly accessible files.
8. **Conduct periodic security assessments:** Perform authorised penetration testing and vulnerability assessments to identify weaknesses before they are exploited.

# 7. CONCLUSION

The Week 4 Black-Box Penetration Testing assignment provided practical experience in identifying and analysing web application security weaknesses.

The assessment involved domain reconnaissance, HTTP request analysis, web application testing, SQL injection testing, patient report retrieval, PDF encryption analysis, offline password recovery, and exposed database investigation.

Practical experience was gained using Kali Linux, Burp Suite Community Edition, WHOIS, cURL, qpdf, ExifTool, and file hashing techniques.

The PDF password-recovery exercise demonstrated the importance of selecting appropriate wordlists when performing authorised offline password testing.

The exposed database backup investigation highlighted the security risks associated with improperly stored database files and the importance of protecting confidential information.

Overall, this project strengthened my practical understanding of black-box penetration testing, web application security, information disclosure, document encryption, and professional security documentation.

# 8. SCREENSHOT EVIDENCE DIRECTORY

All screenshots are uploaded directly into the root directory of this GitHub repository.

| Category | Screenshot Files |
|---|---|
| Reconnaissance | `who_is.png`, `whoispage2.png`, `curl_I.png`, `curl_s.png` |
| Web Application Assessment | `burpsuite.png`, `http_history.png` |
| SQL Injection | `sql_injection.png`, `sql_injection_page1.png` |
| Patient Portal and Reports | `patient_index.png`, `patient report1.png`, `patient report2.png`, `patient report3.png` |
| PDF Analysis | `qpdf.png`, `wordlist.png`, `exiftool.png`, `report1_hash.png` |
| Database Investigation | `mediroza_db.png`, `mediroza_db_page2.png`, `mediroza_shareholders.png` |

# 9. PROJECT DETAILS

**Program:** NetworkWalks Cybersecurity Internship  
**Batch:** B084  
**Week:** 04  
**Project:** Black-Box Web Application Penetration Testing  
**Environment:** Kali Linux on Oracle VirtualBox  

**Submitted by:** Nandhita Mahato

---

                                                                *End of Report*
