# Architecture & Networking

## Architecture Overview

All six containers live on a single Docker network called `coffeeshop-net` with the subnet `10.10.0.0/24`. Each container has a fixed IP address so they can always find each other.

### Container Layout

```mermaid
graph TD
    User((Your Computer<br/>Host))
    
    subgraph coffeeshop-net [Docker Network: coffeeshop-net 10.10.0.0/24]
        FW[pfSense Firewall<br/>10.10.0.1<br/>Stateful firewall + rate limiting<br/>Active response gateway]
        Jokopi[Jokopi Coffee Shop<br/>10.10.0.20<br/>React website + Vulnerable PHP API<br/>Wazuh Agent installed]
        WazuhMgr[Wazuh Manager<br/>10.10.0.10<br/>Receives agent data<br/>Triggers active response]
        WazuhIdx[Wazuh Indexer<br/>10.10.0.12<br/>Stores all security events]
        WazuhDash[Wazuh Dashboard<br/>10.10.0.11<br/>Web UI for monitoring]
        Kali[Kali Linux Attacker<br/>10.10.0.100<br/>Penetration testing tools]
        
        FW -->|Forwards HTTP| Jokopi
        Jokopi -->|Sends Logs| WazuhMgr
        WazuhMgr -->|Stores Alerts| WazuhIdx
        WazuhDash -->|Queries Data| WazuhIdx
        Kali -.->|Attacks| Jokopi
        WazuhMgr -.->|Triggers IP Block| FW
    end
    
    User -->|localhost:8080| FW
    User -->|localhost:8443| FW
    User -->|localhost:5601| FW
```

### Component IP Assignments

| Container | Role | IP Address | Ports on Host |
|-----------|------|------------|---------------|
| `pfsense-firewall` | Firewall & Gateway | `10.10.0.1` | `8443` (mgmt UI), `8080` (→app), `5601` (→Wazuh) |
| `wazuh-manager` | SIEM Engine | `10.10.0.10` | `1514` (agent), `1515` (enrollment), `55000` (API) |
| `wazuh-dashboard` | SIEM Web UI | `10.10.0.11` | via firewall on `5601` |
| `wazuh-indexer` | Log Storage (OpenSearch) | `10.10.0.12` | `9200` (internal) |
| `jokopi-coffeeshop`| Vulnerable Coffee Shop | `10.10.0.20` | via firewall on `8080` |
| `kali-attacker` | Attacker Machine | `10.10.0.100` | none (interactive shell only) |

## How the Components Connect

Understanding the data flow is critical for grasping how the security pipeline operates. Here is what happens during a typical attack-and-defend cycle.

### 1. Normal Traffic Flow
1. A user (or attacker) sends an HTTP request to `localhost:8080`.
2. Docker maps port `8080` on your computer to port `80` on the firewall container.
3. The firewall applies its rules (allow HTTP to Jokopi, log the connection).
4. The firewall forwards the request to the Jokopi app at `10.10.0.20:80`.
5. Nginx inside Jokopi serves the React frontend or routes to the PHP API.
6. The response travels back through the firewall to the user.

### 2. Attack Detection Flow
1. The Kali attacker (`10.10.0.100`) sends a SQL injection payload to Jokopi's search API.
2. Nginx on Jokopi logs the request to `/var/log/nginx/access.log`.
3. The Wazuh agent on Jokopi reads the log entry in real time.
4. The agent sends it to the Wazuh Manager (`10.10.0.10`) over port `1514`.
5. The Manager checks the log against its detection rules.
6. Custom rule `100100` matches the SQL injection pattern and generates a level-12 alert.
7. The alert appears in the Wazuh Dashboard (viewable at `localhost:5601`).
8. If the automated tool `sqlmap` is detected (rule `100102`), it triggers rule `100301`.

### 3. Active Response Flow (Automated Defense)
1. Rule `100301` is configured to trigger the `block-ip-firewall` active response.
2. The Wazuh Manager runs the `/var/ossec/active-response/bin/block-ip-firewall.sh` script.
3. That script connects to the firewall container and runs: `/opt/active-response/handler.sh block 10.10.0.100 7200`.
4. The firewall inserts an `iptables` rule at the top of the FORWARD chain: 
   `iptables -I FORWARD 1 -s 10.10.0.100 -j LOG_BLOCKED_ATTACKER`
5. All future traffic from Kali (`10.10.0.100`) is now dropped and logged.
6. After the timeout (7200 seconds = 2 hours), the block is automatically removed.

> [!NOTE]  
> This is the **"Wazuh detects → pfSense blocks"** automated pipeline that serves as the core of the project's defense mechanism.
