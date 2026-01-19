# Guide: Installing and Configuring Certification Authority (AD CS)

This technical documentation outlines the process of setting up a Root Certification Authority on Windows Server 2016 to support a Public Key Infrastructure (PKI).

---

## 1. Role Installation
1.  **Open Server Manager:** Select **Add roles and features**.
2.  **Select Installation Type:** Choose **Role-based or feature-based installation** and click **Next** until you reach the Server Roles list.
3.  **Active Directory Certificate Services:** Check the box for this role and click **Add Features** in the popup window.
4.  **Role Services:** On the specific AD CS role services page, ensure **Certification Authority** is the only service selected for a standard setup.
5.  **Finalize:** Click **Next** through the remaining screens and select **Install**.

---

## 2. Post-Deployment Configuration
Once the role is installed, you must configure the CA to make it functional.

1.  **Access Configuration:** Click the **yellow warning triangle** in the Server Manager top bar and select **Configure Active Directory Certificate Services**.
2.  **Credentials:** Confirm the administrator account is correct and click **Next**.
3.  **Select Service:** Check the box for **Certification Authority** and click **Next**.
4.  **Setup Type:** Choose **Enterprise CA** (this integrates the CA with Active Directory).
5.  **CA Type:** Choose **Root CA** if this is your first certificate server in the environment.
6.  **Private Key:** Select **Create a new private key**.
7.  **Cryptography:** Leave the default settings (**SHA256** and **RSA 2048-bit**) unless specific vendor requirements state otherwise.
8.  **CA Name:** Review the common name (it will default to your server name and domain) and click **Next**.
9.  **Validity Period:** Set the expiration for the Root CA; the default is **5 years**.
10. **Confirmation:** Review the database and log file locations and click **Configure**.



---

## 3. Post-Installation Verification
1.  **Open Management Console:** Navigate to **Tools** > **Certification Authority**.
2.  **Verify Status:** Ensure a green checkmark appears on your CA name.
3.  **Review Folders:** You can now manage the following:
    * **Revoked Certificates:** Certificates that are no longer valid.
    * **Issued Certificates:** Active certificates currently in use.
    * **Pending Requests:** Certificates waiting for manual administrator approval.