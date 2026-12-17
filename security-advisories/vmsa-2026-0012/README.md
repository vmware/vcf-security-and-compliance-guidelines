# VMSA-2026-0012: Questions & Answers

## Introduction

On December 17, 2026, Broadcom released a VMware Security Advisory (VMSA), VMSA-2026-0012, addressing security vulnerabilities found and resolved in VMware ESX, VMware vCenter, VMware Workstation, VMware Fusion, and VMware Remote Console. ESX and vCenter are part of the larger VMware Cloud Foundation (VCF), VMware vSphere Foundation (VVF), VMware Telco Cloud Platform, and VMware Telco Cloud Infrastructure software stacks.

The VMSA will always be the source of truth for which products and versions are affected and the proper patches to keep your organization secure. This document is a supplement to the advisory and includes self-service information to help you and your organization decide how to respond.

We acknowledge that the timing of this VMSA, close to the end-of-year holidays, is not optimal. Your ability to operate and maintain a secure environment is paramount to us, and the information here is intended to help you plan the work. However, since the ESX vulnerability was resolved as part of the same patch set as VMSA-2026-0011, you may just need to update vCenter.

Please consult the VMSA itself for the definitive list of affected versions. If you have a question about whether you are affected, it is likely that you are and should take action immediately.

## Current Update

This document reflects VMSA-2026-0012, the initial advisory, published December 17, 2026.

## Next Expected Update

There is not a regular update schedule for this document; it will be updated as needed.

## Relevant Links

