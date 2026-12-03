# [L1-009: User Receives an Access-Denied Error]

## User-Reported Issue

The simulated user reports receiving an Access Denied message when attempting to access a restricted folder on their Windows 11 workstation.

The investigation focuses on determining whether the user's account, group membership, or NTFS permissions are preventing access to the requested resource.

| Field | Details |
|---|---|
| **Ticket ID** | L1-009 |
| **Status** | Completed |
| **Difficulty** | Intermediate |
| **Category** | Windows; Identity and Access; NTFS Permissions |
| **Environment Type** | Homelab |
| **Author** | ryan-sharpnack |
| **Date Closed** | 2026-12-02 |

## Environment

- **Physical Host:** Dell OptiPlex 3040
- **Physical Memory:** 16 GB RAM
- **Processor:** Intel Core i5-6500 @ 3.20 GHz
- **Hypervisor:** Proxmox VE
- **Virtual Machine:** VM 100 — WIN11-CLIENT
- **Virtual Machine Memory:** 8 GB RAM
- **Operating System:** Windows 11 Enterprise Evaluation, Version 26H2
- **Administrative Account:** labadmin
- **Standard User Account:** labuser
- **Additional Local Account:** profiletest
- **Test Resource:** C:\HelpDeskLab\Restricted
- **Test Files:** Confidential.txt and Access-Control-Test.txt
- **Access Control:** Windows NTFS permissions

## Problem Description

The simulated user attempts to access a restricted folder on their Windows 11 workstation but receives a message indicating that they do not currently have permission to access the folder.

The investigation examines the user's account privileges, local group membership, and the folder's NTFS access control list (ACL).

A controlled access restriction is introduced by configuring the test folder to grant Full Control to the local Administrators group and SYSTEM, without granting an Allow permission to the standard user account.

The objective is to identify the permission issue and restore appropriate access without granting unnecessary administrative privileges.

## Business Impact

Users who cannot access required files or folders may be unable to perform routine work, retrieve business documents, or complete assigned tasks.

Incorrect NTFS permissions can prevent legitimate users from accessing resources, while overly permissive configurations can expose sensitive information or allow unauthorized modifications.

Resolving access-denied incidents requires identifying the affected account, examining applicable permissions, and granting only the access necessary for the user's responsibilities.

## Symptoms

- The standard user receives an Access Denied message when attempting to access the restricted folder.
- Windows displays a permission prompt stating that the user does not currently have permission to access the folder.
- The standard user cannot inspect the restricted folder's ACL using icacls.
- The administrative account can inspect the folder's permissions.
- The initial ACL grants Full Control to Administrators and SYSTEM.
- The standard user has no applicable Allow permission on the restricted folder.
- After remediation, the standard user can access the folder, modify an existing file, and create a new file.

## Troubleshooting

1. **Step:** Verify the Current User Identity
   **Why:** Establish which Windows account is being used to administer the workstation and perform the initial investigation.
   **Action:** Opened PowerShell as Administrator and executed: whoami
   **Result:** PowerShell returned the administrative account in the hostname\labadmin format.
   **Finding:** The workstation was being administered using the intended local administrative account.

2. **Step:** Review Local User Accounts
   **Why:** Identify the existing local accounts and determine whether the affected user account is available for the exercise.
   **Action:** Executed: Get-LocalUser | Select-Object Name, Enabled, PrincipalSource
   **Result:** The following local accounts were identified as enabled:

   - labadmin
   - labuser
   - profiletest
  
   **Finding:** The workstation contained an enabled standard user account suitable for reproducing the access-denied scenario.

3. **Step:** Examine Local Users Group Membership
   **Why:** Establish the existing local Users group membership before introducing the controlled access restriction.
   **Action:** Executed: Get-LocalGroupMember -Group "Users"
   **Result:** The output included labadmin, labuser, and profiletest, along with the Authenticated Users and Interactive groups.
   **Finding:** The local user accounts were represented in the Users group. Additional verification of administrative membership was required.

4. **Step:** Verify Administrative Group Membership
   **Why:** Determine whether labuser had administrative privileges that could affect the access-control investigation.
   **Action:** Executed: Get-LocalGroupMember -Group "Administrators"

   Also inspected the labuser account: Get-LocalUser -Name "labuser" | Format-List *

   **Result:** The Administrators group contained Administrator and labadmin. The labuser account was a standard local workstation account.
   **Finding:** labuser was not a member of the local Administrators group.

