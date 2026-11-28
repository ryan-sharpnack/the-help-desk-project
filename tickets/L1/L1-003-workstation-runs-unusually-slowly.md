# [L1-003: Workstation Runs Unusually Slowly]

## User-Reported Issue

The user reports that their Windows 11 workstation is running unusually slowly. System responsiveness is inconsistent, with noticeable delays during normal desktop operations and application usage.

An investigation is required to assess system resource utilization, identify potential performance bottlenecks, and determine whether corrective action is warranted.

| Field | Details |
|---|---|
| **Ticket ID** | L1-003 |
| **Status** | Closed |
| **Difficulty** | Intermediate |
| **Category** | Windows; Performance; Resource Utilization |
| **Environment Type** | Homelab |
| **Author** | ryan-sharpnack |
| **Date Closed** | 2026-11-28 |

## Environment

- ***Physical Host:** Dell OptiPlex 3040
- **Physical Memory:** 16 GB RAM
- **Processor:** Intel Core i5-6500 @ 3.20 GHz
- **Hypervisor:** Proxmox VE
- **Virtual Machine:** VM 100 — WIN11-CLIENT
- **Virtual Machine Memory:** 8 GB RAM
- **Operating System:** Windows 11 Enterprise Evaluation, Version 26H2
- **User Account:** labuser

## Problem Description

The workstation exhibited some noticeable delays during routine desktop operations and application usage. However, the system remained operational, and the tested tasks could be completed.

The investigation focused on CPU, memory, and disk utilization, startup applications, and responsiveness during a light desktop workload.

## Business Impact

Reduced workstation responsiveness can affect user productivity by increasing the time required to perform routine tasks and access applications.

No application failures, data loss, or complete system unavailability were observed during this investigation.

## Symptoms

- User-reported sluggish system performance.
- Noticeable delays during some desktop operations.
- Some delays when opening and navigating applications.
- No complete system freezes or application failures observed during testing.

## Troubleshooting

1. **Step:** Establish Baseline Resource Utilization
   **Why:** Establish initial CPU, memory, and disk utilization before making any configuration changes.
   **Action:** Opened Task Manager and reviewed the Processes tab after allowing the Windows desktop to settle.
   **Results:**

   Resource: CPU, Memory, Disk

   Observed Utilization: 3-8%, 36%, 2%

   Windows Antimalware Service Executable was observed using approximately 130 MB of memory.

   No process demonstrated an obvious resource utilization issue during the initial observation.

2. **Step:** Examine Memory Utilization
   **Why:** Determine whether insufficient available memory or memory pressure could contribute to poor system responsiveness.
   **Action:** Opened Task Manager → Performance → Memory.
   **Results:**

   Metric: Physical Host Memory, Memory Allocated to VM, In Use, Compressed, Available, Committed

   Observed Value: 16GB, 8GB, 2.9GB, 25.1MB, 5.1GB, 2.5 / 9.8GB

   Memory utilization was approximately 36% at the time of the initial measurement.

   **Finding:** The VM had approximately 5.1 GB of available memory. The measurements did not indicate memory exhaustion or an obvious memory bottleneck.

3. **Step:** Examine Disk Performance
   **Why:** Determine whether disk utilization or storage response time could contribute to sluggish system performance.
   **Action:** Opened Task Manager → Performance → Disk 0 (C:) and reviewed disk activity and response time.
   **Results:**

   Metric: Active Time, Average Response Time, Read Speed, Write Speed

   Observed Value: 6%, 3 ms, 132KB/s, 89.8KB/s

   **Finding:** Disk activity and response time were low during the observation. No sustained disk saturation or excessive response time was identified.

4. **Step:** Examine CPU Utilization
   **Why:** Determine whether CPU utilization or an individual process could be contributing to the reported performance issue.
   **Action:** Opened Task Manager → Performance → CPU and reviewed CPU utilization and the displayed processor model. The Processes tab was also reviewed.
   **Results:**

   - Processor displayed: Intel Core i5-6500 @ 3.20 GHz.
   - CPU utilization: Approximately 3%.
   - Task Manager was observed using approximately 3% CPU.
  
   **Finding:** CPU utilization was low during the observation. No evidence of CPU saturation was identified.

5. **Step:** Review Startup Applications
   **Why:** Identify applications configured to launch during startup that could contribute to background resource consumption.
   **Action:** Opened Task Manager → Startup apps.

   **Applications Identified:**

   - Microsoft Edge
   - Microsoft OneDrive
   - Microsoft Teams
   - Windows Terminal
   - Windows Security Notification
  
   Most applications displayed a Startup impact classification of Not measured.

   Last BIOS time was displayed as 6.5 seconds.

   **Finding:** The startup application list did not establish a specific performance issue. No applications were disabled because there was insufficient evidence to justify changing the startup configuration.

   Windows Security Notification was left enabled.

