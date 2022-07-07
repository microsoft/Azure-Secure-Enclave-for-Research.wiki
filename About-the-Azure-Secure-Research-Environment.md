# About the Azure Secure Research Environment

This document is a discussion of the SRE architecture, its purpose, intended use cases and general operating model.  

For details on deploying and operating the SRE please see other pages in this wiki.

## Target audience

When meeting with research teams across many disciplines, it becomes clear that there are patterns of work involved in data analysis which occur time and time again.  

The SRE is intended to meet the requirements of one of the common use case: **analysis of data sets where approval is necessary to move data into or out of the environment**.  Typically these are data sets which come with restrictions on their visibility, storage and access though the SRE model should work fine for any use case where remote access and controls on possible exfiltration of data are necessary.

Specifically, the SRE implements a set of controls and mechanisms to provide the necessary framework:

1. Data is not permitted to move freely into or out of the environment.  Explicit approval by a "data owner" is necessary.
2. All connections to the environment, whether for data transfers or analysis, are via secure methods and access to perform tasks is limited to only the individuals who are allowed to perform those tasks.
3. The environment has multiple layers of compliance controls available to meet nearly any structure such as HIPAA.
4. All actions taken are monitored with real-time detection of suspicious behavior and tracked for audit purposes so full visibility to actions taken is maintained.

## Data Lifecycle in the SRE

Once the environment is deployed and the necessary VM's or other services are in place to analyze the data, the data set is introduced to the environment.