- [VMware Security Advisory VMSA-2026-0012](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937) (the security advisory itself)
- [VMSA-2026-0012 Questions & Answers](https://brcm.tech/vmsa-2026-0012-qna) (this document's link)
- [vSphere Security Configuration & Hardening Guides](https://brcm.tech/vcf-scg) (the reference for hardening VMware vSphere and Cloud Foundation, virtual machines, and in-guest settings like VMware Tools)
- [VMware Cloud Foundation Security Advisories](https://support.broadcom.com/web/ecx/security-advisory?segment=VC) (list of all disclosed security vulnerabilities)
- [VMware Security Advisory Mailing List](https://go-vmware.broadcom.com/vmsa_email_alert) (please subscribe for proactive notifications of security advisories)
- [VMware Product Interoperability Matrix](https://interopmatrix.broadcom.com/Interoperability) (use to determine whether vCenter versions are compatible with ESX versions)
- [VMware Ports & Protocols](https://ports.broadcom.com/) (assistance in determining ingress and egress firewall rule sets)
- [VMware vSphere Critical Patch Downloads](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware+vSphere&tab=Solutions) (support.broadcom.com)
- [Asynchronous Patching Guide, KB 344935](https://knowledge.broadcom.com/external/article/344935) (the patching path for VMware Cloud Foundation 5.x)

## Disclaimer

This document is intended to provide general guidance for organizations that are considering Broadcom solutions. The information contained in this document is for educational and informational purposes only. This document is not intended to provide advice and is provided "AS IS." Broadcom makes no claims, promises, or guarantees about the accuracy, completeness, or adequacy of the information contained herein. Organizations should engage appropriate legal, business, technical, and audit expertise within their specific organization for review of requirements and effectiveness of implementations.

## Note on Product Naming

VMware Cloud Foundation 9.0 and VMware vSphere Foundation 9.0 and later change the name of the hypervisor from VMware ESXi to VMware ESX. Moving forward, the terms "ESX" and "ESXi" may be used interchangeably to refer to current, supported hypervisor versions. Patch and build identifiers may still carry the ESXi prefix.

## Questions & Answers

### 1. Who does this affect?

You are affected if you are running any version of VMware ESX, VMware vCenter, VMware Workstation, VMware Fusion, or VMware Remote Console prior to the versions listed as "fixed" in the VMSA. This includes vCenter and ESX deployed standalone and as part of VMware Cloud Foundation, VMware vSphere Foundation, VMware Telco Cloud Platform, and VMware Telco Cloud Infrastructure.

For a definitive list of affected versions, please refer to the VMSA directly. If there is any uncertainty about whether a system is affected, presume it is vulnerable and take action immediately.

### 2. When do I need to act?

This advisory includes issues that qualify under ITIL methodologies as an emergency change, requiring prompt action from your organization. However, the specific response timing depends on your unique circumstances, and in some cases whether you have already applied VMSA-2026-0011 updates. Consult immediately with your organization's information security staff. They will assess the situation and determine the most appropriate course of action for your specific organizational context.

### 3. What should I do to protect myself?

Install one of the fixed versions listed in the VMware Security Advisory. Patches are cumulative, so versions newer than the ones listed also resolve these issues. Broadcom always recommends applying the latest updates to all software products.

### 4. I see an ESX 9.1.2.0100 patch in the download portal. Is that the one I need?

That update is not related to VMSA-2026-0012 or VMSA-2026-0011, but as updates are cumulative, if you apply it you will have the fixes for these issues, too. Please check the [release notes](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/patch-releases-9-1-2-x/esx-9-1-2-x-release-notes.html) for the changes in that release. From a vulnerability perspective, if you have already applied the ESX 9.1.2.0000 update you may want to focus on vCenter as part of this advisory. The vCenter fixed version for 9.1.x in this advisory is also numbered 9.1.2.0100, and that vCenter update is required.

### 5. What CVE numbers are involved in these disclosures?

Please refer to the VMSA itself, which lists the CVE numbers, describes each issue, and shows which products and versions each one affects.

### 6. What is the severity of the vulnerabilities?

Please refer to the VMSA itself, which lists the severity and the Common Vulnerability Scoring System (CVSS) score of each issue.

### 7. Are there additional details about the vectors of the vulnerabilities?

VMware Security Advisories link to the FIRST CVSS v3.1 calculator with the vectors pre-filled for the individual vulnerabilities. This information is found in the References section of the advisory.

### 8. Do I have to apply other patches first, such as those for VMSA-2026-0011?

No. All patches released publicly in this manner are cumulative and do not require prior patches to be applied first. A single update therefore applies all updates available to that product and/or version branch, and there is no need to apply separate patches for individual CVEs. The fixed ESX, vCenter, Workstation, and Fusion versions in this advisory also contain the fixes for those products from VMSA-2026-0011 and earlier advisories.

### 9. Is this a "VM escape?"

Yes, CVE-2026-149556 can be used in that manner.

### 10. Do I have to update VMware vCenter?

Yes. Systems running vCenter 9.1.2 or 8.0 U3m from VMSA-2026-0011 still need the update in this advisory. For vCenter 9.0.x, the advisory lists the fix as patch pending. Please refer to the VMSA for the fixed versions.

### 11. Do I have to update VMware ESX?

No, if you have already applied the ESX updates from VMSA-2026-0011. The fixed ESX versions in this advisory are the same builds listed in VMSA-2026-0011. Please verify the versions you are running against the VMSA.

### 12. Do I have to update the vSAN Witness Appliance?

Yes. The vSAN Witness Appliance runs ESX. It does not run virtual machines or traditional workloads, so it does not present the virtual machine that CVE-2026-149556 requires, but update it to the fixed ESX version along with the other hosts in the vSAN cluster. The witness appliance runs as a virtual machine, so also update the ESX host that runs it.

### 13. Do I have to update VMware Workstation or VMware Fusion?

Yes. Some of the issues affect only Workstation for Windows, but Workstation on other operating systems and Fusion are affected by other issues and also need the update. Please refer to the VMSA for the fixed versions.

### 14. Do I have to update VMware Remote Console?

Yes. VMware Remote Console is affected by CVE-2026-149568, which a malicious actor may exploit to execute code on the system where it is installed by convincing a user to open a specially crafted link. Workstation and Fusion are also affected by this issue. Please refer to the VMSA for the fixed version.

### 15. Does CVE-2026-149558 affect virtual machines on ESX that use VMXNET3 network adapters?

No. The advisory applies only to VMware Workstation and Fusion as affected by CVE-2026-149558.

### 16. Do I have to update VMware Tools?

No. VMware Tools is not affected by this VMSA. Upgrading virtual machine hardware versions is also not required.

### 17. Do I have to update VMware Avi Load Balancer?

No. Avi Load Balancer is not affected by this VMSA.

### 18. Do I have to update SDDC Manager, VCF Operations, or VCF Automation?

No. These components are not affected by this VMSA.

### 19. Do I have to update VCF Networking?

No. VCF Networking, formerly VMware NSX, is not affected by this VMSA.

### 20. Will there be a patch for VMware Cloud Foundation?

Yes, fixed versions and instructions are listed and linked in the VMSA. Update vCenter, and update ESX if it is not already at the fixed version (question 11). VMware Cloud Foundation 5.x customers apply the vCenter and ESX updates using the asynchronous patching process described in [KB 344935](https://knowledge.broadcom.com/external/article/344935). Updating SDDC Manager does not update ESX or vCenter, so check the versions of those components directly (questions 31 and 32).

### 21. Will there be a patch for VMware Telco Cloud Platform and VMware Telco Cloud Infrastructure?

Yes. Please follow the instructions linked in the VMSA itself.

### 22. Are there workarounds for these vulnerabilities?

The official guidance from Broadcom is to patch to remove the vulnerability. However, questions 23 through 28 discuss configurations that affect individual issues. These mitigations and compensating controls depend on your own security posture, defense-in-depth strategies, and configurations of perimeter firewalls, appliance firewalls, and ESX host firewalls. All organizations must decide for themselves whether to rely on those protections; Broadcom and VMware Global Support (GS) cannot decide for you what is appropriate for your organization.

For assistance that is tailored to your environment and organization please contact your account team about VMware Professional Services.

### 23. Can I disable 3D graphics as a workaround for CVE-2026-149556?

The attack vector in the advisory requires a virtual machine that has 3D graphics enabled, so disabling 3D graphics may reduce your exposure to that particular issue. However, the change requires a guest operating system reboot for every virtual machine that has 3D graphics enabled. The VCF Security Configuration Guide control `vm-9.deactivate-non-essential-3d-features` recommends keeping 3D graphics disabled on virtual machines that do not require them.

3D graphics can be enabled through the `mks.enable3d` advanced setting or through the 3D option on the virtual video card. The following PowerCLI example checks both, and lists the virtual machines that have 3D graphics enabled. Consider updating the hosts that run these virtual machines first:

```powershell
Get-VM | Where-Object {
    $config = $_.ExtensionData.Config
    ($config.Hardware.Device | Where-Object { $_ -is [VMware.Vim.VirtualMachineVideoCard] -and $_.Enable3DSupport }) -or
    ($config.ExtraConfig | Where-Object { $_.Key -eq "mks.enable3d" -and $_.Value -eq "TRUE" })
} | Select-Object Name, PowerState, VMHost
```

If you choose to disable 3D graphics on a virtual machine, first confirm that its workload does not require them, and shut down the virtual machine. The following PowerCLI example removes the `mks.enable3d` advanced setting and turns off the 3D option on the virtual video card. Replace `example-vm` with the name of the virtual machine:

```powershell
$VM = Get-VM -Name "example-vm"

# Remove the advanced setting to restore the default
$VM | Get-AdvancedSetting -Name mks.enable3d | Remove-AdvancedSetting

# Turn off the 3D option on the virtual video card
$card = $VM.ExtensionData.Config.Hardware.Device | Where-Object { $_ -is [VMware.Vim.VirtualMachineVideoCard] }
if ($card.Enable3DSupport) {
    $card.Enable3DSupport = $false
    $change = New-Object VMware.Vim.VirtualDeviceConfigSpec -Property @{ Operation = "edit"; Device = $card }
    $spec = New-Object VMware.Vim.VirtualMachineConfigSpec -Property @{ DeviceChange = @($change) }
    $VM.ExtensionData.ReconfigVM($spec)
}
```

Run the first example again to confirm the change, and then power on the virtual machine. On Workstation and Fusion, change the display settings of the virtual machine.

### 24. Can I set `svga.vgaOnly` as a workaround for CVE-2026-149556?

Yes, but we do not recommend it. Setting `svga.vgaOnly` to TRUE causes serious video display problems on most supported guest operating systems, as VGA is too old of a standard even for text modes on those OSes. If you do try it, take a snapshot of the workload first.

### 25. Is there a method by which a threat actor can enable 3D graphics from inside a compromised virtual machine?

No, it has to be enabled on a virtual machine that has been powered off, by someone with privileges in VMware vCenter to alter the virtual machine configuration.

### 26. Does CVE-2026-149565 affect how I protect vCenter backups?

Yes. CVE-2026-149565 requires an attacker with write access to the backup repository, the file server where vCenter file-based backups are stored. By tampering with the backup data, the attacker may run arbitrary commands on vCenter.

Update vCenter. Restrict write access to the backup repository to the account that vCenter uses to store backups and to the administrators who manage the repository.

### 27. If I do not use SMB for vCenter backups, am I safe?

Potentially, but that is something you must assess. Broadcom's recommendation will always be to update and remove the vulnerability so that someone cannot enable that feature to exploit it.

### 28. Can I restrict network access as a workaround for these issues?

The ESX, Workstation, and Fusion issues that start inside a virtual machine use internal interfaces between the guest OS and the hypervisor, not TCP/IP networks, so network restrictions do not mitigate them without also affecting connectivity to the workloads. The vCenter issues require network access to vCenter or write access to the backup repository.

### 29. Does this advisory address other recent CVEs, such as those in OpenSSH, NGINX, or Apache components?

If a CVE was mitigated or resolved as part of a previous software release then it will be addressed, given the cumulative nature of software updates.

For more information about the disposition of CVEs inside VMware Cloud Foundation 9.1 and newer, find the "CVE Status for VCF" downloadable CSV file on the "Additional Downloads" tab in the download portal.

### 30. If a vulnerability only lists VMware Workstation or VMware Fusion does it also impact VMware ESX?

Vulnerabilities will list the products they are present in, so if VMware ESX is not listed for a particular CVE it is not an issue on VMware ESX.

### 31. How do I check the build or version number of VMware vCenter?

The build information is available in the Summary tab of the vSphere Client. It can also be queried with PowerCLI. Once you connect using `Connect-VIServer`, the build is available in the `$global:DefaultVIServer.Build` variable, and the version is available in `$global:DefaultVIServer.Version`.

### 32. How do I check the build or version number of VMware ESX?

The build information is available in the Summary tab for each host in the vSphere Client. It can also be queried with PowerCLI:

```powershell
Get-VMHost | Select-Object Name, Version, Build
```

### 33. If I update vCenter will it affect running workloads?

No. vCenter is the management interface to a VCF environment. You will lose the use of the vSphere Client briefly during the update, and other management methods will be similarly affected, but virtual machine and container workloads will continue to run.

Some data-at-rest encryption operations against a Standard Key Provider/KMS, such as new encryption and key rotations, will be unavailable while vCenter is offline. Existing encrypted workloads, vSphere HA, and VMware vSAN continue to operate. This is the same behavior ESX and vCenter have exhibited since vSphere 6.5, so nothing new, but we mention it to note it as an operational consideration.

### 34. If I update ESX will it affect running workloads?

No, when the virtual machines can migrate. The standard update process restarts the host. Before the restart, the host enters maintenance mode, and the Distributed Resource Scheduler (DRS) will use vSphere vMotion moves its running virtual machines to other hosts in the cluster. vSphere DRS can perform those migrations automatically, and vSphere Lifecycle Manager can update a cluster one host at a time. Virtual machines that cannot migrate, such as those on standalone hosts or with PCI passthrough devices, must be shut down while their host is updated.

### 35. Are these updates compatible with vCenter Quick Patch?

The release notes for each update state whether it is eligible for vCenter Quick Patch. Please check the release notes for the version you plan to install.

vCenter Quick Patch was introduced in VCF 9.1 and is not present in earlier versions, so the vCenter 9.0 and 8.0 updates use the conventional update methods. An eligible update requires the system to be running the immediately preceding update (N-1) of that major version. Systems that are further behind use the conventional update methods to catch up. The Cloud Foundation blog has more information about [VMware vCenter Quick Patch](https://blogs.vmware.com/cloud-foundation/2026/05/12/vcenter-quick-patch/).

### 36. Are these updates compatible with ESX Live Patch?

The release notes for each update state whether it is eligible for ESX Live Patch, and vSphere Lifecycle Manager reports eligibility before remediation. If an update is not eligible, apply it with the standard remediation process described in question 34, which restarts each host.

ESX Live Patch applies an eligible patch to a host in memory, without maintenance mode, virtual machine evacuation, or a host restart. Eligibility depends on the specific patch, not on its release type or severity. The Cloud Foundation blog has more information about [ESX Live Patch](https://blogs.vmware.com/cloud-foundation/2025/07/15/live-patch-gets-even-better-in-vsphere-with-vmware-cloud-foundation-9-0/).

### 37. Can I use the vCenter VAMI to apply these updates?

Yes, for vCenter. The patch is available through the standard update mechanisms for VMware vSphere and VMware Cloud Foundation. Consult the product documentation for the version of the product you use.

### 38. Are there any known issues with this patch?

No.

### 39. Does this impact VMware vSphere 6.5 or 6.7?

Presume that it does. Broadcom does not evaluate products past their End of General Support dates as part of security advisories, and downlevel versions that the VMSA does not list should be assumed to be affected. Broadcom strongly encourages customers running downlevel versions to upgrade to VCF 9.1.

### 40. Does this impact VMware vSphere 7.0?

Presume that it does. VMware vSphere 7 reached End of General Support on October 2, 2025, and the advisory does not list vCenter 7.0 or ESX 7.0. The ESX 7.0 patch that Broadcom Support made available to extended support customers for VMSA-2026-0011 also resolves the ESX vulnerability in this advisory. If your organization has an active extended support contract, contact Broadcom Support directly. Broadcom strongly encourages customers running downlevel versions to upgrade to VCF 9.1.

### 41. Do I have to update to vSphere 8 Update 3 to receive this patch on vSphere 8 or VCF 5.x?

Yes. VMware vSphere 8 Update 3 is the best version of vSphere 8 and new security updates are built atop it. We strongly urge customers to apply that version, or upgrade to VVF/VCF 9.1. The latest patch for VMware vSphere 8.0 Update 3 contains all released security AND bug fixes, improving system confidentiality, integrity, and availability.

VMware Cloud Foundation 5.x customers apply these updates using the asynchronous patching process described in [KB 344935](https://knowledge.broadcom.com/external/article/344935).

### 42. I am using a third-party solution such as HPE SimpliVity, Dell EMC VxRail, and so on. Is it safe for me to apply the update?

Third-party engineered systems control their patch levels and configurations as part of their qualification and testing processes. Using security guidance that is not explicitly for that product and product version is never advised. If you use engineered and integrated solutions, please contact those vendors directly for guidance. Broadcom is not involved in, and cannot speak to, third-party product release schedules.

### 43. Are VMware Cloud and hosted products updated?

VMSA information is delivered as a message inside hosted, cloud, and software-as-a-service products where applicable. Please check the administrative consoles of those services for further relevant messages and details about this VMSA. Additional questions about the service should be answered through the support processes for that service.

### 44. Do these patches cause "Back-in-Time" upgrade issues?

No, they do not.

If you plan to upgrade to a newer major or minor version, check the supported upgrade paths for your target version before you apply these updates. More information about "Back-in-Time" restrictions and the compatibility matrix is available in [KB 67077](https://knowledge.broadcom.com/external/article?legacyId=67077).

### 45. Is the updated vCenter compatible with my ESX hosts?

Yes. In the past we have always advised that vCenter should be updated ahead of ESX hosts, but that requirement is not universally true any longer. Check the [VMware Product Interoperability Matrix](https://interopmatrix.broadcom.com/Interoperability), where you can specify "VMware vCenter" at a particular version against "VMware ESX" at another. If you use VMware vSAN, include it in the interoperability check as well. Confirm that the fixed vCenter version supports the ESX versions you already run.

### 46. Are these issues ones that were found by AI?

Please refer to the acknowledgments in each CVE section of the VMSA itself. We cannot speak to whether the reporters used AI.

### 47. Do these patches contain other improvements or fixes?

These patches represent the most current versions of the products at the time of the VMSA. As noted above, the patches are cumulative and contain all previous updates. If you read the release notes you may also see other issues which were resolved, too, where the fix was ready to be made public and could be included in the update. When in doubt use the version numbers to guide your decisions.

### 48. Why is the date of the VMSA different than the date that appears for the update in the VAMI?

The date in the VAMI is the date the update was compiled and packaged internally, not the date of the advisory. Nothing can or should be inferred from the length of time between the two dates.

## Change Log

Specific changes to this document can be tracked with GitHub's "History" and "Blame" functions (buttons above).
