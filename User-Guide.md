# User Guide: The Secure Research Environment

## Overview

This document is an introduction to using the environment from the point of view of various roles.  Since the environment is designed to be highly flexible with respect to the "how" of data analysis, it focuses on how to access the environment and on the mvoement of data in and out and how to access the environment.

---
## For Researchers and others using the SRE

The SRE is accessed using [Azure Virtual Desktop](https://azure.microsoft.com/en-us/products/virtual-desktop/) (AVD), a secure way to access Microsoft Azure services anytime, from anywhere and from any device.

### Connecting to SRE Resources

#### Clients

The recommended (and easiest) way to access the SRE is to use this link [aka.ms/avdwebarm](https://aka.ms/avdwebarm) for the VD web client.  Any HTML5-capable web browser is supported.

There are also native Remote Desktop versions for [Windows](https://learn.microsoft.com/en-us/azure/virtual-desktop/user-documentation/connect-windows-7-10), [macOS](https://learn.microsoft.com/en-us/azure/virtual-desktop/user-documentation/connect-macos), [iOS](https://apps.apple.com/app/microsoft-remote-desktop/id1295203466?mt=12) and [Android](https://learn.microsoft.com/en-us/azure/virtual-desktop/user-documentation/connect-android).

Chromebook users can use the native Chrome browser or the Android Remote Desktop app.  

Functionality may vary by client and also on the configuration of the AVD environment by its administrators.  For example, copy/paste into and out of an AVD session may be blocked for sensitive envirionments.

*There is currently no native Linux AVD client but there are multiple HTML5-compatible web browsers available for Linux.  As noted above, any modern web browser should be fine.*

#### Logging in

When you use AVD to connect to the SRE, you will be promprted to log in.  Use your organization's account information to connect.  If you are not sure what credentials to use, please contact your organization's IT team for assistance.

Once you connect, you should see a list of icons which represent the various options available to you.  If your organization is already using AVD then there may be multiple icons present.

The default SRE deployment creates an AVD "Workspace" named "Research Enclave Access".  If you have been granted access to a SRE, you should see something like the below image in the AVD window.  Select the "Remote Desktop" icon to connect to the SRE and begin your work.  If you have access to mutiple environments then there will be an icon (or more than one icon) for each environment.

![AVD Workspace image](https://kentososreimgstor.blob.core.windows.net/sre-wiki-images/RemoteDesktopAccessIcon.jpg)

---

## For PI's and Data Owners

For the PI or the "Data Owner" roles, the primary tasks are related to maintaining control over the data sets that are being used, specifically moving them in and out of the environment.

### Adding Data Sets

The SRE has an external-facing Azure Storage Account as the ingress/egress point for data sets.  This is configured as blob (object) storage and data sets can be uploaded or downloaded using a variety of mechanisms including a REST API, the AzCopy CLI tool, the standard SFTP protocol (currently in preview) and Azure Storage Explorer.

To add data to the environment, upload the file(s) to the container named "ingest" on the storage account which has external (public) access enabled.  Below are examples of this procedure using different tools.

### Uploading a data set using Azure Storage Explorer

Azure Storage Explorer is a small GUI client which is optimizd for file transfers to and from Azure storage services.  It is available for Windows, Linux and MacOS as an open source projexct via [GitHub](https://github.com/microsoft/AzureStorageExplorer/releases).

In this example, the storage account is named `stb9e902bbe4e25141823d45` and the container is named `ingest`.  The file to be uploaded is named `5gb-0dataset.bin`.

#### Step 1: Start Storage Explorer and locate the storage account

Start up Storage Explorer.  If you are not already connected, click on the "Sign in with Azure..." button and log in with your organizational account.  Once you are connected, you should see a list of subscriptions under your user name on the left side.  Make sure the subscription with your SRE deployment is listed and the box is checked.  (*Check with your IT support team if you're not sure*)

Once you've done that, click the topmost icon in the left side of the Storage Explorer Window (with the dots and bars), open the subscription and then find the storage account unde "storage accounts".

#### Step 2: Use Storage Explorer to upload the file to the correct container

Once you've found the storage account, click on it and then click on the "Containers" tab.  You should see a container named "ingest".  Click on that container and then click on the "Upload" button in the top toolbar.  This will open a file browser dialog.  Navigate to the file you want to upload and select it.  The file will be uploaded to the "ingest" container.

---

## For Researchers and others using the environment to perform data analysis

---

## For Approvers