5. **Step:** Create the Restricted Test Folder
   **Why:** Establish a dedicated resource for reproducing and investigating an NTFS access-denied condition without modifying unrelated folders or files.
   **Action:** Executed the following commands using elevated PowerShell: New-Item -Path "C:\HelpDeskLab\Restricted" -ItemType Directory -Force

   Created a test document: Set-Content -Path "C:\HelpDeskLab\Restricted\Confidential.txt" -Value "L1-009 Access Control Test"

   **Result:** The restricted folder and initial test document were created successfully.

   **Finding:** A dedicated test resource was available for the access-control exercise.

6. **Step:** Remove Inherited Permissions
   **Why:** Establish a controlled permission configuration by preventing the restricted folder from inheriting its existing parent-folder permissions.
   **Action:** Executed: icacls "C:\HelpDeskLab\Restricted" /inheritance:r
   **Result:** The inheritance-removal command completed, allowing the folder's permissions to be configured independently.
   **Finding:** The test folder was prepared for an explicitly defined ACL.

7. **Step:** Grant Full Control to Administrators and SYSTEM
   **Why:** Preserve administrative and system access while restricting access for the standard user account.
   **Action:** Executed: icacls "C:\HelpDeskLab\Restricted" /grant:r "SYSTEM:(OI)(CI)(F)" "Administrators:(OI)(CI)(F)"
   **Result:** Administrators and SYSTEM were configured with Full Control permissions. The initial permission inspection confirmed both entries.
   **Finding:** The restricted folder was configured to allow administrative and system access without granting labuser an applicable Allow permission.

8. **Step:** Reproduce the Access-Denied Condition
   **Why:** Confirm that the configured permissions produced the reported user experience.
   **Action:** Signed out of labadmin and signed in using the standard labuser account. Opened File Explorer and navigated to: C:\HelpDeskLab\Restricted

   Attempted to access the folder.

   **Result:** Windows displayed a modal message stating that the user did not currently have permission to access the folder. The available options were Continue and Cancel. The Cancel option was selected to preserve the test configuration.
   **Finding:** The access-denied condition was successfully reproduced under the standard user account.

9. **Step:** Examine the Affected User's Security Identity
   **Why:** Verify the identity and group memberships of the account experiencing the access-denied condition.
   **Action:** Opened a standard, non-elevated PowerShell session as labuser and executed: whoami

   Then: whoami /groups

   Finally: icacls "C:\HelpDeskLab\Restricted"

   **Result:**

   - whoami identified the current account as labuser.
   - The security group information did not include local Administrators membership.
   - The attempt to inspect the restricted folder's ACL returned Access Denied.
  
   **Finding:** The affected account was a standard user and could not inspect the restricted folder's permissions from its current security context.

10. **Step:** Inspect the Folder's ACL Using the Administrative Account
    **Why:** Examine the actual access control entries from an account authorized to inspect the restricted folder.
    **Action:** Signed out of labuser, signed back in as labadmin, opened elevated PowerShell, and executed: icacls "C:\HelpDeskLab\Restricted"

    Also executed: Get-Acl "C:\HelpDeskLab\Restricted" | Format-List Owner, AccessToString

    **Result:**

    The ACL inspection confirmed:

    - Administrators: Full Control, with object and container inheritance.
    - SYSTEM: Full Control, with object and container inheritance.
    - labuser: No applicable Allow entry.
   
    **Finding:** The restricted folder's NTFS permissions did not grant labuser access. This explained the access-denied behavior.

11. **Step:** Grant the Standard User Modify Permissions
    **Why:** Restore the user's ability to work with the folder's contents without granting unnecessary administrative or security-management privileges.
    **Action:** Executed the following command in elevated PowerShell: icacls "C:\HelpDeskLab\Restricted" /grant "labuser:(OI)(CI)(M)"
    **Result:** The permission change was confirmed.

    The intended permissions were:

    - Administrators: Full Control.
    - SYSTEM: Full Control.
    - labuser: Modify.
   
    **Finding:** The standard user received Modify permissions, with inheritance for files and subfolders, while existing administrative and system permissions were retained.

12. **Step:** Verify Folder and File Access as labuser
    **Why:** Confirm that the permission correction restored the user's ability to access the restricted resource.
    **Action:** Signed out of labadmin and signed in as labuser. Opened: C:\HelpDeskLab\Restricted

    Opened the existing Confidential.txt file.

    **Result:** The folder and original file were accessible.
    **Finding:** The standard user could access the restricted folder and its existing document after remediation.

13. **Step:** Verify Modify Permissions
    **Why:** Confirm that the assigned Modify permission allowed the user to change existing files and create new files.
    **Action:** While signed in as labuser:

    - Opened Confidential.txt.
    - Appended text and saved the existing document.
    - Created a new file named Access-Control-Test.txt.
    - Opened the newly created file.
   
    **Result:** All operations completed successfully.
    **Finding:** The standard user could read, modify, create, and access files within the restricted folder.

