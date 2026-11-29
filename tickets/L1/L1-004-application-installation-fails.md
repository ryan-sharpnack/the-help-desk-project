# [L1-004: Application Installation Fails

## User-Reported Issue

The user reports being unable to install an application on their Windows 11 workstation. The installation process does not complete successfully. 

An investigation is required to identify the cause, determine whether user permissions or software deployment requirements are contributing factors, and complete the installation if appropriate.

| Field | Details |
|---|---|
| **Ticket ID** | L1-004 |
| **Status** | Resolved |
| **Difficulty** | Intermediate |
| **Category** | Windows; Software Deployment; Permissions |
| **Environment Type** | Homelab |
| **Author** | ryan-sharpnack |
| **Date Closed** | 2026-11-28 |

## Environment

- **Physical Host:** Dell OptiPlex 3040
- **Physical Memory:** 16 GB RAM
- **Processor:** Intel Core i5-6500 @ 3.20 GHz
- **Hypervisor:** Proxmox VE
- **Virtual Machine:** VM 100 — WIN11-CLIENT
- **Virtual Machine Memory:** 8 GB RAM
- **Operating System:** Windows 11 Enterprise Evaluation, Version 26H2
- **Standard User Account:** labuser
- **Standard User Group Membership:** Users
- **Application:** 7-Zip 26.06 x64

## Problem Description

The user attempted to install 7-Zip on a Windows 11 workstation using a standard user account.

When the installer was launched, Windows displayed a UAC credential prompt requesting administrator credentials. The installation could not proceed without administrative authorization.

The investigation focused on account permissions, installer verification, administrative elevation, software deployment, and application accessibility following installation.

## Business Impact

The inability to install required software can prevent users from accessing tools needed to perform their work.

In a managed enterprise environment, software installation restrictions help enforce security policies and prevent unauthorized software deployment.

The issue prevented the standard user from independently authorizing the installation. No system outage or data loss occurred.

## Symptoms

- User unable to independently authorize the application installation.
- Windows displayed a UAC credential prompt requesting administrator credentials.
- The installer identified its publisher as Unknown.
- Application installation required administrative authorization.

## Troubleshooting

1. **Step:** Examine the User Account and Group Membership
   **Why:** Establish whether the account attempting the installation has local administrative privileges.
   **Action:** Opened Computer Management and examined the local user account and group membership for labuser.
   **Results:**

   - Account: labuser
   - Account type: Standard user
   - Local group membership: Users
   - No membership in the local Administrators group was established.
  
   **Finding:** The account operates with standard-user privileges and does not have local administrative group membership.

2. **Step:** Obtain the Application Installer
   **Why:** Identify a legitimate application installer suitable for testing software deployment and Windows permission controls.
   **Action:** Downloaded the 64-bit Windows installer for 7-Zip 26.06 from the official 7-Zip website.

   **Installer Details:**

   Field: Application, Version, Architecture, Installer, Download Location

   Value: 7-Zip, 26.06, x64, 7z2606-x64.exe, C:\Users\labuser\Downloads

   **Finding:** The application installer was downloaded successfully.

3. **Step:** Attempt Installation Using the Standard User Account
   **Why:** Observe how Windows handles an installation initiated by a standard user when administrative authorization is required.
   **Action:** While logged in as labuser, opened the Downloads folder and double-clicked 7z2606-x64.exe without selecting Run as administrator.
   **Results:**

   Windows displayed a UAC credential prompt with the following information:

   - Application: 7z2606-x64.exe
   - Publisher: Unknown
   - File Origin: Hard drive on this computer
   - Program Location: C:\Users\labuser\Downloads\7z2606-x64.exe
  
   The prompt requested administrator credentials before allowing the operation to proceed.

   No installation was completed at this stage.

   **Finding:** Windows required administrative authorization for the installation operation. The standard user could initiate the installer but could not independently authorize the elevated operation.

4. **Step:** Verify Installer Integrity Using SHA-256
   **Why:** Compare the downloaded installer against the published SHA-256 checksum before authorizing its execution.
   **Action:** Dismissed the UAC prompt and opened PowerShell under the labuser account.

   The initial attempt to retrieve the file using the expected path did not locate it. The Downloads directory was then queried to identify the installer.

   The following command was used:

   Get-ChildItem "$env:USERPROFILE\Downloads" -Filter "7z*.exe" | Get-FileHash -Algorithm SHA256

   **Results:**

   The installer was located successfully, and the calculated SHA-256 hash was: 9B697F65ECC2D9B0152F5EE96D72DDE522A7827690349D9307935DACF40F42EC

   The calculated hash matched the published SHA-256 checksum used for comparison.

   **Finding:** The downloaded installer matched the expected checksum. This provided an integrity check against the published hash. Windows continued to display Unknown Publisher in the UAC prompt.

