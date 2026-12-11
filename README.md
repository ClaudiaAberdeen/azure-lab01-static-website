# Lab 01 — Hosting a Static Website in Azure

**Author:** Claudia Aberdeen  
**Status:** Deployment validated | Walkthrough and cleanup pending

## Project overview

I deployed a public-facing static website using Azure Blob Storage's static website hosting feature. The objective was to deliver web content without provisioning or maintaining a virtual machine or traditional web server.

This project demonstrates Azure resource organisation, managed storage, static content deployment and public endpoint validation. I reused my existing HTML/CSS website and deployed it to a new lab environment.

## Architecture Diagram

![Azure Static Website Architecture](images/architecture.svg)

The user accesses the website through a public HTTPS endpoint.
Azure Blob Storage serves the `index.html` file from the
automatically created `$web` container, without requiring a
dedicated web server or virtual machine.

## Technologies and configuration

| Component | Configuration |
|---|---|
| Cloud provider | Microsoft Azure |
| Resource group | `rg-lab01-claudia` |
| Storage account | `stlab01claudia` (planned name; confirm actual name) |
| Region | East US (planned; confirm against portal) |
| Primary service | Azure Blob Storage or Azure Data Lake Storage |
| Performance | Standard (planned) |
| Redundancy | Locally-redundant storage (LRS) (planned) |
| Website container | `$web` |
| Index document | `index.html` |
| Development environment | Visual Studio Code / PowerShell |
| Frontend | HTML5 and CSS |

## Implementation

### 1. Create the resource group

In Azure Portal, navigate to **Resource groups > Create**, select the subscription, enter the resource group name and region, then review and create.

### 2. Deploy the storage account

Navigate to **Storage accounts > Create**. Select the resource group, a globally unique lowercase storage account name, the region, Blob Storage as the primary service, Standard performance and LRS redundancy. Review and create the account.

### 3. Enable static website hosting

Open the storage account and navigate to **Data management > Static website**. Enable hosting, set the index document to `index.html`, leave the optional error document blank and save. Copy the primary endpoint. Azure creates the `$web` container automatically.

### 4. Prepare the website

I reused my existing website source, saved as `index.html` at the root of the project in VS Code. The design includes responsive typography, CSS animations, keyboard focus styling and a reduced-motion media query. The website does not require a backend or JavaScript framework.

### 5. Upload website content

In the storage account, navigate to **Data storage > Containers > $web**. Upload `index.html` and confirm that it appears in the container.

### 6. Validate the deployment

Open the primary website endpoint in a browser. I confirmed that the deployed website loaded successfully. For reproducibility, a private browser window can be used to test access without an Azure sign-in.


## Deployment Evidence

### 1. Resource Group Created

![Resource group created](images/01-resource-group-created.png)

### 2. Storage Account Deployed

![Storage account deployed](images/02-storage-account-created.png)

### 3. Static Website Hosting Enabled

![Static website enabled](images/03-static-website-enabled.png)

### 4. Website Source Code in VS Code

![Website source code](images/04-website-source-code.png)

### 5. Website Content Uploaded to the $web Container

![Website content uploaded](images/05-website-content-uploaded.png)



### Live website

![Live website deployed using Azure Blob Storage](images/06-live-website-validated.png)

## Technical decisions and troubleshooting

- **Managed hosting:** Blob Storage static website hosting avoids the need to administer a VM or web server.
- **Storage selection:** The portal presents a Primary service dropdown. Blob Storage is the appropriate choice for static website content rather than Azure Files or tables and queues.
- **Simple deployment:** The optional `404.html` configuration was omitted because no custom error page was required.
- **Local workspace:** The project folder already existed, so a duplicate-folder creation error was resolved by reusing it. The HTML file was saved at the project root rather than in the evidence folder.
- **Source review:** A stray character in the HTML metadata was identified and removed before final validation.

For a 404 response, check the case-sensitive `index.html` filename and confirm it is in `$web`. If a storage account name is unavailable, choose a unique alternative and use it consistently.

## Security and cost considerations

The website is intended for public read access. Do not upload credentials, private documents or secrets to `$web`. Public website access does not require making other containers public. Standard LRS was selected in the lab design for a simple, low-cost deployment; actual charges depend on usage and pricing.

## Learning outcomes

- Organise Azure resources within a resource group.
- Distinguish object storage from file, table and queue storage.
- Configure static website hosting and deploy content through Azure Portal.
- Understand how a managed cloud service serves static content without customer-managed servers.
- Validate a deployed website and collect reproducible portfolio evidence.

## Repository structure

```text
azure-lab01-static-website/
├── README.md
├── index.html
└── images/
    └── deployment screenshots
```

## References

- Supplied course lab: *Lab 01: Hosting Your First Static Website in Azure* (original training material; this repository documents my own implementation).
- [Microsoft Learn — Static website hosting in Azure Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website)
- [Microsoft Learn — Introduction to Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction)
