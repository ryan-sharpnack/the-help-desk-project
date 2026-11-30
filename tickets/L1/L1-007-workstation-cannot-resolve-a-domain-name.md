# [L1-007: Workstation Cannot Resolve a Domain Name]

## User-Reported Issue

The simulated user reports being unable to resolve a domain name from their Windows 11 workstation.

An investigation is required to determine whether DNS configuration or DNS server availability is contributing to the reported issue, distinguish DNS resolution problems from general network connectivity problems, and restore the workstation's original DNS configuration.

| Field | Details |
|---|---|
| **Ticket ID** | L1-007 |
| **Status** | Resolved |
| **Difficulty** | Intermediate |
| **Category** | Windows; Networking; DNS |
| **Environment Type** | Homelab |
| **Author** | ryan-sharpnack |
| **Date Closed** | 2026-11-29 |

## Environment

- **Physical Host:** Dell OptiPlex 3040
- **Physical Memory:** 16 GB RAM
- **Processor:** Intel Core i5-6500 @ 3.20 GHz
- **Hypervisor:** Proxmox VE
- **Virtual Machine:** VM 100 — WIN11-CLIENT
- **Virtual Machine Memory:** 8 GB RAM
- **Operating System:** Windows 11 Enterprise Evaluation, Version 26H2
- **Standard User Account:** labuser
- **Administrative Account:** labadmin
- **Network Adapter:** Red Hat VirtIO Ethernet Adapter
- **Network Configuration:** IPv4 with DHCP enabled

## Problem Description

The simulated incident involved a Windows 11 workstation experiencing a domain name resolution problem.

The investigation focused on examining the workstation's DNS configuration, testing DNS server responsiveness, and distinguishing DNS-related issues from general network connectivity problems.

A controlled DNS configuration fault was introduced by manually assigning an unresponsive IPv4 DNS server address to the Ethernet adapter while leaving the original IPv6 DNS configuration unchanged.

This allowed the investigation to demonstrate how an individual DNS server failure can coexist with successful name resolution through another configured DNS server.

## Business Impact

DNS resolution is essential for accessing network resources and services by hostname rather than IP address.

An unresponsive or incorrectly configured DNS server can prevent users from accessing websites, internal applications, file servers, and other network resources that depend on name resolution.

In an enterprise environment, DNS failures can affect multiple users and services, depending on the scope of the misconfiguration and the availability of alternate DNS servers.

In this exercise, the remaining IPv6 DNS configuration continued to resolve domain names. A complete workstation-wide DNS outage was therefore not observed.

## Symptoms

- The Ethernet adapter initially received DNS server addresses through DHCP.
- The configured IPv4 DNS server was intentionally replaced with an unresponsive address.
- DNS queries directed specifically to the replacement IPv4 DNS server timed out.
- General DNS resolution continued working through the remaining IPv6 DNS configuration.
- External IPv4 connectivity remained operational.
- Restoring the original DHCP-provided DNS configuration returned the workstation to its baseline configuration.

## Troubleshooting

1. **Step:** Examine the Workstation's Network Configuration
   **Why:** Establish the workstation's existing network configuration and identify its DNS servers before making any changes.
   **Action:** Opened PowerShell and reviewed the active network configuration using ipconfig /all.
   **Results:**

   - Connection-specific DNS suffix: redacted
   - Network adapter: Red Hat VirtIO Ethernet Adapter
   - IPv4 address: 192.168.x.x/24
   - DHCP enabled: Yes
   - Default gateway: 192.168.x.x
   - IPv4 DNS server: 192.168.x.x
   - IPv6 DNS server: Original DHCP-provided IPv6 DNS address
  
   **Finding:** The Ethernet adapter had an active IPv4 configuration and DNS servers configured. DHCP was enabled.

2. **Step:** Establish Baseline DNS Resolution
   **Why:** Determine whether the workstation could successfully resolve domain names before introducing a controlled configuration fault.
   **Action:** Executed the following command in PowerShell: nslookup microsoft.com
   **Results:**

   - The DNS server and its address were displayed.
   - A non-authoritative DNS response was returned.
   - The response included the requested domain name and associated addresses.
  
   **Finding:** DNS resolution was functioning before the controlled fault was introduced.

