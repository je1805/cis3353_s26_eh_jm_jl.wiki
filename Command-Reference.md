# Command Reference & Cheat Sheet

This page contains the most frequently used commands and the project directory structure for quick reference.

## Docker Compose Commands

```bash
# Start all containers
docker compose up -d

# Stop all containers (keeps data)
docker compose down

# Stop and remove all data (fresh start)
docker compose down -v

# Rebuild a specific container after changes
docker compose build jokopi-app
docker compose up -d jokopi-app

# View running containers
docker compose ps

# View logs for a specific container
docker compose logs -f wazuh-manager
docker compose logs -f jokopi-app

# Restart a single container
docker compose restart firewall
```

## Accessing Container Shells

```bash
# Kali attacker
docker exec -it kali-attacker bash

# Jokopi coffee shop
docker exec -it jokopi-coffeeshop bash

# Firewall
docker exec -it pfsense-firewall sh

# Wazuh Manager
docker exec -it wazuh-manager bash
```

## Firewall Management (from Host)

```bash
# View current firewall rules
docker exec pfsense-firewall iptables -L -v -n --line-numbers

# Manually block an IP
docker exec pfsense-firewall /opt/active-response/handler.sh block 10.10.0.100 3600

# Unblock an IP
docker exec pfsense-firewall /opt/active-response/handler.sh unblock 10.10.0.100

# List all blocked IPs
docker exec pfsense-firewall /opt/active-response/handler.sh list

# Remove all blocks
docker exec pfsense-firewall /opt/active-response/handler.sh flush
```

## Wazuh Commands (from Host)

```bash
# Check Wazuh Manager status
docker exec wazuh-manager /var/ossec/bin/wazuh-control status

# List connected agents
docker exec wazuh-manager /var/ossec/bin/agent_control -l

# View recent alerts
docker exec wazuh-manager tail -20 /var/ossec/logs/alerts/alerts.json | jq .

# Test a custom rule
docker exec wazuh-manager /var/ossec/bin/wazuh-logtest
```

---

## Project File Map

```text
cis3353_s26_eh_jm_jl/
│
├── .env                            # Active environment variables
├── docker-compose.yml              # Main orchestration file for all containers
├── README.md                       # Main project documentation
│
├── configs/                        # Configuration files for security tools
│   ├── firewall/                   # iptables and baseline rules
│   ├── ssl/                        # TLS certificates for SIEM components
│   └── wazuh/                      # Wazuh configs, decoders, and rules
│
├── docker/                         # Dockerfiles for custom container builds
│   ├── firewall/                   # Alpine-based firewall gateway
│   ├── jokopi/                     # Vulnerable coffee shop application
│   ├── kali/                       # Attacker toolkit container
│   ├── wazuh-dashboard/            # Custom SIEM visualization container
│   └── wazuh-manager/              # Custom SIEM engine container
│
├── docs/                           # Technical documentation and guides
├── evidence/                       # Verified attack and defense artifacts
├── reports/                        # Final project reports
│
├── scripts/                        # Automation and operational scripts
│   ├── active-response/            # Automated IP blocking
│   ├── attacks/                    # Numbered attack scenarios (01-06)
│   └── setup/                      # Environment setup scripts
│
└── GitHub Guide/                   # Project management records
```
