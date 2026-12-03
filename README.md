# IAM-Analyst

# Active Directory RBAC Lab: Departments, Groups and Secured File Shares

## Objective
Build a small Active Directory environment and apply role-based access control (RBAC) to departmental file shares, following least privilege. Each department has a private folder, and a "Transverse" folder is readable by the whole company.

## Environment
- Hypervisor: Oracle VirtualBox (Windows host)
- Server: Windows Server 2025 Standard Evaluation (Desktop Experience), VM `DC01`
- Resources: 4 GB RAM, 2 vCPU, ~57 GB disk
- Network: two adapters (NAT for internet, internal network for the domain)
- Domain: `lab.local` (new forest), with the AD DS and DNS roles

<img width="1349" height="830" alt="image" src="https://github.com/user-attachments/assets/1d7ae867-3857-4981-931a-e4664681b161" />

## 1. Domain structure
<img width="1268" height="777" alt="image" src="https://github.com/user-attachments/assets/8fd767b5-426b-4a86-b05b-ecc5eb5364a9" />
Organizational Units created under `lab.local`:
- `Employes`: user accounts
- `Groupes`: security groups
<img width="1180" height="814" alt="image" src="https://github.com/user-attachments/assets/d07ae81b-39d1-4050-b6b8-1fb38d6ed1e6" />

Test users (all in `Employes`, consistent `First LAST` naming):
| User | Department |
|---|---|
| Julien FABIO | Finance |
| Junior MARCEL | IT |
| Richard MALUKU | HR |

<img width="1273" height="801" alt="image" src="https://github.com/user-attachments/assets/9f6ac82c-58f2-4578-afb4-645121912020" />

## 2. Groups and role model
Global security groups per department: `HR-Team`, `IT-Team`, `Finance-Team`, `Event-Team`. A company-wide group, `All-Employees`, contains the four department groups (group nesting). A new hire added to their department group therefore gets company-wide access automatically.

![Security groups](screenshots/04-groups.png)
![All-Employees membership]
<img width="1292" height="883" alt="image" src="https://github.com/user-attachments/assets/1c212b59-6dc2-4364-9845-5652da15f724" />

![HR-Team membership]
<img width="1225" height="893" alt="image" src="https://github.com/user-attachments/assets/50972c17-af10-4bbc-a763-ef794ff2a766" />

Principle applied: **users go into groups, groups receive permissions**. Permissions are never granted to individual users.

## 3. File shares and NTFS permissions
Each department has two folders:
- `<Dept>-Team`: private to the department
- `<Dept>-Transverse`: shared with the whole company

| Folder | Principal | Permission |
|---|---|---|
| `<Dept>-Team` | Department group | Modify |
| `<Dept>-Transverse` | Department group | Modify |
| `<Dept>-Transverse` | `All-Employees` | Read and execute |
| All folders | Administrators, SYSTEM | Full control |

Inheritance was disabled at folder level and the default `Users` entry removed, so access is granted only through the groups above.

![HR-Transverse permissions](screenshots/07-hr-transverse-permissions.png)

## 4. Verification
Permissions were checked with the **Effective Access** tool (Advanced Security Settings).

| User | Folder | Expected | Result |
|---|---|---|---|
| Julien FABIO (Finance) | IT-Transverse | Read only | ✅ Pass |
| Julien FABIO (Finance) | IT-Team | No access | ✅ Pass |
| Junior MARCEL (IT) | IT-Transverse | Read and write | ✅ Pass |

![Julien on IT-Transverse: read only](screenshots/08-julien-it-transverse.png)
![Julien on IT-Team: no access](screenshots/09-julien-it-team.png)
![Junior on IT-Transverse: read and write](screenshots/10-junior-it-transverse.png)

## 5. Skills demonstrated
Active Directory Domain Services, OU design, security groups and group nesting, RBAC, least privilege, NTFS and share permissions, access testing, virtualization (VirtualBox), documentation.

## 6. Lessons learned
- Naming consistency matters: a space or typo in a group name breaks searches and scripts.
- Inheritance should be broken only where a folder needs different access, and each exception must be documented.
- Nested groups keep permissions maintainable as people join or move.

## 7. Next steps
- Join a Windows client VM to the domain and test access as each user
- Automate joiner-mover-leaver with PowerShell and a CSV feed
- Sync the domain to Microsoft Entra ID with Entra Connect