3. **Step:** Verify External IP Connectivity
   **Why:** Determine whether the workstation could communicate with an external IP address independently of DNS resolution.
   **Action:** Executed: ping 8.8.8.8
   **Result:** The ping test completed successfully.
   **Finding:** External IPv4 connectivity was operational.

4. **Step:** Identify the Configured DNS Servers
   **Why:** Identify the DNS server addresses assigned to the active Ethernet adapter and preserve the original configuration before making changes.
   **Action:** Executed: Get-DnsClientServerAddress -AddressFamily IPv4
   **Results:**

   - Ethernet: Original IPv4 DNS server address displayed.
   - Loopback Pseudo-Interface 1: Empty DNS server configuration.

   The original IPv6 DNS server address had also been recorded from the initial network configuration.

   **Finding:** The Ethernet adapter used an IPv4 DNS server, and its original DNS configuration was documented before introducing the controlled fault.

5. **Step:** Attempt to Modify DNS Configuration
   **Why:** Introduce a controlled DNS configuration fault to simulate an unresponsive DNS server.
   **Action:** Attempted to assign a reserved documentation-only IPv4 address as the DNS server using the standard user PowerShell session:

   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "192.0.2.53"

   **Result:** PowerShell returned an error indicating that access to a CIM resource was unavailable to the client.
   **Finding:** The standard user session did not have sufficient privileges to modify the network adapter's DNS configuration.

6. **Step:** Obtain Administrative PowerShell Access
   **Why:** Confirm that the DNS configuration change could be performed using an authorized administrative account.
   **Action:** Opened PowerShell using Run as administrator and authenticated with the labadmin account.

   Executed: whoami

   Then verified group membership: whoami /groups

   **Results:**

   - The current account was displayed as hostname\labadmin.
   - The BUILTIN\Administrators group was present and enabled.

   **Finding:** The elevated PowerShell session had the required administrative privileges to modify the network adapter's DNS configuration.

7. **Step:** Introduce the Controlled DNS Configuration Fault
   **Why:** Simulate an unresponsive IPv4 DNS server while preserving the original IPv6 DNS configuration.
   **Action:** Executed the following command in elevated PowerShell: Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "192.0.2.53"
   **Results:**

   - The command completed successfully.
   - The IPv4 DNS server was changed to 192.0.2.53.
   - The original IPv6 DNS server configuration remained unchanged.
  
   **Finding:** The controlled IPv4 DNS configuration fault was introduced successfully.

8. **Step:** Verify the Modified DNS Configuration
   **Why:** Confirm that the intended DNS configuration change took effect.
   **Action:** Executed: Get-DnsClientServerAddress -InterfaceAlias "Ethernet"
   **Results:**

   - IPv4 DNS server: 192.0.2.53
   - IPv6 DNS server: Original configuration remained present.
  
   **Finding:** The intended IPv4 DNS server change was confirmed, while the IPv6 DNS configuration remained intact.

9. **Step:** Test General DNS Resolution
   **Why:** Determine whether Windows could still resolve domain names using its remaining DNS configuration.
   **Action:** Executed: nslookup microsoft.com
   **Result:** The command completed successfully and returned DNS information.
   **Finding:** General DNS resolution continued working despite the unresponsive IPv4 DNS server. The remaining IPv6 DNS configuration provided an alternate resolution path.

10. **Step:** Test the Unresponsive IPv4 DNS Server Directly
    **Why:** Isolate the intentionally modified IPv4 DNS server and determine whether it could respond to DNS queries.
    **Action:** Executed: nslookup microsoft.com 192.0.2.53
    **Result:** The DNS request timed out.
    **Finding:** The explicitly targeted IPv4 DNS server did not respond to the DNS query.

11. **Step:** Verify DNS Resolution Through Windows
    **Why:** Determine whether Windows could continue resolving domain names despite the failed direct query to the modified IPv4 DNS server.
    **Action:** Executed: Resolve-DnsName microsoft.com
    **Results:** The command successfully returned both AAAA and A records.

    - AAAA records: IPv6 addresses.
    - A records: IPv4 addresses.
   
    **Finding:** Windows continued resolving domain names successfully through the remaining DNS configuration.

