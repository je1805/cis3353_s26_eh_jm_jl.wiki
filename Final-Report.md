# Final Report

## Abstract
This document provides a comprehensive summary of the vulnerability findings and remediation outcomes from the CIS 3353 Secure Coffee Shop Security Lab. It details the initial security posture of the containerized web application, analyzes the exploits demonstrated during the testing phase, and evaluates the effectiveness of the defensive controls deployed, specifically the Wazuh SIEM and active response integration. The objective of this report is to formalize the educational outcomes and demonstrate the practical application of defense-in-depth principles.

## 1. Introduction
The objective of the Secure Coffee Shop Security Lab was to simulate a vulnerable web application environment and implement an automated incident response pipeline. The project involved deploying a containerized web service ("Jokopi"), subjecting it to a battery of penetration testing techniques, and securing the infrastructure using an intrusion detection system and automated firewall policies.

## 2. Vulnerability Analysis
During the offensive phase of the project, several critical vulnerabilities were identified and exploited within the target application:

* **Injection Flaws:** The application failed to sanitize user inputs, permitting SQL injection attacks that compromised backend database integrity. This vulnerability allowed unauthorized data retrieval and authentication bypass.
* **Cross-Site Scripting (XSS):** Persistent XSS vulnerabilities were present in the application's review mechanism, demonstrating the risk of malicious script execution within the context of other users' sessions.
* **Authentication Weaknesses:** The administrative interface lacked rate limiting and account lockout mechanisms, rendering it susceptible to brute-force credential attacks.
* **Path Traversal:** Insufficient access controls allowed directory traversal attacks, exposing sensitive server-side files to unauthorized viewing.

These vulnerabilities map directly to the Open Web Application Security Project (OWASP) Top 10 categories, including Injection and Broken Access Control.

## 3. Defensive Implementation and Remediation
Following the vulnerability analysis, defensive measures were implemented to monitor, detect, and mitigate active threats against the application.

### 3.1 Intrusion Detection and Logging
A Wazuh Security Information and Event Management (SIEM) manager was deployed to aggregate logs across the containerized environment. Custom detection rules were authored to identify specific attack signatures associated with the demonstrated exploits, including SQL syntax anomalies and high-frequency authentication failures.

### 3.2 Automated Incident Response
An active response pipeline was configured to dynamically mitigate threats without manual intervention. Upon detecting a high-severity event (e.g., a brute-force threshold violation or a confirmed SQL injection attempt), the Wazuh manager orchestrated an automated response to drop all network traffic originating from the offending IP address.

### 3.3 Evaluation of Defensive Controls
The implementation of the SIEM and active response pipeline successfully neutralized the attack vectors during subsequent testing. The automated firewall policies demonstrated a time-to-mitigation of less than five seconds, effectively stopping denial-of-service and brute-force attempts before service degradation occurred.

## 4. Conclusion
The Secure Coffee Shop Security Lab successfully demonstrated the lifecycle of identifying, exploiting, and mitigating vulnerabilities within a web application environment. The deployment of an automated incident response system highlighted the necessity of real-time monitoring and dynamic defense mechanisms in modern infrastructure. The project fulfilled the core educational objectives aligned with the CompTIA Security+ SY0-701 domains, specifically regarding threat mitigation and security operations.

## References
* CompTIA. (2023). *CompTIA Security+ SY0-701 Certification Exam Objectives*.
* OWASP Foundation. (2021). *OWASP Top 10:2021*. https://owasp.org/Top10/
* Wazuh, Inc. (2024). *Wazuh Documentation*. https://documentation.wazuh.com/
