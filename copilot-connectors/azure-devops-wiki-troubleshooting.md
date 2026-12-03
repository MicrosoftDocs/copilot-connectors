---
title: "Azure DevOps Wiki connector troubleshooting"
ms.author: jasonjoh
author: jasonjoh
manager: calvind
ms.reviewer:
audience: Admin
ms.audience: Admin
ms.topic: troubleshooting-general
ms.date: 12/02/2026
ms.localizationpriority: Medium
description: "Find troubleshooting information for the Azure DevOps Wiki Microsoft 365 Copilot connector."
---

# Troubleshoot issues with the Azure DevOps Wiki connector

The Azure DevOps Wiki connector indexes project wikis and code wikis from Azure DevOps Services into Microsoft 365 so users can search and retrieve wiki content directly in Copilot and Microsoft Search. This article provides troubleshooting information for common issues you might encounter when you deploy or manage the connector.

To verify Azure DevOps configuration information to help troubleshoot errors, see [Set up the Azure DevOps service for connector ingestion](azure-devops-wiki-admin-setup.md).

## Azure DevOps Wiki connector troubleshooting

In Azure DevOps, open **Organization settings** > **Users** and find the crawl account for your connection's authentication method:

- **Federated Credential**: **Graph Connector Federated Credential App**.
- **Microsoft Entra ID OAuth**: The Microsoft 365 admin user who signed in when the connection was created.

The following table lists common errors and recommended troubleshooting steps. For steps to check the account's access level and project membership, see [Validate the permissions](azure-devops-wiki-admin-setup.md#validate-the-permissions). The OAuth pop-up, API permission, and client secret checks below apply only to **Microsoft Entra ID OAuth**.

| Issue | Description | Troubleshooting steps |
|-------|-------------|------------------------|
| Invalid credentials at connection settings | `Invalid credentials detected. Try signing in with a different account or check the permissions for your account` | For **Federated Credential**, confirm that **Graph Connector Federated Credential App** is available in your tenant and has Azure DevOps project access. For **Microsoft Entra ID OAuth**, confirm that the client ID and client secret match the configured app, and sign in with the Microsoft 365 admin account granted Azure DevOps access. See [Choose authentication type](azure-devops-wiki-deployment.md#choose-authentication-type). |
| Bad state in OAuth pop-up | `Bad state` message in OAuth pop-up window with URL stating `error=InvalidScope` | Wrong scopes provided to the registered app. Verify that all required API permissions are granted. |
| 400 Bad request in OAuth pop-up | `400 - Bad request` message in OAuth pop-up window | Incorrect App ID. Verify the Application (client) ID. |
| Bad request on API request | `BadRequest: Bad request on API request` message in OAuth pop-up window | Incorrect client secret. Regenerate and update the client secret. |
| Permission denied during crawl | `The account associated with the connector doesn't have permission to access the item.` | - Confirm that the crawl account has **Basic** access.<br>- In each project, open **Project settings** > **Permissions**, select the group used during setup (such as **Project Readers**), and check that the account is included under **Members**.<br>- To add missing access, follow [Grant Azure DevOps access to the crawl account](azure-devops-wiki-admin-setup.md#grant-azure-devops-access-to-the-crawl-account). |
| Data source access denied during crawl | `You don't have permission to access this data source. You can contact the owner of this data source to request permission.` | Confirm that the crawl account has **Basic** access and membership in the projects to index, and that the Azure DevOps organization is connected to the same Microsoft Entra tenant as your Microsoft 365 organization. Follow [Validate the permissions](azure-devops-wiki-admin-setup.md#validate-the-permissions). |
| Expired credentials during crawl | `Credentials associated with this data source have expired. Renew the credentials and then update the connection` | The registered app might be deleted or the client secret expired. Regenerate the secret or re-register the app. |
| Item inaccessible during crawl | `Item listed but no longer accessible or no longer exists` | The crawling account might be missing **Basic** access level. Crawls fail with Stakeholder access. Verify the access level. |

## Related content

- [Azure DevOps Wiki connector overview](azure-devops-wiki-overview.md)
- [Deploy the Azure DevOps Wiki connector](azure-devops-wiki-deployment.md)
