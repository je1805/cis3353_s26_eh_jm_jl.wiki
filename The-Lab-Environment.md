# The Lab Environment (Components)

This lab is built entirely using containerized technologies. If you are a beginner, this page breaks down the core concepts and the components running inside our environment.

## What is Docker?

Docker is a tool that lets you run applications in isolated "containers." Think of a container like a lightweight virtual machine — it has its own operating system, its own files, and its own network address, but it shares the host computer's resources. Instead of installing 6 separate virtual machines in VirtualBox (which would use 30+ GB of RAM), Docker lets us run all 6 services using a fraction of the resources.

**Key Docker terms you will see in this project:**
* **Container:** A running instance of an application. Each box in our architecture (Jokopi app, Wazuh, firewall, Kali) is a container.
* **Image:** A blueprint for a container. A `Dockerfile` defines how to build an image.
* **Dockerfile:** A text file with instructions to build an image. It lists what operating system to use, what software to install, and what files to copy.
* **Docker Compose:** A tool that lets you define and run multiple containers together. Our `docker-compose.yml` file defines all 6 containers, their network, and how they connect.
* **Volume:** Persistent storage for a container. When a container stops, its data normally disappears. Volumes keep data around.
* **Network:** Docker can create virtual networks that containers connect to. Our `coffeeshop-net` network gives every container a static IP address.

## What is Wazuh?

Wazuh is an open-source Security Information and Event Management (SIEM) platform. In plain English, it is a security guard that watches everything happening on your systems and alerts you when something suspicious occurs.

Wazuh has three parts in our setup:
1. **Wazuh Manager (`10.10.0.10`):** The brain. It receives log data from agents installed on monitored systems, analyzes it against detection rules, and triggers responses when threats are found.
2. **Wazuh Indexer (`10.10.0.12`):** The memory. It stores all the security events in a searchable database (built on OpenSearch, a fork of Elasticsearch).
3. **Wazuh Dashboard (`10.10.0.11`):** The eyes. A web interface where you can see alerts, build dashboards, and investigate incidents. You access it in your browser.

> [!TIP]
> **Wazuh Agents:** Wazuh also has agents — small programs installed on the systems you want to monitor. We install a Wazuh agent inside the Jokopi coffee shop container so that Wazuh can see its web server logs, file changes, and system events.

## What is pfSense (and our Firewall Container)?

pfSense is a popular open-source firewall and router. It controls what network traffic is allowed and what is blocked. In a real office, pfSense would sit between the internet and the internal network, inspecting every packet.

Since pfSense does not have an official Docker image, our project uses an Alpine Linux container configured with `iptables` (the Linux firewall tool) to provide the same functionality. For your project presentation, you can describe it as a **"pfSense-style firewall gateway"** because it implements the same core features:
* **Stateful packet filtering** (tracks connections, not just individual packets)
* **Default-deny policy** (blocks everything unless explicitly allowed)
* **NAT and port forwarding**
* **Rate limiting** (prevents flood attacks)
* **Logging** (sends firewall events to Wazuh)
* **Web management UI** (a dashboard to manage rules)
* **Active response integration** (Wazuh can tell it to block IPs)

## What is Kali Linux?

Kali Linux is a Linux distribution designed for penetration testing and security auditing. It comes pre-loaded with hundreds of hacking tools. 

In our lab, the Kali container acts as the **attacker**. You will open a shell inside it and use tools like:
* `nmap` (port scanner)
* `sqlmap` (SQL injection automation)
* `hydra` (password brute-forcer)
* `hping3` (packet crafter for DoS attacks)
