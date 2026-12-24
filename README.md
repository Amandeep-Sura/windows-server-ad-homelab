# 🖥️ Windows Server 2016 Enterprise AD Homelab

![Windows Server](https://img.shields.io/badge/Windows_Server-2016-0078D4?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-AD_DS-0078D4?style=flat-square)
![Group Policy](https://img.shields.io/badge/GPO-Folder_Redirection-2C3E50?style=flat-square)
![IIS](https://img.shields.io/badge/Web_Server-IIS-5C2D91?style=flat-square)

Since a full Windows Server and Active Directory environment can't really be "hosted" inside a GitHub repo, I put together one consolidated PDF walkthrough to show how I actually built and configured everything—from spinning up the domain controller to managing permissions and policies.

My goal here was pretty simple: I wanted a real record of the sysadmin and IT fundamentals I practiced hands-on, rather than just listing "Active Directory" as a bullet point on a resume.

## 📄 Full Lab Walkthrough
- **[`windows-server-ad-homelab-guide.pdf`](./windows-server-ad-homelab-guide.pdf)** — Step-by-step documentation and screenshots across all lab modules.

## 🧰 What's Inside the Lab
- **Active Directory & Domain Setup:** Built out the domain controller, Organizational Units (OUs), and user/group structure to keep administration organized.
- **AGDLP Permissions Model:** Practiced the industry-standard nested grouping approach (Accounts → Global → Domain Local → Permissions) instead of handing out access directly to individual users.
- **Group Policy (GPO) & Folder Redirection:** Configured centralized policies to automatically redirect user folders to shared storage, making data easier to protect and endpoints easier to swap out.
- **IIS Web Services:** Deployed and configured Internet Information Services (IIS) on Windows Server to get comfortable administering basic internal web hosting.

## 💡 Why This Matters to Me
A lot of security work—whether it's hardening accounts, investigating alerts, or auditing access—comes down to understanding how Windows environments are supposed to be built in the first place. Putting this homelab together helped connect the dots between IT administration and day-to-day security best practices like least privilege and centralized control.

## 🧰 Core Modules & What I Built

| Module | Key Technologies | What It Demonstrates |
| :--- | :--- | :--- |
| **Active Directory Setup** | AD DS, OUs, Users & Groups | Structured domain hierarchy and centralized identity management |
| **Access Control (AGDLP)** | Accounts, Global, Domain Local, Permissions | Industry-standard nested group permissions model for least-privilege access |
| **Group Policy Management** | GPO, Folder Redirection | Automated user profile/data redirection and centralized desktop policy enforcement |
| **Web Services** | IIS (Internet Information Services) | Basic Windows web-server deployment and service administration |


