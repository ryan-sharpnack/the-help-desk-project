# [L1-006 — Workstation Cannot Obtain Network Connectivity]

## User-Reported Issue

A user reports that their Windows workstation cannot establish network connectivity. The workstation is unable to communicate with the local network or access external network resources.

| Field | Details |
|---|---|
| **Ticket ID** | L1-006 |
| **Status** | Resolved |
| **Difficulty** | Intermediate |
| **Category** | Windows; Networking; Connectivity |
| **Environment Type** | Homelab |
| **Author** | ryan-sharpnack |
| **Date Closed** | 2026-11-28 |

## Environment

- **Host Platform:** Proxmox VE
- **Virtual Machine:** WIN11-CLIENT
- **VM ID:** 100
- **Operating System:** Windows 11 Enterprise Evaluation
- **Network Adapter:** Red Hat VirtIO Ethernet Adapter
- **Virtual Network Bridge:** vmbr0

## Problem Description

The Windows 11 workstation experienced a complete loss of network connectivity after its virtual Ethernet network adapter was disconnected through the Proxmox VE hypervisor.

The workstation could no longer communicate with its default gateway or access external network resources.

The issue was intentionally introduced in the homelab to simulate a workstation connectivity incident and provide a controlled troubleshooting exercise.

## Business Impact

The simulated issue prevented the workstation from accessing network-dependent resources and services.

In an enterprise environment, this type of failure could interrupt access to internal applications, shared resources, internet-based services, and other business-critical systems.

## Symptoms

- Workstation unable to establish network connectivity.
- Windows reported the Ethernet adapter as disconnected.
- Gateway connectivity test failed with a destination host unreachable response.
- External network connectivity was unavailable while the adapter was disconnected.

## Troubleshooting

1. **Step:** Examine the Initial Network Configuration
   **Why:** Establish the workstation's existing network configuration and identify the active network adapter before introducing the simulated failure.
   **Action:** Opened PowerShell and executed: ipconfig /all

   The network adapter status was also examined using: Get-NetAdapter

   **Results:**

   - Network adapter: Red Hat VirtIO Ethernet Adapter
   - IPv4 address: 192.168.x.x/24
   - Default gateway: 192.168.x.x
   - Adapter status: Up
  
   **Finding:** The Ethernet adapter was operational, and the workstation had an established IPv4 configuration before the simulated failure.

2. **Step:** Verify Baseline Network Connectivity
   **Why:** Determine whether the workstation can communicate with its local TCP/IP stack, default gateway, and an external IP address.
   **Action:** Executed the following commands in PowerShell:

   ping 127.0.0.1

   ping [redacted-default-gateway]

   ping 8.8.8.8

   **Results:** All three connectivity tests succeeded.

   - Local TCP/IP stack responded successfully.
   - Default gateway responded successfully.
   - External IP connectivity to 8.8.8.8 succeeded.
  
   **Finding:** The workstation had functioning local TCP/IP, local network connectivity, and external IP connectivity before the fault was introduced.

3. **Step:** Verify DNS Resolution and Domain Connectivity
   **Why:** Determine whether the workstation can resolve domain names and communicate with external resources using DNS.
   **Action:** Executed: nslookup microsoft.com

   ping microsoft.com

   **Results:** Both commands succeeded.

   - DNS resolution for microsoft.com completed successfully.
   - The workstation successfully communicated with microsoft.com.
  
   **Finding:** DNS resolution and domain connectivity were functioning before the simulated failure.

4. **Step:** Introduce the Simulated Network Failure
   **Why:** Create a controlled connectivity incident to evaluate the workstation's behavior and perform network troubleshooting.
   **Action:** Accessed the Proxmox VE management interface and selected VM 100 (WIN11-CLIENT). Navigated to the virtual machine's Hardware configuration, selected Network Device (net0), and enabled the Disconnect option.
   **Results:**

   - The virtual Ethernet connection was intentionally interrupted through the hypervisor.
   - The Windows workstation subsequently lost network connectivity.

   **Finding:** The simulated network failure was successfully introduced through the Proxmox VE virtual network device configuration.

5. **Step:** Examine Network Adapter Status and Connectivity
   **Why:** Determine whether Windows recognizes the network adapter as operational and whether the workstation can still communicate with its default gateway.
   **Action:** Returned to the Windows workstation and executed: Get-NetAdapter

   Network configuration was examined using: ipconfig /all

   Gateway connectivity was tested using: ping [redacted-default-gateway]

   **Results:**

   - Windows reported the Ethernet adapter as disconnected.
   - The adapter was no longer operational.
   - Gateway connectivity testing returned a destination host unreachable response.
  
   **Finding:** The workstation's network connectivity failure was associated with the disconnected virtual Ethernet adapter.