5. **Step:** Authorize Installation Through UAC
   **Why:** Complete the installation using authorized administrative credentials without changing the standard user's account privileges.
   **Action:** Returned to the installer and initiated the installation again.

   When Windows displayed the UAC credential prompt, entered the authorized administrator credentials and selected the install option.

   **Results:**

   - Administrative authorization was accepted.
   - The installer proceeded successfully.
   - The application installation completed.
   - A new 7-Zip directory appeared under C:\Program Files.
  
   **Finding:** The installation completed successfully after administrative authorization was provided. The standard user's group membership was not changed.

6. **Step:** Verify Application Accessibility Under the Standard User Account
   **Why:** Confirm that the installed application can be used by the original standard user without requiring permanent administrative privileges.
   **Action:** While logged in as labuser, opened the Windows Start menu, searched for 7-Zip File Manager, and launched the application.
   **Results:** 7-Zip File Manager opened successfully under the labuser account.
   **Finding:** The application was accessible to the original standard user following installation.

7. **Step:** Verify the Installed Executable
   **Why:** Confirm that the application executable exists in the expected installation directory.
   **Action:** Opened PowerShell under labuser and executed: Get-Item "C:\Program Files\7-Zip\7zFM.exe" | Select-Object Name, FullName, Length, LastWriteTime

   **Results:**

   Property: Name, Full Name, Length, Last Write Time

   Observed Value: 7zFM.exe, C:\Program Files\7-Zip\7zFM.exe, 1001472 bytes, 11/6/2026 2:00:00 AM

   **Finding:** The 7-Zip File Manager executable was present in the expected installation directory.

## Root Cause

**Insufficient privileges to authorize an elevated installation operation.**

The labuser account was configured as a standard local user and was not a member of the local Administrators group.

When the 7-Zip installer was launched, Windows requested administrative credentials through UAC. The standard user could not independently authorize the operation.

The installation succeeded after an authorized administrator supplied the required credentials.

## Resolution

The application was installed successfully using authorized administrative credentials through the Windows UAC prompt.

The installation was completed under:

C:\Program Files\7-Zip

The original labuser account remained a standard user and retained its existing group membership.

No changes were made to the account's privileges or local group membership.

## Verification

The following conditions were confirmed:

- The 7-Zip installer matched the published SHA-256 checksum used for comparison.
- Windows accepted the authorized administrator credentials through UAC.
- The installation completed successfully.
- The C:\Program Files\7-Zip installation directory was created.
- The 7zFM.exe executable was present in the expected directory.
- 7-Zip File Manager launched successfully under the original labuser standard account.
- The user's standard account permissions were not elevated or modified.

**Verification Outcome:** Successful. The application was installed and confirmed operational under the original standard user account.

## User Communication and Closure

The installation was completed after an authorized administrator provided credentials through the Windows UAC prompt.

The application was subsequently launched and verified under the original standard user account.

The user account remained a standard user, and no unnecessary permission changes were made.

The ticket was marked Resolved following successful installation and verification.

## Lessons Learned and Escalation Considerations

- Windows UAC enforces privilege elevation when an operation requires administrative authorization.
- Standard users can initiate certain installation operations without having the authority to approve elevated actions.
- Administrative credentials should be supplied only by an authorized administrator.
- Standard-user accounts should not be added to the local Administrators group simply to accommodate an individual software installation.
- Installer integrity should be checked before execution when appropriate.
- A successful installation does not automatically establish that an application is accessible to the intended user. Application launch and accessibility should be verified.
- System-wide installations under C:\Program Files commonly require administrative authorization.
- In a production environment, software deployment may be controlled through endpoint management platforms, application allowlisting, or organizational software installation policies.

If installation had continued to fail after administrative authorization, further investigation could include reviewing installer logs, Windows Event Viewer, application compatibility, endpoint security controls, and organizational software deployment restrictions.

## Supporting Material

**YouTube Walkthrough:** [L1-004 | Windows Software Installation & UAC Permissions](https://www.youtube.com/watch?v=FiVge0--3MQ)

---

**Submission Checklist**

## Submission Checklist

- [x] Removed passwords, keys, tokens, and other secrets.
- [x] Redacted real IP addresses, hostnames, usernames, personal information, and employer-related information where necessary. Intentionally created homelab accounts, VM names, and test identifiers may remain.
- [x] Verified commands and configurations where possible.
- [x] Accurately represented the environment and whether the work was performed in a homelab or production environment.
- [x] Created original documentation and used no third-party material without appropriate rights.
- [x] Reviewed GitHub Markdown formatting and verified links.
- [x] Recorded and published the YouTube walkthrough, if applicable, and added the link to this ticket.

### Ticket Completion

- [x] Ticket metadata completed.
- [x] User-reported issue documented.
- [x] Problem description and symptoms documented.
- [x] Troubleshooting steps recorded in chronological order.
- [x] Commands, configurations, and observed results documented where applicable.
- [x] Root cause identified or explicitly documented as inconclusive.
- [x] Resolution or investigation outcome documented.
- [x] Verification performed and limitations disclosed.
- [x] Remaining cleanup tasks or artifacts disclosed, if applicable.
- [x] Unrelated accounts, systems, and configurations were not modified.
