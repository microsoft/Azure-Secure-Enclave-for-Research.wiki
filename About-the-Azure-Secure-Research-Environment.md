About the Azure SRE

This document is a discussion of the SRE architecture, its purpose, intended use cases and general operating model.  For details on deploying and operating the SRE please see other pages in this wiki.

# Target audience for the Secure Research Environment

When meeting with research teams across many disciplines, there are patterns of work for data analysis which occur time and time again.  The SRE is intended to meet the requirements of one such use case:  performing analysis of sensitive data sets where approval is necessary to move data into or out of the environment.

Specifically, the SRE uses these mechanisms to provide the necessary framework for a security-conscious environment:

1. Explicit approval is necessary to move data sets into or out of the environment
2. Access to the environment is via secure methods/protocols and limited to only the authorized individuals
3. The environment is implemented on a secure platform (Microsoft Azure) and has additional layers of compliance controls available to meet nearly any compliance structure such as HIPAA.
4. All actions taken are monitored with real-time detection of suspicious behavior and tracked for audit purposes so full visibility to actions taken is maintained.


# The lifecycle of data in the SRE

Once the environment is deployed and the necessary VM's or other services are in place to analyze the data, the data set is introduced to the environment.

To add a data set to the environment, an authorized person securely uploads it to a storage location in Azure.  There a number of ways to perform this upload including via [Azure Storage Explorer](https://azure.microsoft.com/features/storage-explorer/), the [azcopy](https://docs.microsoft.com/azure/storage/common/storage-ref-azcopy) tool, or the well-known [SFTP protocol]
(https://docs.microsoft.com/azure/storage/blobs/secure-file-transfer-protocol-support-how-to?tabs=azure-portal) (in preview).

Once the data set has been uploaded, an automation pipeline in (Azure Data Factory)[https://azure.microsoft.com/services/data-factory/] takes the new data set and moves it from the externally-accessible storage location to a storage location which is only accessible by systems within the environment.

From this internal location, the data set can be accessed for analysis using a number of methods including (mounting it via NFS)[https://docs.microsoft.com/azure/storage/blobs/network-file-system-protocol-support-how-to], (SMB)[https://docs.microsoft.com/azure/storage/files/files-smb-protocol] or by using azcopy or Azure Storage Explorer to copy it from the internal storage location to the analysis VM's for local use.

Researchers who need to work with the data sets connect to them by using the Azure Virtual Desktop (AVD) service using one of the various client apps or any HTML5-compatible browser.  AVD will allow them to connect to systems they are authorized to use.  Access control is easily managed using standard Active Directory (or Azure Active Directory) groups as people come and go from a project.

When a result data set is ready for export from the SRE, the researcher places the derivative data set into a designated location.  Once this is done, an Azure Logic App will trigger an approval request to the owner of the environment.  When the approver authorizes the movement, another automation sequence in Azure Data Factory will move the data from the internal-only storage location to one which is externally accessible so it can be retrieved by authorized individuals.

This lifecycle allows the person(s) responsible for security of the data sets to have complete control over the movement of the data into and out of the SRE while also allowing those who need to access the data complete visibility to do so in a secure manner.




* How security is enforced and monitored in the SRE
* Roles in the SRE:  Azure service admins, Data owners/approvers and researchers.