14. **Step:** Verify Final Permissions and Administrative Access
    **Why:** Ensure that the remediation did not remove existing administrative or system privileges and that the final ACL reflected the intended least-privilege configuration.
    **Action:** Signed out of labuser and signed back in as labadmin. Opened elevated PowerShell and executed: icacls "C:\HelpDeskLab\Restricted"

    Then: Get-Acl "C:\HelpDeskLab\Restricted" | Format-List Owner, AccessToString

    Finally: Get-ChildItem "C:\HelpDeskLab\Restricted"

    **Result:** All final checks passed.

    The intended permission assignments remained in place:

    - Administrators retained Full Control.
    - SYSTEM retained Full Control.
    - labuser retained Modify permissions.
    - Both test files were present and accessible to the administrative account.
   
    **Finding:** The remediation was successful, the intended ACL was preserved, and administrative access remained operational.

## Root Cause

Missing NTFS Allow permission for the standard user account.

The restricted folder's access control list granted Full Control to the local Administrators group and SYSTEM but did not grant labuser an applicable Allow permission.

Because labuser was not a member of the local Administrators group and had no applicable permission granting access to the folder, Windows denied the access request.

The issue was caused by the folder's NTFS permissions rather than an account authentication failure or an incorrect password.

## Resolution

The restricted folder was configured to grant the standard user Modify permissions while retaining Full Control for Administrators and SYSTEM.

The following command was used: icacls "C:\HelpDeskLab\Restricted" /grant "labuser:(OI)(CI)(M)"

Permission flags:

- **OI:** Object Inherit — files inherit the permission.
- **CI:** Container Inherit — subfolders inherit the permission.
- **M:** Modify — permits reading, writing, creating, and deleting files and folders, without granting Full Control.

No changes were made to the user's account type, local group membership, or administrative privileges.

No unrelated folders, accounts, or system configurations were modified.

## Verification

The following post-remediation checks were completed successfully:

- labuser accessed the restricted folder.
- labuser opened the existing Confidential.txt file.
- labuser modified and saved the existing file.
- labuser created Access-Control-Test.txt.
- labuser successfully accessed the newly created file.
- Administrators retained Full Control.
- SYSTEM retained Full Control.
- labuser retained Modify permissions.
- The administrative account successfully inspected the final ACL and folder contents.

**Verification Outcome:** Successful. The standard user's access was restored without granting unnecessary administrative privileges or removing existing administrative and system permissions.

## User Communication and Closure

The simulated access-denied incident was traced to missing NTFS permissions for the standard user account.

Modify permissions were granted to labuser, restoring access to the restricted folder and allowing the user to work with its contents.

Post-remediation tests confirmed that the user could open and modify an existing file and create and access a new file.

The final permission inspection confirmed that Administrators and SYSTEM retained Full Control, while labuser received only Modify permissions.

The simulated incident was marked Completed following successful remediation and verification.

## Lessons Learned and Escalation Considerations

- Verify the affected user's identity before investigating access permissions.
- Distinguish authentication problems from authorization problems.
- Confirm local group membership when investigating Windows access issues.
- Understand how NTFS access control lists determine access to files and folders.
- Use icacls to inspect and modify NTFS permissions.
- Use Get-Acl to examine access control information through PowerShell.
- Understand the distinction between Full Control, Modify, Read and Execute, and Read permissions.
- Understand how object and container inheritance affect files and subfolders.
- Avoid granting Full Control when Modify permissions are sufficient.
- Avoid unnecessary explicit Deny entries when an appropriate Allow configuration can achieve the required access restriction.
- Verify access using the affected user's account rather than relying exclusively on administrative testing.
- Confirm that existing administrative and SYSTEM permissions remain intact after remediation.
- Apply the principle of least privilege when granting access to restricted resources.

In a production environment, further investigation may be necessary if access-denied errors involve network shares, Active Directory security groups, Group Policy, file-server permissions, or multiple layers of access control.

For shared folders, both share permissions and NTFS permissions must be evaluated because the effective network access level is constrained by both.

Escalation may be appropriate when permissions are controlled centrally, the resource is hosted on another server, access affects multiple users, or the requested permission change requires approval from the resource owner or security team.

---

**Submission Checklist**

## Submission Checklist

- [x] Removed passwords, keys, tokens, and other secrets.
- [x] Redacted or replaced real IP addresses, hostnames, usernames, and personal or employer information where necessary.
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
