
# 🧭 Project Emma Remote – Entra ID Cloud Identity Deployment

![Dashboard Overview](./useasfirstimage.png)

This project documents the **Microsoft Entra ID** (formerly Azure Active Directory) deployment for **Project Emma**, a nonprofit organization focused on empowering students through technology and app development.

As the **Technology Consultant**, I led the deployment and management of cloud identity infrastructure to support both **staff** and **students**, ensuring secure access, centralized management, and compliance across devices and applications.

---

## 🚀 Project Overview

### 🎯 Objective
To create a **secure, scalable, and manageable identity infrastructure** for Project Emma’s cloud environment, integrating Microsoft Entra ID with Apple and SaaS tools for unified access management.

### 🧰 Tools & Platforms
- **Microsoft Entra ID (Azure AD)**
- **Apple Business Manager**
- **JAMF MDM**
- **Zoom, Adobe, Microsoft 365, Google Workspace**
- **Security Copilot**
- **Conditional Access Policies**

---

## 🧑‍💻 Responsibilities & Achievements

- ✅ **Deployed and configured Entra ID tenant** for Project Emma.
- ✅ Created and managed **security groups** for **Staff** and **Students**.
- ✅ Integrated **Apple Federation** for student-managed Apple IDs.
- ✅ Linked and secured **Enterprise Applications** including:
  - Mailbird
  - Microsoft Graph
  - Zoom
  - Apple Business Manager
  - Apple Internet Accounts
- ✅ Implemented **MDM compliance** policies for remote wipe, password resets, and app management using **JAMF** and Entra.
- ✅ Monitored **sign-in logs** and access events to ensure compliance and security posture.
- ✅ Delivered **staff training and documentation** to streamline onboarding and adoption.

---

## 🧱 Infrastructure Summary

| Resource            | Count |
|---------------------|-------|
| **Users**           | 53    |
| **Groups**          | 2     |
| **Devices**         | 100     |
| **Enterprise Apps** | 5     |
| **Global Admins**   | 6     |

---

## 👥 Group Configuration

![Groups Overview](./Allgroups.png)

Two security groups were created to manage access and policies:
- **Staff** – Assigned roles, elevated access to enterprise apps
- **Students** – Limited access with MDM compliance and federation

---

## 🧩 Enterprise Applications

![Applications](./applications.png)

Integrated enterprise apps for unified sign-on and management:
- Mailbird
- Microsoft Graph
- Zoom
- Apple Business Manager
- Apple Internet Accounts

---

## 🔐 Roles & Permissions

![Roles](./roles.png)

Configured role-based access with **least privilege** principles.
- Global Administrator
- Application Administrator
- Attribute Log Administrator
- Security Operator

---

## 📊 Sign-in Monitoring

![Sign-ins](./signin.png)

Continuous monitoring through **Entra Sign-In Logs** to detect anomalies, failed logins, and location-based risks.

---

## 🧾 Summary

This deployment modernized Project Emma’s identity and access management by:
- Centralizing user provisioning for staff and students
- Securing SaaS access through single sign-on
- Enabling compliance with MDM integration
- Providing real-time visibility into user activity

The result is a **secure, compliant, and scalable identity system** that supports Project Emma’s mission to empower students with technology.

---

## 📚 Skills Demonstrated

- Cloud Identity Management
- Microsoft Entra ID / Azure AD
- Role-Based Access Control (RBAC)
- MDM Integration (JAMF)
- SaaS Application Federation
- Conditional Access & Security Policies
- Identity Lifecycle Management

---

## 🧠 Key Takeaways
This project reflects real-world **cloud identity engineering** and **IT governance** practices for a hybrid educational environment.
By combining **Microsoft Entra ID** with **Apple Federation** and **SaaS tools**, we established a **secure and user-friendly ecosystem** for staff and students.

---
