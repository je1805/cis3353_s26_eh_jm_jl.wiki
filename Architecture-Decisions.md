# Architecture Decisions

## Abstract
This document outlines the foundational architectural decisions made during the design and implementation of the Secure Coffee Shop Security Lab. It provides the technical rationale for the chosen containerization strategy, network topology, placement of defensive controls, and necessary operational compromises. The architecture is designed to replicate a realistic web application deployment while maintaining the constraints of a local, reproducible educational environment.

## 1. Containerization and Orchestration
The laboratory environment utilizes Docker with the Windows Subsystem for Linux (WSL2) backend. This decision ensures that the entire stack—comprising the firewall, target application, SIEM components, and attacker machine—can be reliably deployed across disparate hardware configurations. By encapsulating services within discrete containers, the architecture enforces isolation and mirrors modern microservices deployments.

## 2. Network Topology and Addressing
All components are deployed on an isolated Docker bridge network (`coffeeshop-net`) utilizing the `10.10.0.0/24` subnet. 
* **Static IP Assignment:** Containers are assigned fixed IPv4 addresses (e.g., `10.10.0.10` for the Wazuh Manager, `10.10.0.100` for the Kali attacker). This deterministic addressing scheme is critical for the reliable execution of Wazuh's active response rules, which rely on specific IP criteria to trigger automated firewall blocks.
* **Gateway Positioning:** The `pfsense-firewall` container is explicitly pinned to the `10.10.0.1` gateway address. While Docker's default routing handles external internet access, configuring the firewall at the gateway address ensures all simulated external ingress (via published host ports) traverses the firewall prior to reaching the application layer.

## 3. Edge Defense and Intrusion Detection
The architecture implements a defense-in-depth strategy emphasizing network-boundary enforcement and endpoint-level monitoring.
* **pfSense-Equivalent Firewall:** An Alpine Linux container utilizing `iptables` serves as the network edge. It maps host ports (`8080`, `8443`, `5601`) and forwards authorized traffic to internal services.
* **Endpoint Telemetry:** The target application ("Jokopi") incorporates a Wazuh agent within its container. This agent monitors the Nginx access logs and forwards telemetry to the central Wazuh Manager over port `1514`. 
* **Automated Remediation:** Rather than attempting to block malicious traffic at the application layer, the Wazuh Manager orchestrates an active response by connecting to the firewall container and inserting drop rules directly into the `FORWARD` chain. This centralizes defensive operations at the network boundary.

## 4. Educational Compromises and Limitations
To function reliably within the resource constraints of a localized laboratory, certain architectural compromises were accepted:
* **Indexer Security Configuration:** The Wazuh Indexer (OpenSearch) is deployed with its security plugin disabled (`plugins.security.disabled: true`) to bypass JVM `SecurityManager` exceptions related to absolute certificate paths in the Docker environment. In a production deployment, the security plugin would remain active, and certificate paths would be strictly localized.
* **Resource Prioritization:** The environment requires significant host memory (minimum 10 GB allocated to WSL2) to prevent the OpenSearch indexer from experiencing Out-Of-Memory (OOM) failures.

## References
* Docker, Inc. (2024). *Docker Documentation*. https://docs.docker.com/
* Wazuh, Inc. (2024). *Wazuh Documentation*. https://documentation.wazuh.com/
