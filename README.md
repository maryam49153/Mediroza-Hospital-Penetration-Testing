# Mediroza-Hospital-Penetration-Testing
A documented cybersecurity assessment covering web application entry points, PDF security analysis, metadata inspection, risk assessment, and remediation recommendations using Kali Linux tools
Mediroza General Hospital – Penetration Testing Project

enetration Testing Assessment Report

Mediroza General Hospital

NetworkWalks | Week 04 | Cybersecurity & Ethical Hacking

1. Project Information

Field

Details

Project

Web Application Penetration Testing

Client

Mediroza General Hospital

Target

https://medirozahospital.com

Assessment Type

Black-Box Web Application Assessment

Duration

5 Days

Program

NetworkWalks

Project Week

Week 04

Report Status

Complete report structure — evidence should match attached screenshots

2. Disclaimer and Authorisation

This documentation has been prepared for the NetworkWalks Week 04 educational penetration-testing project.

All assessment activities must remain within the boundaries of the written authorisation and approved training environment. Testing outside the agreed scope, social engineering, denial-of-service activities, or access to unrelated systems is excluded.

This report is intended for educational and authorised project review only. Sensitive patient, employee, identity, salary, and company ownership information must not be disclosed in a public repository.

3. Executive Summary

The purpose of this assessment was to review the security of the Mediroza General Hospital web application and understand how weaknesses in application access controls, document protection, file metadata, and server configuration can affect confidentiality.

The project was divided into four milestones:

M1 — Initial Access: Review of exposed application entry points and access-control behaviour.

M2 — Document Security Analysis: Examination of the supplied PDF documents and their protection mechanisms.

M3 — Critical Data Exposure: Review of document properties and potential information-disclosure indicators.

M4 — Reporting: Documentation of observations, risk levels, and security recommendations.

The assessment highlights why authentication controls, secure document handling, metadata management, and backup-storage practices are important for a healthcare environment.

The final severity of each finding must be based on reproducible evidence from the authorised lab environment.

4. Scope of Assessment

In Scope

Approved target web application.

Publicly accessible application pages.

Patient and staff portal entry points.

Security observations from the supplied training documents.

PDF document properties and encryption information.

Security documentation and recommendations.

Out of Scope

Social engineering.

Denial-of-service testing.

Unauthorised access to unrelated systems.

Publication of confidential personal information.

Testing beyond the written project authorisation.

5. Methodology

The assessment followed a structured process:

Reconnaissance and identification of application entry points.

Review of accessible pages and authentication behaviour.

Examination of supplied document files.

Inspection of document properties and security settings.

Evaluation of potential information-disclosure risks.

Risk classification and remediation planning.

Preparation of the final technical report.

6. Tools and Technologies

Tool

Assessment Purpose

Kali Linux

Security assessment environment

Web Browser

Manual application review

cURL

HTTP response and page inspection

WhatWeb

Web technology identification

WHOIS

Domain registration information

nslookup

DNS information

ExifTool

Document metadata inspection

pdfinfo

PDF document properties

qpdf

PDF encryption and document information

Wireshark

Network traffic analysis where authorised

Text Editor

Evidence notes and report preparation

7. Technical Assessment and Findings

7.1 M1 — Initial Access Assessment

Objective

The first milestone focused on identifying the application's publicly visible entry points and reviewing the access-control behaviour of the available login interfaces.

Areas Reviewed

Public application pages.

Patient portal entry point.

Staff portal entry point.

Login form behaviour.

Authentication-related error handling.

General application information exposure.

Observation 1: Application Entry Points

The application provides separate interfaces for patient and staff access. These interfaces should enforce appropriate authentication and role-based access controls.

Security Consideration: Login interfaces should not disclose unnecessary information about registered accounts or internal application structure.

Observation 2: Authentication Error Handling

Authentication error messages should be reviewed to ensure they do not reveal whether a particular account exists.

Potential Risk: Detailed error responses may help an unauthorised party understand the application's account-validation behaviour.

Recommendation: Use a consistent authentication error message and apply appropriate rate limiting and monitoring.

M1 Result

The initial-access milestone documents the application's visible entry points and authentication-related observations. Any claim of successful restricted access must be supported by the authorised lab evidence attached to this section.

7.2 M2 — PDF Document Security Analysis

Objective

The second milestone focused on examining the three supplied PDF documents and understanding their encryption settings, document properties, and protection mechanisms.

Documents Reviewed

Document

Type

Review

patient_report_1.pdf

Sample PDF

Encryption and properties

patient_report_2.pdf

Sample PDF

Encryption and properties

patient_report_3.pdf

Sample PDF

Encryption and properties

Analysis Areas

PDF encryption status.

Encryption algorithm information.

Document permissions.

Metadata availability.

Document accessibility.

Differences between the three sample files.

Observation 1: PDF Encryption

