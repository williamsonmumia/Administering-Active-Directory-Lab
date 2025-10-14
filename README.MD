# 🧱 Active Directory & Group Policy Lab — Windows Server 2022

## ⚠️ Disclaimer
This lab was created for **educational and portfolio purposes** only.
All configurations were completed in a **controlled, virtualized environment** using **Oracle VirtualBox** and **Windows Server 2022 Evaluation**.
No production or external networks were used.

---

## 🧩 Overview
This project demonstrates how to:
- Install and configure **Active Directory Domain Services (AD DS)**
- Deploy and manage **DNS**
- Create **Organizational Units (OUs)** and **user accounts**
- Prepare for **Group Policy (GPO)** and **Patching/WSUS** configuration

The environment simulates a small business network using a single Windows Server acting as a **Domain Controller**, **DNS Server**, and **central management point** for domain-joined clients.

---

## 🧰 Technologies Used
| Tool | Purpose |
|------|----------|
| 🖥️ **Windows Server 2022 Evaluation** | Core operating system |
| 💾 **Oracle VirtualBox** | Virtualization platform |
| ⚙️ **Active Directory Domain Services (AD DS)** | Centralized identity management |
| 🌐 **DNS Server** | Domain Name resolution for `lab.local` |
| 🔐 **Group Policy Management (planned)** | Policy enforcement and configuration |
| 🧩 **Server Manager & PowerShell** | Configuration and role management |

---

## 🧱 Lab Architecture

---

## ⚙️ Phase 1 — Server Setup
1. Installed **Windows Server 2022 Evaluation (Desktop Experience)**
2. Configured **NAT networking** for Internet connectivity
3. Set static IP address manually
4. Renamed server to `DC01`

**📸 Screenshot** Server Name Change & Server Manager Dashboard

![SERVER NAME](screenshots/DC01.png)

![SERVER NAME](screenshots/SERVER-MANAGER.png)



---

## 🧩 Phase 2 — Active Directory Setup

### 1️⃣ Installed AD DS and DNS Roles
- Through **Server Manager → Add Roles and Features**
- Selected:
- Active Directory Domain Services
- DNS Server

**📸 Screenshot:** *Select server roles*

![SERVER MANAGER](screenshots/AD-DS-DNS.png)

---

### 2️⃣ Promoted to Domain Controller
- Selected “Add a new forest”
- Domain name: `lab.local`
- Created a **Directory Services Restore Mode (DSRM)** password
- Rebooted after installation

**📸 Screenshot:** *Server promotion and forest setup*

![SERVER PROMOTION ](screenshots/SERVER-PROMOTION.png)



![FOREST PROPERTIES ](screenshots/FOREST.png)

---

### 3️⃣ Verified Domain and DNS Setup
- Logged in as `LAB\AdminUser`
- Opened **Active Directory Users and Computers**
- Confirmed default containers: Builtin, Computers, Users
- Opened **DNS Manager**
- Verified `lab.local` zone was created under Forward Lookup Zones

**📸 Screenshot:** *ADUC window lab.local domain*

![Active Directory](screenshots/AD.png)

**📸 Screenshot:** *DNS Manager Forward Lookup Zone lab.local*

![DNS Manager](screenshots/DNS-MANAGER.png)

---

### 4️⃣ Created Organizational Units (OUs)
Structured the directory for better management:

**📸 Screenshot:** *ADUC hierarchy*

![Active Directory](screenshots/AD.png)

---

### 5️⃣ Created Users and Groups
Created a new administrative user:

| Property | Value |
|-----------|--------|
| Name | TechAdmin |
| Username | TechAdmin |
| Password | ******** |
| Group | Domain Admins |
| OU | Admins |

**📸 Screenshot:** *TechAdmin user properties with Domain Admins group membership*

![Tech Admin](screenshots/tech-admin.png)

---

### 6️⃣ Added Computer Object
Created a placeholder computer object (`Client1`) in the Workstations OU for a future domain join test.

**📸 Screenshot:** *Workstations OU showing Client1 computer account*


![Client1](screenshots/CLIENT-1.png)

---

## 🧠 Lessons Learned
| Challenge | Solution |
|------------|-----------|
| VM kept installing Server Core (CLI only) | Verified ISO index and selected **Desktop Experience** edition |
| Network disconnected after static IP change | Confirmed VirtualBox adapter type & default IP Range and manually configured DNS to 8.8.8.8 |
| AD DS service wouldn’t install | Ensured Windows updates were completed before role installation |

---

## 🔮 Next Steps
- Deploy a **Windows 10/11 client VM** and join it to the `lab.local` domain
- Create and link **Group Policies** for:
- Password complexity enforcement
- Control Panel restrictions
- Windows Update management (WSUS)
- Implement **Patch Management (WSUS)** within the domain
- Document all steps for Part 2 of this lab

---

## 👩🏽‍💻 Author
**Tchai Chambers**

Cloud & Systems Enthusiast | Azure | AWS | Windows Server | Security

📫 [LinkedIn](#) | [GitHub](https://github.com/tchaiwanda)