# Attack Scenarios

The attack demonstrations are designed to act as a "Playbook". We run these attacks from the Kali Linux container to trigger alerts and test the defensive capabilities of our environment.

## Running the Attack Demonstrations

The attack scripts are designed to be run in order. Each script is well-commented and prints what it is doing.

First, step into the Kali attacker container:
```bash
docker exec -it kali-attacker bash
```
Once inside the container, you can find a cheat sheet at `~/ATTACK_CHEATSHEET.md`.

### Phase 1: Reconnaissance
Discover the network and running services.
```bash
bash /opt/attacks/01-reconnaissance.sh
```

### Phase 2: Web Application Attacks
Execute SQL injection (SQLi), Cross-Site Scripting (XSS), and directory traversal against the Jokopi web application.
```bash
bash /opt/attacks/02-web-attacks.sh
```

### Phase 3: Brute-Force
Attempt to crack the administrator login page using repeated password guessing.
```bash
bash /opt/attacks/03-brute-force.sh
```

### Phase 4: Network-Level Attacks
Launch Denial of Service (DoS) attacks including SYN floods and HTTP floods to overwhelm the server.
```bash
bash /opt/attacks/04-network-attacks.sh
```

### Phase 5: Verify Defenses
Verify that the automated Active Response mechanisms have successfully blocked our attacks.
```bash
bash /opt/attacks/05-verify-defenses.sh
```

---

## What to Watch While Attacks Run

> [!TIP]
> Open the **Wazuh Dashboard** (`https://localhost:5601`) in your browser. Navigate to **Security Events** and watch alerts appear in real time as the attack scripts execute. 

You will see rules trigger based on the active attack phase:

| Rule IDs | Detection Type |
|----------|----------------|
| **100100 - 100102** | SQL injection detections |
| **100110 - 100111** | Cross-Site Scripting (XSS) detections |
| **100121 - 100123** | Brute-force detections |
| **100200** | Port scan detections |
| **100210 - 100212** | Denial of Service (DoS) detections |
| **100300 - 100303** | Active response triggers (auto-blocks) |

Also check the **Firewall UI** (`http://localhost:8443`) to see when IPs are added to the blocked list by the active response system.