6. **Step:** Identify the Source of the Network Failure
   **Why:** Determine whether the issue originates from the Windows workstation's network configuration or the virtual network infrastructure.
   **Action:** Reviewed the Windows diagnostic findings and examined the virtual network device configuration in Proxmox VE.

   **Results:** The Windows adapter was reported as disconnected, and the Proxmox VE network device configuration confirmed that the Disconnect option had been enabled.
   **Finding:** The virtual Ethernet adapter had been disconnected through the Proxmox VE hypervisor. No evidence indicated a DHCP, DNS, or Windows TCP/IP configuration failure.

7. **Step:** Restore the Virtual Network Connection
   **Why:** Restore workstation connectivity by correcting the identified network infrastructure issue without unnecessarily modifying the Windows network configuration.
   **Action:** Returned to the Proxmox VE management interface and selected VM 100 (WIN11-CLIENT). Navigated to Hardware, selected Network Device (net0), opened Edit, and disabled the **Disconnect** option.
   **Results:**

   - The virtual Ethernet connection was restored.
   - Windows regained Ethernet connectivity.
   - The network adapter became operational again.
  
   **Finding:** Reconnecting the virtual network adapter restored the workstation's network connection.

## Root Cause

**Virtual Ethernet network adapter disconnected through the Proxmox VE hypervisor.**

The virtual machine's network device (net0) had been disconnected through the Proxmox VE hardware configuration, interrupting network connectivity between the Windows 11 guest and the virtual network.

The Windows workstation consequently lost its ability to communicate with the default gateway and external network resources.

## Resolution

The virtual Ethernet network adapter was reconnected through the Proxmox VE hardware configuration by disabling the Disconnect option for Network Device (net0).

The workstation regained network connectivity without requiring modifications to Windows network settings, TCP/IP configuration, DNS settings, DHCP configuration, or network adapter drivers.

## Verification

Following remediation, the workstation's network connectivity was verified using the following checks:

Verification: Network adapter status using Get-NetAdapter, IPv4 configuration using ipconfig /all, Default gateway connectivity, External IP connectivity to 8.8.8.8, DNS resolution using nslookup microsoft.com, Domain connectivity using ping microsoft.com

Result: Successful, Successful, Successful, Successful, Successful, Successful

All six post-remediation checks succeeded.

**Verification Outcome:** Successful. The Ethernet adapter was operational, the workstation had a valid network configuration, and local gateway, external IP, and DNS connectivity were restored.

## User Communication and Closure

The simulated network connectivity issue was resolved by restoring the virtual Ethernet connection through Proxmox VE.

Post-remediation testing confirmed that the workstation could communicate with its default gateway, access external IP addresses, and resolve and reach domain names.

No changes to the workstation's network configuration or user environment were necessary.

The ticket was marked Resolved following successful restoration and verification of network connectivity.

## Lessons Learned and Escalation Considerations

- Establishing a baseline before troubleshooting helps distinguish pre-existing conditions from newly introduced failures.
- Get-NetAdapter and ipconfig /all provide useful information when diagnosing Windows network connectivity issues.
- Connectivity testing should progress from the local TCP/IP stack to the default gateway and external network destinations.
- DNS resolution should be tested separately from basic IP connectivity.
- A disconnected network adapter can prevent a workstation from communicating with its local network and external resources.
- Virtualization platforms introduce an additional layer of network infrastructure that can affect guest operating system connectivity.
- Identifying whether a failure originates within the guest operating system or the underlying virtual infrastructure helps prevent unnecessary configuration changes.
- Post-remediation verification is essential before closing a network-related ticket.

If reconnecting the virtual network adapter had not restored connectivity, further investigation could include examining the Proxmox virtual network bridge, physical host network connectivity, virtual network device configuration, Windows network adapter driver status, DHCP address assignment, and routing configuration.

Escalation would be appropriate if the issue extended beyond the individual virtual machine or required changes to shared network infrastructure.

## Supporting Material

**YouTube Walkthrough:** [L1-006 | Windows Network Connectivity Troubleshooting](https://youtu.be/9wm4K8__ld4)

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
