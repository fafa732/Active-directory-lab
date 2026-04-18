# Active-directory-lab
Hands-on Active Directory home lab covering domain setup, user &amp; group management, role based access control, and Group Policy enforcement built for security and sysadmin skill development.
# 🖥️ Active Directory Home Lab

## 📌 Project Overview

This project demonstrates the setup and configuration of a **Windows Server Active Directory environment**, including domain services, user and group management, client integration, file sharing, access control, and Group Policy enforcement.

The goal was to simulate a **real-world enterprise IT environment** and perform common **help desk and system administration tasks**.

---

## 🧱 Environment Setup

### Domain Controller (DC1)

* OS: Windows Server 2022
* Role: Active Directory Domain Services (AD DS) + DNS
* Domain: `lab.local`

### Client Machine (CLIENT1)

* OS: Windows 10 Pro
* Domain Joined: `lab.local`

---

## 👥 Identity Management

### Organizational Units (OUs)

* Sales
* Finance
* IT

### Users

* `sales1`
* `fin1`
* `it1`

### Security Groups

* `Sales_Users`
* `Finance_Users`
* `IT_Admins`

### Configuration

* Users assigned to their respective groups
* Groups used for **Role-Based Access Control (RBAC)**

---

## 🔗 Domain Integration

* CLIENT1 successfully joined to `lab.local`
* Domain authentication verified
* Users log in using domain credentials (e.g. `LAB\sales1`)

---

## 📂 File Server Configuration

### Sales Share

* Folder: `SalesShare`
* Access: `Sales_Users` only

### Finance Share

* Folder: `FinanceShare`
* Access: `Finance_Users` only

---

## 🔐 Permissions

### Share Permissions

* Removed `Everyone`
* Added department group
* Allowed: Read + Change

### NTFS Permissions

* Applied matching security permissions
* Controlled access using group membership

---

## 🧪 Access Control Testing

### Remove Access

* Removed `sales1` from `Sales_Users`
* Result: ❌ Access Denied

### Restore Access

* Re-added `sales1`
* Result: ✔ Access Restored

### Department Isolation

* Sales user attempted FinanceShare
* Result: ❌ Access Denied

---

## 🛠️ Help Desk Scenarios

### Password Reset

* Reset password in AD
* Old password rejected ✔
* New password accepted ✔

### Account Disable / Enable

* Disabled user → login failed ✔
* Enabled user → login restored ✔

---

## 🌐 Troubleshooting

### DNS Issue

* CLIENT1 could not resolve DC1
* Fixed by setting DNS to `192.168.56.10`

### Session Cache Issue

* Cleared cached sessions:

```
net use * /delete
```

### Verification

```
\\DC1
\\192.168.56.10
```

---

## 🧩 Group Policy

### GPO: Restrictions

Applied to Finance OU

Path:
User Configuration → Policies → Administrative Templates → Control Panel

Setting:

* Prohibit access to Control Panel → Enabled

Result:

* Users restricted from accessing Control Panel ✔

---

## 📊 Skills Demonstrated

* Active Directory configuration
* DNS setup and troubleshooting
* Domain join and authentication
* User and group management
* RBAC (Role-Based Access Control)
* File sharing and permissions
* Group Policy configuration
* Help desk troubleshooting

---

##  Conclusion

This project demonstrates the ability to build and manage a **Windows domain environment**, implement access control, troubleshoot issues, and enforce policies.

It reflects **real enterprise IT scenarios** relevant to **entry-level IT support roles**.

---

## 🔜 Next Steps

* Microsoft Intune / MDM
* Azure AD
* Advanced Group Policy
* Automation (PowerShell)
