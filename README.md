# 🖥️ Windows Server 2016 Enterprise AD Homelab

![Windows Server](https://img.shields.io/badge/Windows_Server-2016-0078D4?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-AD_DS-0078D4?style=flat-square)
![Group Policy](https://img.shields.io/badge/GPO-Folder_Redirection-2C3E50?style=flat-square)
![IIS](https://img.shields.io/badge/Web_Server-IIS-5C2D91?style=flat-square)

An enterprise **Active Directory & Windows Server 2016 homelab** built across multiple lab modules covering domain setup, role-based access control (**AGDLP**), **Group Policy (GPO)** folder redirection, and **IIS** web server configuration.

## 🧰 Core Modules & What I Built

| Module | Key Technologies | What It Demonstrates |
| :--- | :--- | :--- |
| **Active Directory Setup** | AD DS, OUs, Users & Groups | Structured domain hierarchy and centralized identity management |
| **Access Control (AGDLP)** | Accounts, Global, Domain Local, Permissions | Industry-standard nested group permissions model for least-privilege access |
| **Group Policy Management** | GPO, Folder Redirection | Automated user profile/data redirection and centralized desktop policy enforcement |
| **Web Services** | IIS (Internet Information Services) | Basic Windows web-server deployment and service administration |

## 🛡️ Security & Sysadmin Takeaways
- **AGDLP Best Practice:** Assigning permissions to **Domain Local** groups rather than individual users keeps access audits clean and scalable.
- **Centralized Control:** **GPO Folder Redirection** protects user data on centralized file shares and simplifies endpoint replacement.
