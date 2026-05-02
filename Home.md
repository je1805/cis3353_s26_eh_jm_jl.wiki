# ☕ Secure Coffee Shop Security Lab

**Task Tracking:**
- **Size:** S
- **Assignee:** Project Lead

---

## Navigation / Table of Contents

**Project Documentation**
* **[Home](Home)**: Executive summary, course module mapping, and project overview.
* **[Sprint Notes](Sprint-Notes)**: Meeting summaries, task progress, and sprint retrospectives.
* **[Architecture Decisions](Architecture-Decisions)**: System design, container structure, and defense-in-depth choices.
* **[Final Report](Final-Report)**: Comprehensive findings, vulnerability analysis, and remediation steps.

**Environment & Setup**
* **[The Lab Environment](The-Lab-Environment)**: Overview of the Docker containers, target web application, and attacker machines.
* **[Deployment Guide](Deployment-Guide)**: Step-by-step instructions on how to build and spin up the Jokopi environment.
* **[Architecture & Networking](Architecture-and-Networking)**: Detailed network diagrams, port configurations, and traffic flows.

**Security Operations (Attack & Defend)**
* **[Attack Scenarios](Attack-Scenarios)**: Step-by-step demonstrations of SQL injection, XSS, brute-force, and directory traversal.
* **[Defensive Strategy](Defensive-Strategy)**: Configuring the Wazuh SIEM, active response, and pfSense-style firewall policies.
* **[Command Reference](Command-Reference)**: Cheat sheet for Docker, Wazuh, Kali Linux, and firewall commands used in the lab.

---

## What is this project?
Imagine a small coffee shop called **"Jokopi"** that runs a website where customers can browse the menu, place orders, and leave reviews. Like many small businesses, Jokopi's website has security problems: weak passwords, no input validation, and no monitoring. An attacker could steal customer data, bring down the website, or deface it — and nobody would even know.

This project builds that entire scenario in Docker containers on your computer. You will:

1. **Build** the coffee shop's environment (the website, network, and infrastructure).
2. **Attack** it using real penetration testing tools from a Kali Linux container, demonstrating how vulnerable it is.
3. **Defend** it by deploying a SIEM (Wazuh) that watches everything and a firewall (pfSense-style) that blocks attackers automatically.

> [!TIP]
> The key moment in this lab is when Wazuh detects an attack and tells the firewall to block the attacker's IP address **without any human intervention**. That is the automated incident response pipeline this project demonstrates.

## Course Module Mapping

**CIS 3353 - Secure Coffee Shop Security Lab**  
*University of the Incarnate Word | Spring 2026*

| Module | Title | SY0-701 Domain | How This Project Covers It |
|--------|-------|----------------|----------------------------|
| **Mod 2** | Pervasive Attack Surfaces and Controls | Threats, Vulns & Mitigations (2.0) | The Jokopi app exposes attack surfaces: open ports, web forms without validation, exposed database files, server version leaks. We document these before and after hardening. |
| **Mod 5** | Endpoint Vulnerabilities, Attacks, and Defenses | Threats, Vulns & Mitigations (2.0) | We demonstrate SQL injection, XSS, brute-force, and directory traversal against the app. Wazuh agent provides endpoint-level detection. |
| **Mod 8** | Infrastructure Threats and Security Monitoring | Security Operations (4.0) | Wazuh SIEM monitors all containers with custom rules, FIM, log correlation, and dashboards. 30+ custom detection rules cover web and network attacks. |
| **Mod 9** | Infrastructure Security | Security Architecture (3.0) | pfSense-style firewall with default-deny policy, NAT, rate limiting, Suricata IDS, and automated Wazuh-triggered blocking. |

## Team Members
*Developed for CIS 3353 Computer Systems Security group project.*
