Placeholder for implementation info - prerequisites, deployment considerations, naming, etc.

* What you'll need to know in order to use the SRE effectively
* Planning considerations (what sort of work will you be doing, what Azure tools need to be available in the SRE, etc)
* Getting ready to deploy (naming conventions, regions, CPU quotas)
* Prerequisites that you need in your Azure environment (a subscription, etc)
* Deployment procedure using the "Deploy to Azure" button
* Deployment procedure by using the Bicep templates directly via the Azure CLI or Powershell
* Monitoring activity in the environment for security and compliance purposes

## Post-Deployment Steps

The AVD VM(s) use(s) AAD to sign in. In addition to adding users or groups to the Remote Desktop application group, the same users/groups will need to be added as Virtual Machine User Login role members on the VM or "access" resource group too.