6. **Step:** Test Responsiveness Under a Light Desktop Workload
   **Why:** Observe system behavior during routine application usage rather than relying exclusively on idle resource utilization.
   **Action:** Performed the following activities:

   1. Opened Microsoft Edge and several browser tabs.
   2. Opened File Explorer and navigated between folders.
   3. Opened Windows Settings and navigated between sections.
   4. Monitored resource utilization using Task Manager.
  
   **Results:**

   Resource: CPU, Memory, Disk

   Initial Idle Baseline: 3%, 36%, 2%

   During Activity: 9%, 44%, 4%

   Some noticeable delays occurred while completing these activities. However, the applications remained operational, and all tested tasks were completed.

   **Finding:** The observed workload did not produce obvious CPU, memory, or disk saturation.

7. **Step:** Observe Disk Activity Using Resource Monitor
   **Why:** Obtain additional visibility into disk activity during application loading.
   **Action:** Opened Resource Monitor using resmon and selected the Disk tab. Microsoft Edge was opened while observing disk activity.
   **Results:** Disk activity was observed increasing from approximately 1 MB to 10 MB when Microsoft Edge was opened.

   No sustained disk saturation or sufficiently documented high response time was established during this observation.

   **Finding:** Application loading generated additional disk activity, as expected. The observation alone was insufficient to identify a storage bottleneck.
   
## Root Cause

**Inconclusive — no specific performance bottleneck identified.**

The investigation identified some noticeable delays during routine desktop operations, but the available evidence did not establish a specific underlying cause.

CPU utilization remained low, available memory remained sufficient, and the observed disk activity did not demonstrate sustained saturation.

The age and capabilities of the physical host may contribute to overall performance limitations. However, insufficient evidence was collected to attribute the observed sluggishness specifically to the processor or physical storage subsystem.

The investigation was conducted in a controlled homelab environment and did not reproduce a typical corporate workstation workload involving enterprise email, endpoint management software, business applications, and other organizational services.

## Resolution

The investigation was completed without applying system configuration changes.

No corrective action was warranted based on the available diagnostic evidence.

The ticket was closed with an inconclusive root cause because the reported performance issue could not be attributed to a specific resource bottleneck within the available test environment.

## Verification

The following observations were confirmed:

- Windows remained operational throughout testing.
- Microsoft Edge opened successfully.
- File Explorer opened and navigated between folders.
- Windows Settings opened and navigated between sections.
- No complete application failures or system freezes were observed.
- CPU, memory, and disk utilization remained relatively low during the tested workload.

**Verification limitation:** No performance optimization was applied, so an improvement in system responsiveness could not be demonstrated.

## User Communication and Closure

The investigation identified some noticeable performance delays but did not establish a specific resource bottleneck.

The findings and limitations of the available homelab environment were documented. No configuration changes were made because the collected evidence did not justify corrective action.

The ticket was closed following completion of the investigation.

## Lessons Learned and Escalation Considerations

- Establishing baseline resource utilization is an important first step in workstation performance troubleshooting.
- Idle resource measurements alone are insufficient to identify every performance issue.
- Task Manager and Resource Monitor provide complementary views of system resource utilization.
- Startup applications should not be disabled without a reasonable technical justification.
- Older hardware may impose performance limitations, but assumptions about hardware should be supported by diagnostic evidence.
- A controlled homelab environment may not reproduce the resource demands of a typical corporate workstation.
- When a specific bottleneck cannot be established, documenting the findings and limitations is preferable to making unnecessary configuration changes.

In a production environment, further investigation could include testing under the user's normal application workload, reviewing Windows performance logs, examining storage health, and collecting additional performance data during periods of reported sluggishness.

## Supporting Material

**YouTube Walkthrough:** [L1-003 | Windows Performance Troubleshooting & Resource Diagnostics](https://www.youtube.com/watch?v=5Zi1BGcrifk)

---

**Submission Checklist**

- [x] I removed passwords, keys, tokens, and other secrets.
- [x] I redacted or replaced real IP addresses, hostnames, usernames, and personal or employer information where necessary.
- [x] I verified the commands and configurations where possible.
- [x] I accurately represented whether this incident was reproduced, researched, or performed in an authorized production environment.
- [x] I wrote this myself or have the right to share it.

**Ticket Completion**

- [x] Ticket metadata completed
- [x] Problem description and symptoms documented
- [x] Troubleshooting steps recorded in chronological order.
- [x] Commands, configurations, and observed results documented.
- [x] Root cause identified or explicitly documented as inconclusive.
- [x] Investigation outcome documented.
- [x] Observations and verification limitations disclosed.
- [x] Remaining cleanup tasks or artifacts disclosed, if applicable.
- [x] Unrelated accounts, systems, and configurations were not modified.
- [x] GitHub Markdown formatting reviewed.
- [x] YouTube walkthrough recorded and linked.
