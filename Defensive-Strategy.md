# Defensive Strategy

The Secure Coffee Shop relies on a robust combination of intrusion detection (Wazuh SIEM) and network filtering (pfSense-style Firewall).

## Wazuh Detection Rules

Our custom rules are defined in `configs/wazuh/rules/local_rules.xml`. Each rule has:
* **ID:** A unique number (100100-100303)
* **Level:** Severity from 0-15 (higher = more severe). Level 12+ triggers attention; level 15 triggers active response.
* **Pattern Match:** Regular expressions that match known attack signatures in log entries
* **Group Tags:** Categories like `sqli`, `brute-force`, `dos` for organizing alerts

**Example Correlation Rule:**  
Rule `100122` fires when it sees 5 events matching rule `100121` (individual failed login) from the same source IP within 60 seconds. This is a frequency-based correlation rule — a core SIEM concept.

## Firewall Rules

The firewall implements a **default-deny policy**, meaning all traffic is blocked unless an explicit rule allows it. Key rules include:

* Allow HTTP (port 80) to the Jokopi app (so the website is accessible)
* Allow Jokopi to talk to Wazuh Manager on ports 1514/1515 (agent communication)
* Allow internal LAN-to-LAN traffic (so containers can communicate)
* **Rate limit:** max 25 SYN packets/second, 30 HTTP requests/second, 100 concurrent connections per IP
* Log everything that gets dropped (for Wazuh to analyze)

## Active Response Pipeline

> [!IMPORTANT]
> The Active Response Pipeline is the automated defense mechanism that sets this project apart.

When Wazuh detects a severe threat (level 15), it automatically executes a mitigation script:

1. The Wazuh Manager runs the `block-ip-firewall.sh` script.
2. The script tells the firewall container to block the attacker's IP.
3. The firewall adds an `iptables` DROP rule for that specific IP address.
4. After a timeout period (1-24 hours depending on the attack type), the block automatically expires and is removed.

This behavior is configured in `configs/wazuh/ossec-manager.conf` under the `<active-response>` sections.
