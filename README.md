# 🛡️ Build-Break-Fix: Enterprise 3-Tier Purple Team Lab

A compact three-tier network-isolated enterprise lab on VirtualBox designed for Blue Team infrastructure hardening and Red Team adversary simulation.

3-Tier Segmented Architecture
• External Attacker (WAN): Kali Linux (192.168.68.3) simulating external threat actors.
• Tier 1 (Edge Gateway): blue-gw Nginx Reverse Proxy bridging WAN to DMZ (10.10.10.10).
• Tier 2 (Web App): blue-web Python Flask Portal bridging DMZ to Backend (10.20.20.20).
• Tier 3 (Air-Gapped DB): Blue-DB isolated MySQL, Redis, and MongoDB (10.20.20.30).


## 2. Key Highlights

* **Zero-Trust Segmentation:** Enforced L2/L3 isolation via VirtualBox Internal Networks.
* **Perimeter Hardening:** Configured reverse proxy and firewall rules.
* **Resource Optimization:** Lightweight services tailored for virtualized environments.

## 3. Documentation & Roadmap

* **Build:** Clean baseline snapshots and configuration guides.
* **Break & Fix:** Structured adversary simulation and defensive remediation workflows.