The supplied documents were reviewed to identify whether encryption was enabled and what security information was available through document inspection.

Security Consideration: Encryption alone does not guarantee confidentiality. Password quality, key management, access permissions, and secure distribution are also important.


Observation 2: Document Properties

The PDF properties were examined to identify document titles, authorship fields, creators, producers, and other available metadata.

Security Consideration: Document properties may unintentionally disclose internal software information or administrative details.


M2 Result

The three supplied sample PDFs were included in the document-security review. The report records their encryption and metadata observations without publishing passwords or confidential document contents.

7.3 M3 — Critical Data Exposure Assessment

Objective

The third milestone focused on examining the supplied document evidence for information-disclosure indicators and assessing the potential impact of exposed internal information.

Areas Reviewed

PDF metadata.

Document author and creator fields.

Custom metadata availability.

Internal comments, where accessible in the authorised sample files.

References to internal storage or backup locations.

Potential risks associated with publicly accessible backups.

Observation 1: Metadata Information

Document metadata can contain information that is not immediately visible when opening a file in a standard PDF viewer.

Examples of metadata fields include:

Document author.

Document title.

Software used to generate the file.

Creation and modification details.

Custom metadata fields.

Potential Risk: Internal information may be disclosed unintentionally when documents are distributed without metadata review.

Observation 2: Internal Information Disclosure

References to internal storage locations or backup resources should be treated as security-sensitive information.

Potential Risk: Poorly protected backup locations may expose organisational information, application configuration, or database-related material.

Observation 3: Backup Security

Database backups should never be stored in publicly accessible application directories. Backup files should be protected through access restrictions, secure storage, and appropriate retention policies.

M3 Result

The milestone documents metadata-related observations and the security implications of exposed internal resources. Any specific backup exposure or confidential-data access must be confirmed using authorised lab evidence. No personal records are reproduced in this report.

7.4 M4 — Reporting and Risk Assessment

Objective

The final milestone consolidates the assessment observations into a professional report, assigns risk levels, and provides practical remediation recommendations.

Findings Register

ID

Finding

Potential Impact

Risk

F-01

Detailed authentication error messages

Account information disclosure

Medium

F-02

Inadequate input-handling controls

Application security compromise

Critical 

F-03

Weak document protection

Unauthorised document access

High 

F-04

Sensitive PDF metadata

Internal information disclosure

Medium

F-05

Insecure backup storage

Exposure of organisational information

Critical 

F-06

Missing backup access restrictions

Unauthorised file access

High 

Risk ratings are provisional until each finding is matched with reproducible evidence from the authorised environment.

Risk Classification

Severity

Description

Critical

Could result in major unauthorised access or exposure of highly sensitive information

High

Could significantly affect confidentiality, integrity, or availability

Medium

Could disclose useful information or weaken security controls

Low

Limited impact or minor configuration weakness

Informational

Security observation without a demonstrated direct vulnerability

8. Recommendations and Remediation

8.1 Authentication Security

Use consistent login error messages.

Apply rate limiting to authentication requests.

Enforce secure session management.

Review access permissions regularly.

8.2 Input Validation

Use parameterised database queries.

Validate input on the server side.

Avoid constructing database queries through direct user-input concatenation.

Apply secure coding practices.

8.3 PDF Document Protection

Use strong and unique document-protection credentials where required.

Apply appropriate access permissions.

Store sensitive documents outside publicly accessible directories.

Review document-sharing procedures.

8.4 Metadata Management

Remove unnecessary metadata before distributing documents.

Review author, creator, and custom metadata fields.

Establish a secure document-generation process.

8.5 Backup Security

Keep database backups outside the public web directory.

Disable directory browsing.

Restrict access to backup resources.

Encrypt backups and protect their keys.

Apply a secure backup-retention policy.

8.6 Continuous Security Review

Conduct periodic vulnerability assessments.

Review application access controls.

Monitor suspicious authentication activity.

Maintain updated software and security configurations.

9. Evidence Management

Screenshots should be added to the repository using the following structure.

Evidence ID

Screenshot

M1-01

Application entry points

M1-02

Authentication review

M2-01

PDF encryption information

M2-02

PDF properties

M3-01

Metadata inspection

M3-02

Information-disclosure observation

M3-03

Backup security observation

M4-01

Final findings registerenetration Testing Assessment Report


 Project Note

This repository contains the written documentation and sanitised evidence for the NetworkWalks Week 04 educational project. Screenshots are added separately and should correspond to the observations documented in this report.

 Conclusion

The Mediroza General Hospital assessment demonstrates the importance of securing web application authentication, protecting sensitive documents, managing metadata, and storing backups safely.

The four project milestones provide a structured approach to reviewing application entry points, examining document security, identifying potential information-disclosure risks, and preparing remediation guidance.

The most important security improvements are strong authentication controls, secure input handling, appropriate document protection, metadata sanitisation, and restricted backup storage.


