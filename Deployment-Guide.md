# Deployment Guide

Follow these steps to deploy the secure coffee shop lab environment on your host machine.

## Prerequisites

Before you begin, make sure you have:

1. **Docker Desktop installed and running**
   * Download from https://docs.docker.com/get-docker/
   * **Windows:** Use WSL 2 backend (Docker Desktop will prompt you)
   * **Mac:** Works on both Intel and Apple Silicon
   * **Linux:** Install Docker Engine + Docker Compose plugin

> [!IMPORTANT]
> **At least 8 GB of RAM allocated to Docker**  
> Wazuh is memory-intensive. With less than 8 GB, the indexer may crash.  
> *In Docker Desktop: Settings → Resources → Memory → set to 8 GB or more.*  
> If your computer has only 8 GB total, close all other applications before running.

3. **At least 15 GB of free disk space**
   * The Kali image alone is ~2 GB; Wazuh images are ~1.5 GB total; built images add more.
4. **A terminal / command line**
   * Windows: PowerShell or WSL 2 terminal
   * Mac: Terminal.app
   * Linux: Any terminal
5. **openssl** (for certificate generation)
   * Usually pre-installed on Mac/Linux. On Windows, use Git Bash (comes with Git for Windows) or WSL.

---

## Step-by-Step Setup

### Step 1: Download the Project
Copy the `coffeeshop-security-lab` folder to your computer, or clone it from your GitHub repository.

```bash
cd ~/Desktop  # or wherever you want the project
# If using git:
# git clone https://github.com/YOUR_REPO/cis3353_s26_XX_XX_XX.git
# cd cis3353_s26_XX_XX_XX
```

### Step 2: Make Scripts Executable
*On Windows (PowerShell), this step is not needed — Docker handles it inside Linux containers.*

```bash
cd coffeeshop-security-lab
chmod +x scripts/setup/*.sh
chmod +x scripts/attacks/*.sh
chmod +x scripts/active-response/*.sh
chmod +x docker/firewall/*.sh
```

### Step 3: Generate SSL Certificates
Wazuh components communicate over TLS. We need to generate self-signed certificates before building.

```bash
bash scripts/setup/generate-certs.sh
```
This creates certificate files in `configs/ssl/`. You should see root CA, indexer, dashboard, and filebeat certificates.

### Step 4: Build All Docker Images
```bash
docker compose build
```
This will take 10-20 minutes the first time because it downloads base images and installs packages. Subsequent builds are faster.

### Step 5: Start the Lab
```bash
docker compose up -d
```
Docker will create the network and start all 6 services. 

### Step 6: Wait for Services to Initialize
Wazuh takes 2-3 minutes to fully start. Check the status with:
```bash
docker compose ps
```
All containers should show `Up` or `Up (healthy)`. You can also watch the logs:
```bash
docker compose logs -f wazuh-manager
```

### Step 7: Verify Everything Works
```bash
# Test the coffee shop app
curl http://localhost:8080

# Test the firewall UI
curl http://localhost:8443

# Test Wazuh Dashboard
curl -sk https://localhost:5601
```
If all three return HTML content, your lab is ready.

---

## Accessing the Lab

| Service | URL | Notes |
|---------|-----|-------|
| **Coffee Shop Website** | `http://localhost:8080` | Served through the firewall. Vulnerable APIs at `/api/login.php`, etc. |
| **Wazuh Dashboard** | `https://localhost:5601` | **User:** `admin` / **Pass:** `SecretPassword!123`<br/>*Accept the self-signed cert warning in your browser.* |
| **Firewall UI** | `http://localhost:8443` | Manage iptables rules, view blocked IPs. |

**Kali Attacker Shell:**
```bash
docker exec -it kali-attacker bash
```

---

## Troubleshooting

> [!WARNING]
> **"Wazuh Dashboard shows 'Wazuh is not ready yet'"**  
> This is normal during startup. Wazuh takes 2-3 minutes to initialize. Wait and refresh.

* **"Container keeps restarting"**: Check logs (`docker compose logs <container-name>`). Common cause: missing certificates. Run `generate-certs.sh`.
* **"Wazuh Indexer crashes with 'max virtual memory areas' error"**: On Linux, run `sudo sysctl -w vm.max_map_count=262144`.
* **"Cannot connect to localhost:8080"**: Check if firewall is running (`docker compose ps firewall`).
* **"Port already in use"**: Another app is using 8080, 5601, or 8443. Stop it or change ports in `.env`.
* **Starting Fresh**: If broken, remove everything:
  ```bash
  docker compose down -v
  docker compose build --no-cache
  docker compose up -d
  ```
