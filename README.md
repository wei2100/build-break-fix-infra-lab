# 🛡️ Build-Break-Fix: Three-Tier Enterprise Infrastructure & Purple Team Lab

> **Project Concept**: A self-built, end-to-end Purple Team simulation ("Build -> Break -> Fix"). Instead of using pre-configured vulnerable VMs, I architect and deploy a realistic **Three-Tier Linux Enterprise Infrastructure** from scratch using a standard Small-to-Medium Enterprise (SME) baseline, exploit the natural misconfigurations from a Red Team perspective, and systematically harden the stack as a Blue Team defender.

---

## 🏗️ Lab Architecture (VirtualBox Dual-NIC Isolation)

To replicate real-world network segmentation and internal lateral movement, the lab is divided into three isolated tiers connected via an internal Host-Only network (`192.168.56.0/24`), with NAT interfaces for package management:

```text
[ Attacker Machine (Kali Linux) ]
               │
               ▼  (Public / External Entry)
┌─────────────────────────────────────────────────────────┐
│ Tier 1: Reverse Proxy & WAF Gateway (`blue-proxy`)      │  <-- [Planned]
└──────────────┬──────────────────────────────────────────┘
               │  (Internal Network: 192.168.56.0/24)
               ▼
┌─────────────────────────────────────────────────────────┐
│ Tier 2: Web Application Server (`blue-web`)             │  <-- [Planned]
└──────────────┬──────────────────────────────────────────┘
               │  (Internal DB Queries)
               ▼
┌─────────────────────────────────────────────────────────┐
│ Tier 3: Dedicated Database Server (`blue-db`)           │  <-- [In Progress]
│ OS: Ubuntu 25.10 Server Minimal (2 vCPU, 4GB RAM)       │
│ Services: MySQL 8.4 (Done) | Redis (Next) | MongoDB     │
└─────────────────────────────────────────────────────────┘
```

### Why This Architecture?
* **Realistic Attack Chain**: Forces lateral movement across tiers rather than single-host exploitation.
* **Bare-Metal DB vs. Containerized Apps**: Core databases are deployed natively on `blue-db` to practice OS-level systemd service management, file permissions, and host-based firewalling without container abstraction overhead.

---

## 🚀 Phase 1: Infrastructure Build Log (`blue-db` – Database Tier)

### 1. Host Firewall Setup (UFW)
Installed and configured `ufw` to permit SSH administration and database service ports prior to enforcement:
```bash
sudo apt install -y ufw
sudo ufw allow 22/tcp      # SSH management (preventing remote lockout)
sudo ufw allow 3306/tcp    # MySQL
sudo ufw allow 6379/tcp    # Redis
sudo ufw allow 27017/tcp   # MongoDB
sudo ufw enable
sudo ufw status verbose
```

### 2. MySQL 8.4 Native Deployment & SME Baseline Configuration
Installed `mysql-server` and configured network binding (`0.0.0.0`) to simulate typical developer convenience setups where cross-tier connectivity is prioritized over strict interface isolation:
```bash
sudo apt install -y mysql-server
sudo sed -i 's/127.0.0.1/0.0.0.0/g' /etc/mysql/mysql.conf.d/mysqld.cnf
sudo systemctl restart mysql
sudo ss -tulnp | grep 3306   # Confirmed 0.0.0.0:3306 LISTEN state
```

Created a remote administrative user inside the MySQL console (`sudo mysql`) to replicate common SME privilege over-allocation:
```sql
CREATE USER 'root'@'%' IDENTIFIED BY 'Root@123456';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
```

---

## 🔧 Troubleshooting & Lessons Learned (Real-World Mistakes)

Documenting actual errors encountered during manual Linux administration and how they were resolved:

1. **Missing CLI Tools on Minimal Server Images (`ufw: command not found` & disabled `man` pages)**
   * **Issue**: Both `sudo ufw` and `man ufw` failed on Ubuntu 25.10 Server Minimal.
   * **Root Cause**: Minimal server images strip management frontends and documentation (`manpages`) to minimize disk footprint, even though the underlying kernel (`netfilter`) supports packet filtering.
   * **Fix**: Manually installed `ufw` via `apt` and utilized shell `Tab` auto-completion and `--help` flags for rapid command reference.
2. **CLI Syntax Typo (`ERROR: Invalid syntax` on `sudo ufw enble`)**
   * **Issue**: Misspelled `enable` as `enble`, resulting in a syntax error.
   * **Fix**: Analyzed the CLI usage output, corrected the command, and adopted `Tab` key completion to prevent manual typing errors.
3. **MySQL 8.x Dual-Account & Separation-of-Duties Model (`'root'@'localhost'` vs. `'root'@'%'`)**
   * **Key Takeaway**: Understood why `sudo mysql` authenticates passwordlessly via OS-level `auth_socket` locally, whereas remote TCP connections require an explicit host-wildcard account (`'root'@'%'`) with separate `CREATE USER` and `GRANT` execution steps.

---

## 🎯 Attack Surface Analysis & Purple Team Roadmap

| Target Component | Deliberate SME Misconfiguration (Build) | Red Team Vector (Break) | Blue Team Remediation (Fix) |
| :--- | :--- | :--- | :--- |
| **UFW Firewall** | `ALLOW Anywhere` on DB ports (`3306`, `6379`, `27017`) | Subnet-wide port scanning & direct DB access from any compromised host | Restrict rules strictly to `blue-web` internal IP (`ufw allow from <web-ip>`) |
| **MySQL Network** | Bound to `0.0.0.0` (all interfaces) | Exposed across NAT and Host-Only interfaces | Bind strictly to internal Host-Only interface (`192.168.56.x`) |
| **MySQL Auth** | Over-privileged `'root'@'%'` with common password pattern | Credential harvesting from web app config -> full DB dump / file write | Drop `'root'@'%'`; enforce least-privilege app users (`SELECT/INSERT/UPDATE/DELETE`) |
| **Redis** | *(Upcoming)* Default unauthenticated setup | Unauthenticated RCE / SSH key injection | Set `requirepass`, bind internal IP, rename dangerous commands |
| **MongoDB** | *(Upcoming)* Default no-auth setup | Unauthenticated database enumeration & exfiltration | Enable `security.authorization: enabled` & create role-based users |

---

## 📅 Project Progress Tracker
- [x] **Step 1**: `blue-db` OS setup, `ufw` firewall baseline, and MySQL 8.4 deployment
- [ ] **Step 2**: `blue-db` Redis & MongoDB deployment
- [ ] **Step 3**: `blue-web` (Web Application Tier) & `blue-proxy` (Reverse Proxy Tier) deployment
- [ ] **Step 4**: Red Team full-chain penetration test & exploitation writeup
- [ ] **Step 5**: Blue Team defense-in-depth hardening & verification audit