To add a data set to the environment, an authorized person securely uploads it to a storage location in Azure.  There a number of ways to perform this upload including via [Azure Storage Explorer](https://azure.microsoft.com/features/storage-explorer/), the [azcopy](https://docs.microsoft.com/azure/storage/common/storage-ref-azcopy) tool, or the well-known [SFTP protocol](https://docs.microsoft.com/azure/storage/blobs/secure-file-transfer-protocol-support-how-to?tabs=azure-portal) (in preview).

Once the data set has been uploaded, an automation pipeline in [Azure Data Factory](https://azure.microsoft.com/services/data-factory/) takes the new data set and moves it from the externally-accessible storage location to a storage location which is only accessible by systems within the environment.

From this internal location, the data set can be accessed for analysis using a number of methods including [mounting it via NFS](https://docs.microsoft.com/azure/storage/blobs/network-file-system-protocol-support-how-to) or [SMB](https://docs.microsoft.com/azure/storage/files/files-smb-protocol) or by using [azcopy](https://docs.microsoft.com/azure/storage/common/storage-ref-azcopy) or [Azure Storage Explorer](https://azure.microsoft.com/features/storage-explorer/) to copy it from the internal storage location to the analysis location for local use.

Researchers who need to work with the data sets connect to them by using the [Azure Virtual Desktop (AVD)](https://docs.microsoft.com/en-us/azure/virtual-desktop/) service using one of the various client apps or any HTML5-compatible browser.  Access can be from [any HTML5-compatible web browser on any OS](https://docs.microsoft.com/azure/virtual-desktop/user-documentation/connect-web).  OS-native clients are also available for [Windows](https://docs.microsoft.com/azure/virtual-desktop/user-documentation/connect-windows-7-10), [MacOS](https://docs.microsoft.com/azure/virtual-desktop/user-documentation/connect-macos), [Android (including Chromebooks)](https://docs.microsoft.com/azure/virtual-desktop/user-documentation/connect-android), and [iOS](https://docs.microsoft.com/azure/virtual-desktop/user-documentation/connect-ios).  Access control is easily managed using standard Active Directory (or Azure Active Directory) groups as people come and go from a project.

When a result set or other derivative data set is ready for export from the SRE, the researcher simply copies it into a designated location.  Once this is done, an [Azure Logic App](https://docs.microsoft.com/azure/logic-apps/) will trigger an approval request to the owner of the environment.  When the approver authorizes the movement, another automation sequence in Azure Data Factory will move the data from the internal-only storage location to one which is externally accessible so it can be retrieved by authorized individuals.

This lifecycle allows the person(s) responsible for security of the data sets to have complete control over the movement of the data into and out of the SRE while also allowing those who need to access the data to do so in a secure manner.

## Roles in the SRE

In operation, the levels of security in a SRE fall into three broad roles:

* A **data owner** is the person or persons responsible for the data set's integrity, security and lifecycle.  This person (or group) has the ability to move data into or out of the environment by uploading it to the external-facing storage location, approving requests for data export from the SRE and can also download exported data sets.

* An **analysis** or **researcher** role -- specifically, the people who will use Azure services and systems to perform analysis on the restricted data sets.  The researcher(s) performing analysis may be data owners or, for enhanced security, can be a distinct set of individuals in order to maintain proper separation of duties with respect to the sensitive data sets.

* The **Azure administrator** for the services that make up the SRE.  The holder of this role needs to be familiar with the components that make up the solution in order to configure them correctly when the SRE is being created but does not need -- and should probably be excluded from -- any visibility to the data sets or login access to the systems that perform analysis on the data.  This person's involvement is usually high during the initial setup and configuration of the SRE but once the SRE is in operation it should drop to a minimal level, perhaps only as part of monitoring and auditing.  Typically this role will be held by someone from the IT team which supports the work oof the research teams, though members of the research teams with sufficient Azure knowledge can also hold this role.

## How security and compliance is monitored and enforced in the SRE

### Verifying and maintaining compliance of the infrastructure
Each element of the SRE architecture has its own set of controls and mechanisms to ensure that the data is protected and that the data is safe from exfiltration.  The SRE is designed to be flexible and to be able to adapt to the needs of the data sets it is analyzing.  All components need to be configured to align with your security requirements.

These controls include, but are not limited to:

* Robust **identity mangement**, including requiring that all users use MFA regardless of their role, is the baseline upon which security for the SRE is built.  If Azure AD Premium P1 or P2 licenses are present then additional controls are also available via [Azure AD Conditional Access](https://docs.microsoft.com/en-us/appcenter/general/configuring-aad-conditional-access) including the ability to restrict access by geo, whether the client is managed/unmanaged, IP address block, a user's group membership and a number of other criteria.

* **[Azure IAM and RBAC roles](https://docs.microsoft.com/azure/role-based-access-control/role-assignments-portal?tabs=current)** are used to manage which users have access to the Azure services that make up the SRE environment.  Resarchers who only need to access systems for analysis will need minimal access to Azure itself, while data owners and the Azure administrator for the environment will need more access of course.  A least-privilege approach is necessary to ensure that users have the correct level of access to do what they need to -- and no more.  There is a [large and always-growing list of built-in roles](https://docs.microsoft.com/azure/role-based-access-control/built-in-roles) for Azure which align to Azure services to make the least-privilege approach as easy to implement as possible.

* **[Azure Defender for Cloud](https://docs.microsoft.com/azure/defender-for-cloud/defender-for-cloud-introduction)** evaluates resources against a set of security rules and policies including ones which align to various compliance models such as HIPAA HITRUST, PCI DSS and NIST SP 800-171.  A full list of supported compliance standards is [here](https://docs.microsoft.com/azure/defender-for-cloud/update-regulatory-compliance-packages#what-regulatory-compliance-standards-are-available-in-defender-for-cloud).  Resources with configurations that are not aligned to the policy controls will be flagged as potential security issues and can be reviewed to see if they can be remediated or, if other mitigations are in place, can be exempted to avoid presenting them as false positives.

* **[Azure Policy](https://docs.microsoft.com/azure/governance/policy/overview)** is a service which verifies that resources in Azure are in alignment with a specific configuration, such as verifying that a virtual machine is connected to a specific virtual network.

* **[Management Groups](https://docs.microsoft.com/azure/governance/management-groups/overview)**, part of the [governance tool set for Azure](https://docs.microsoft.com/azure/governance/), allow bundles of policy and IAM settings to be applied at the subscription level to ensure that resources in that subscription are properly visible to requires groups and services in a manner which can not be overridden.

### Monitoring and auditing of actions to detect and investigate potential security issues

In the SRE, telemetry from the components is visible in Azure Monitor and also sent to a Log Analytics workspace where it is examined by [Microsoft Sentinel](https://docs.microsoft.com/azure/sentinel/overview), Microsoft's SIEM tool, for activity patterns that represent potential threats.

