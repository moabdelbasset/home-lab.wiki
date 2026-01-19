# Documentation: Installing and Configuring Active Directory (Windows Server 2016)

This document outlines the standard procedure for deploying Active Directory Domain Services (AD DS) using the Server Manager GUI.

---

## 1. Prerequisites
Before starting the installation, it is recommended to complete these two steps to prevent future configuration errors:

* **Set a Static IP Address:** Ensure the server has a fixed IP to maintain DNS stability.
* **Rename the Server:** Change the server name to a standard naming convention (e.g., `DC01`) before promotion.

---

## 2. Phase 1: Installing the AD DS Role
1.  **Open Server Manager:** Launch from the Start menu or run `servermanager.exe`.
2.  **Add Roles and Features:** Click the option on the dashboard and click **Next** through the "Installation Type" (Role-based) and "Server Selection" screens.
3.  **Select Active Directory Domain Services:** Check this box in the Server Roles list.
4.  **Add Features:** A popup will appear; click **Add Features** to include the required management tools.
5.  **Confirm Installation:** Click **Next** until you reach the confirmation page, then click **Install**.



---

## 3. Phase 2: Promoting to Domain Controller
Once the role is installed, you must configure the domain.

1.  **Start Promotion:** Click the notification flag in Server Manager and select **Promote this server to a domain controller**.
2.  **Deployment Configuration:** * Select **Add a new forest**.
    * Enter your **Root domain name** (e.g., `corp.contoso.com` or `internal.local`).
3.  **Domain Controller Options:** * Set the Forest and Domain functional levels (default is 2016).
    * Enter a **Directory Services Restore Mode (DSRM)** password and store it safely.
4.  **DNS & NetBIOS:** Click **Next** through the DNS Delegation and NetBIOS name screens.
5.  **Paths:** Keep the default paths for the Database, Log files, and SYSVOL folders.
6.  **Prerequisites Check:** The wizard will verify your system. Once it passes, click **Install**.



---

## 4. Post-Installation
* **Automatic Restart:** The server will automatically reboot to apply the AD changes.
* **Verification:** After rebooting, log in using the Domain Administrator credentials (e.g., `DOMAIN\Administrator`).
* **Management Tools:** Use **Active Directory Users and Computers** found under "Windows Administrative Tools" to manage your new domain.