12. **Step:** Verify External IPv4 Connectivity During the DNS Fault
    **Why:** Confirm that the DNS configuration problem had not disrupted general external IPv4 connectivity.
    **Action:** Executed: ping 8.8.8.8
    **Result:** All transmitted packets were received, with no packet loss.
    **Finding:** External IPv4 connectivity remained operational while the explicitly targeted IPv4 DNS server was unresponsive.

13. **Step:** Isolate IPv4 DNS Resolution
    **Why:** Further confirm that the intentionally modified IPv4 DNS server could not provide an IPv4 address record.
    **Action:** Executed: nslookup -type=A microsoft.com 192.0.2.53
    **Result:** The request timed out.
    **Finding:** The modified IPv4 DNS server remained unresponsive when queried specifically for an A record.

14. **Step:** Restore the Original DHCP-Provided DNS Configuration
    **Why:** Remove the controlled DNS fault and return the Ethernet adapter to its original DHCP-provided DNS configuration.
    **Action:** Executed: Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses
    **Result:** The command completed without errors.
    **Finding:** The manually configured DNS server override was removed, and the adapter was returned to DHCP-provided DNS configuration.

15. **Step:** Verify Restoration of the Original DNS Configuration
    **Why:** Confirm that the original IPv4 and IPv6 DNS settings had been restored.
    **Action:** Executed: Get-DnsClientServerAddress -InterfaceAlias "Ethernet"
    **Result:** The original DNS settings were restored.
    **Finding:** The Ethernet adapter's original DHCP-provided DNS configuration was successfully recovered.
 
## Root Cause

Intentionally misconfigured IPv4 DNS server address.

The controlled fault was introduced by manually assigning the reserved documentation address 192.0.2.53 as the Ethernet adapter's IPv4 DNS server.

This address did not provide DNS responses when queried directly.

The original IPv6 DNS configuration remained unchanged, allowing Windows to continue resolving domain names through the alternate DNS configuration.

Consequently, the exercise demonstrated an unresponsive IPv4 DNS server rather than a complete workstation-wide DNS resolution failure.

## Resolution

The manually configured IPv4 DNS server override was removed.

The original DHCP-provided DNS configuration was restored using:

Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses

The Ethernet adapter returned to its original DNS configuration.

No changes were made to the Proxmox network configuration, virtual network adapter, router, or DHCP service.

## Verification

The following post-remediation checks were completed:

- The original IPv4 DNS configuration was restored.
- The original IPv6 DNS configuration remained present.
- nslookup microsoft.com completed successfully.
- Resolve-DnsName microsoft.com returned A and AAAA records successfully.
- ping 8.8.8.8 completed successfully with no packet loss.
- The controlled DNS configuration fault was removed.

**Verification Outcome:** Successful. The original DNS configuration was restored, domain name resolution was operational, and external IPv4 connectivity was confirmed.

## User Communication and Closure

The investigation identified an intentionally misconfigured IPv4 DNS server that did not respond to direct DNS queries.

The remaining IPv6 DNS configuration allowed domain name resolution to continue working during the exercise.

The original DHCP-provided DNS configuration was restored, and all post-remediation verification checks passed.

The ticket was marked Resolved following restoration of the original configuration and successful verification.

## Lessons Learned and Escalation Considerations

- DNS configuration should be examined before modifying network settings.
- DNS resolution and general IP connectivity are separate troubleshooting concerns.
- A successful ping to an external IP address does not establish that DNS resolution is functioning.
- nslookup can be used to identify the DNS server responding to a query.
- Specifying a DNS server directly with nslookup helps isolate an individual DNS server's responsiveness.
- Multiple configured DNS servers can provide alternate resolution paths when one server becomes unavailable.
- IPv4 and IPv6 DNS configurations should both be considered when troubleshooting name resolution.
- Resolve-DnsName provides useful information about DNS record types, including A and AAAA records.
- Administrative privileges are required to modify certain Windows network configuration settings.
- DHCP-provided DNS settings can be restored using Set-DnsClientServerAddress with the -ResetServerAddresses parameter.
- A DNS server timeout does not automatically establish that the entire workstation has lost name resolution.

In a production environment, further investigation of an actual DNS incident could include reviewing DHCP scope options, DNS server availability, DNS forwarding configuration, firewall rules, DNS client settings, and organizational DNS architecture.

## Supporting Material

**YouTube Walkthrough:** Pending publication.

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
