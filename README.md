# Tier 1 Helpdesk & Service Desk Ticket Resolution Portfolio

## 📌 Project Overview
This repository serves as a practical, hands-on portfolio of entry-level IT Support and Service Desk ticket resolutions. Scenarios were completed using enterprise simulation labs, focusing on Tier 1 user support, Active Directory administration, network diagnostics, and ITSM ticketing workflows.

---

### Ticket #INC0012853: New Hire User Provisioning & Group Assignment
* **User Issue:** HR submitted a onboarding request for a new employee needing computer access, email setup, and security group permissions.
* **Environment:** Windows Server / Active Directory Users & Computers (ADUC) / Microsoft 365
* **Diagnosis:** Identified required department, manager, and role-based permissions based on the onboarding ticket request.
* **Action Taken:**
  * Created a new user object in the appropriate Organizational Unit (OU) with standard naming conventions (`First.Last`).
  * Configured user account details including display name, username, and primary SMTP email address.
  * Added the new user to three required Active Directory groups (Department Group, Shared Storage Access Group, and Distribution List).
* **Result:** User account successfully provisioned and verified in Active Directory. Ticket resolved.
  
---

### Ticket #NET17941602502962: Remote User VPN Disconnection & Stale DNS Resolution
* **User Issue:** Remote employee in Marketing lost VPN connection and could not reach corporate network resources or internal drives.
* **Environment:** Windows 11 / Remote (Work-From-Home) / Enterprise VPN Client
* **Impact:** High — Remote user completely cut off from internal business systems and file servers.
* **Diagnosis:** Identified stale local DNS cache on the client machine preventing the VPN client from re-establishing a secure tunnel to the gateway.
* **Action Taken:**
  * Initiated a secure Remote Desktop (RDP) session to connect directly to the user's remote workstation.
  * Launched terminal/command line interface as Administrator.
  * Executed `ipconfig /flushdns` to clear outdated/corrupted DNS entries.
  * Performed a controlled remote reboot of the workstation to re-initialize network adapters.
  * Guided the user through signing back into their desktop using their credentials.
  * Launched the enterprise VPN client and verified successful authentication and tunnel establishment.
* **Result:** Corporate VPN connected successfully, internal network reachability restored, and user verified full access to internal marketing resources. Issue resolved.

---

### Ticket #INC0012860: Cross-Department Transfer Access Control & Permission Revocation
* **User Issue:** Employee transferred from Engineering to IT Infrastructure and required access to new team file shares and toolsets while revoking legacy access.
* **Environment:** Active Directory Users & Computers (ADUC) / Enterprise Role-Based Access Control (RBAC)
* **Diagnosis:** Verified transfer request and confirmed target security groups required for IT Infrastructure versus legacy Engineering permissions.
* **Action Taken:**
  * Located the target user object in Active Directory and navigated to the **Member Of** / Groups settings.
  * Applied the **Principle of Least Privilege** by removing user membership from all legacy Engineering security groups to prevent permission creep.
  * Provisioned user membership into required IT Infrastructure security groups to grant appropriate folder and toolset access.
  * Verified updated group memberships and documented security audit trail in the ticketing system.
* **Result:** User access successfully updated to reflect new role; legacy permissions revoked per company security policy. Ticket resolved.

---

### Ticket #INC962347: Network Printer Mapping & Connection Failure
* **User Issue:** User on Floor 3 unable to send print jobs to shared network printer ("Floor 3 Printer C").
* **Environment:** Windows 11 Enterprise / TCP/IP Network Printing / Remote Desktop Protocol (RDP)
* **Diagnosis:** Identified incorrect port configuration and invalid host mapping on the client workstation preventing communication with the print queue.
* **Action Taken:**
  * Network verified the target printer's static IP address and hostname via network management console.
  * Established a Remote Desktop (RDP) session to the user's workstation.
  * Removed the disconnected/stale printer instance from Windows **Settings > Devices & Printers**.
  * Manually re-added the network printer using its direct Hostname / TCP/IP address and verified driver installation.
  * Sent a test print page to confirm hardware communication and queue clearance.
* **Result:** Floor 3 Printer C re-mapped successfully; test page printed without error. Ticket resolved.

---

### Ticket #INC589623: New Hire Onboarding - Marketing Designer Access Provisioning
* **User Issue:** HR submitted an onboarding request for a new marketing designer needing computer access, email setup, and specific departmental security group permissions.
* **Environment:** Windows Server / Active Directory Users & Computers (ADUC) / Microsoft 365
* **Diagnosis:** Identified required department, manager, and role-based permissions based on the onboarding ticket request, specifically requiring marketing team access and network printer mapping.
* **Action Taken:**
* Created a new user object in the appropriate Organizational Unit (OU) with standard naming conventions (First.Last).Configured user account details including display name, username, primary SMTP email address, and temporary secure credentials.Added the new user to the SG-Marketing-Team security group for shared drive access and the SG-Print-Marketing-HQ security group for regional color printer mapping.
* **Result:** User account successfully provisioned, licensed in Microsoft 365, and verified in Active Directory with correct printer group policies applied. Ticket resolved.  

---

### Ticket #INC0012855: Network Printer Showing Offline - TCP/IP Reconnection & Port Re-mapping

* **User Issue:** User reported that their office printer has been showing as offline and failing to print since yesterday, suspecting the issue began following network maintenance over the weekend. Restarting the local computer did not resolve the offline status.

* **Environment:** Windows 10/11 Workstation / Network Print Server / TCP/IP Network Printer

* **Diagnosis:** Checked internal IT documentation under Tools > Documentation and verified the correct static IP address for the target print server and printer. Determined that the local printer queue had lost communication with the host IP address due to post-maintenance network routing changes.

* **Action Taken:**

* Remotely connected to the user's desktop via remote support tools.

* Navigated to Settings > Devices > Printers & Scanners, located the offline printer, and completely removed the unresponsive device queue.

* Selected "Add a printer or scanner" and clicked the prompt stating "The printer that I want isn't listed."

* Chose the option to "Add a printer using a TCP/IP address or hostname" and entered the correct printer IP address retrieved from documentation.

* Completed the wizard to establish a direct TCP/IP port connection and successfully ran a test print page.

* **Result:** Test page printed successfully, and the user confirmed that normal printing functionality has been restored. Ticket resolved.

---

* ### Ticket INC576398: Mobile Email Application Synchronization Failure

* **User Issue:**
A user reported an inability to access their corporate email account via the native mobile application on their smartphone. The user was unable to send or receive messages.

### Troubleshooting Methodology
1. **Scope Isolation**: Verified whether the issue persisted across platforms by confirming the user could successfully access their account via webmail and a desktop client. Confirming webmail access isolated the fault to the local mobile device configuration.
2. **Application Reset**: Instructed the user to completely uninstall the email application to clear corrupted cache and preferences.
3. **Reinstallation**: Guided the user through downloading a fresh installation of the official client from the respective app store, followed by re-entering their credentials.
