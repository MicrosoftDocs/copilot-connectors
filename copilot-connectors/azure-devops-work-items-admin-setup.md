---
title: "Set up the Azure DevOps service for Azure DevOps Work Items connector ingestion"
ms.author: jasonjoh
author: jasonjoh
manager: calvind
ms.reviewer: vivg
audience: Admin
ms.audience: Admin
ms.topic: concept-article
ms.date: 12/02/2026
ms.localizationpriority: Medium
description: "Get the steps that the Azure DevOps admin needs to complete for your organization to configure the Azure DevOps Work Items Microsoft 365 Copilot connector."
---

# Set up the Azure DevOps service for Azure DevOps Work Items connector ingestion

The Azure DevOps Work Items Microsoft 365 Copilot connector indexes work items from your Azure DevOps Services instance—such as user stories, tasks, bugs, and features—into Microsoft 365. Use this article to prepare the crawl account and grant access to the Azure DevOps projects to be indexed. After completing these steps, a Microsoft 365 admin can [configure authentication and deploy the connector](azure-devops-work-items-deployment.md).

## Setup checklist

The following checklist lists the steps involved in configuring the environment and setting up the connector prerequisites.

| Task | Role |
|------|------|
| [Identify Azure DevOps organization](#identify-the-azure-devops-organization-url) | Azure DevOps admin |
| [Enable API access](#enable-api-access) | Azure DevOps admin |
| [Identify the crawl account](#identify-the-crawl-account) | Azure DevOps admin |
| [Grant Azure DevOps access to the crawl account](#grant-azure-devops-access-to-the-crawl-account) | Azure DevOps admin |
| [Validate the permissions](#validate-the-permissions) | Azure DevOps admin |

## Identify the Azure DevOps organization URL

Identify the Azure DevOps organization URL. For example:

- Azure DevOps URL: `https://dev.azure.com/contoso` or `https://contoso.visualstudio.com`
- Organization name: `contoso`

Only the organization name is required for the connector configuration.

> [!NOTE]
> **The Azure DevOps organization's connected Microsoft Entra tenant must match your Microsoft 365 tenant.** Otherwise, connection setup fails. To check the connected tenant, follow [Enable API access](#enable-api-access).

### Find organizations connected to your tenant (optional)

If you don't know which Azure DevOps organization to use, download the list of organizations connected to your Microsoft Entra tenant. Use an account that's a member of at least one Azure DevOps organization connected to the same tenant as your Microsoft 365 organization.

1. Sign in to an Azure DevOps organization connected to that tenant, such as `https://dev.azure.com/contoso`.
1. Select **Organization settings**.
1. Select **Microsoft Entra**, then follow the tenant check in [Enable API access](#enable-api-access) for the organization you signed in to.
1. Select **Download**.

The downloaded list includes organization IDs, names, URLs, and owners. It covers the organizations connected to that tenant and can include organizations you don't have access to directly. Find the organization you want to index and use its organization name when configuring the connector.

For more information, see [Get list of organizations connected to Microsoft Entra ID](/azure/devops/organizations/accounts/get-list-of-organizations-connected-to-microsoft-entra-id?view=azure-devops&preserve-view=true).

## Enable API access

In the Azure DevOps organization you want to check, go to **Organization settings** and select **Microsoft Entra** in the left pane. Verify that the **Tenant ID** shown on the right matches your Microsoft 365 tenant ID.

For **Federated Credential**, no separate API permission configuration is needed. For **Microsoft Entra ID OAuth**, you configure the app and its API permissions during [deployment](azure-devops-work-items-deployment.md#microsoft-entra-id-oauth). First, complete the remaining steps in this article to grant Azure DevOps access to the crawl account.

## Identify the crawl account

Choose the authentication method that you want to use during deployment. The crawl account is the application or user that the connector uses to read work items:

- **Federated Credential (recommended)** – Uses the Microsoft Entra service principal for the Microsoft-published **Graph Connector Federated Credential App** as the crawl service account.
- **Microsoft Entra ID OAuth** – Uses delegated OAuth where the signed-in Microsoft 365 admin account acts as the crawl service account. In this case, the Azure DevOps permissions assigned to that admin account determine what the connector can index.

For **Federated Credential**, go to the [Microsoft Entra admin center](https://entra.microsoft.com/) > **Enterprise applications** and search for **Graph Connector Federated Credential App** (app ID: `933838e2-bec1-440f-a634-9363c82e5b6d`). If the application isn't listed, ask the Microsoft 365 admin to open **Copilot** > **Connectors** in the Microsoft 365 admin center. The application can take several hours to appear. Wait until it appears before continuing.

If you use Microsoft Entra ID OAuth, make sure the Microsoft 365 admin account that configures the connector:

- Has access to **Copilot** > **Connectors** in the Microsoft 365 admin center.
- Can be added to the Azure DevOps organization and projects that you want to index.

## Grant Azure DevOps access to the crawl account

Add the application or user identified earlier to Azure DevOps:

1. In your Azure DevOps organization, select **Organization settings** > **Users**.
1. Select **Add users**. If the crawl account is already listed, update its existing access to match the settings in the following steps.
1. When adding the account, enter the following in **Users or Service Principals**:
   - **Federated Credential**: Enter the app ID `933838e2-bec1-440f-a634-9363c82e5b6d` and select **Graph Connector Federated Credential App**.
   - **Microsoft Entra ID OAuth**: Enter the Microsoft 365 admin's email address and select the user.
1. Assign the **Basic** access level and select the projects to index.
1. For each selected project, choose **Project Administrators** (recommended) to allow webhook configuration for faster incremental crawl. If that option isn't feasible, add the crawl account to the **Project Readers** group (minimum requirement).
1. For **Federated Credential**, clear the option to send an email invitation when adding the application. Save the changes.

The following table lists the permissions for the crawl service account. The default **Project Administrators** and **Project Readers** groups already include these permissions, so you don't need to assign them individually. If your organization changed these groups or restricts access to specific area paths, use this table when checking permissions in the next section.

| Permission name | Permission type | Required to |
|------------------|------------------|---------------|
| View project-level information | Project permission | Crawl Azure DevOps work items (required) |
| View analytics | Project permission | Crawl Azure DevOps work items (required) |
| View work items in this node | Area path permission | Crawl work items for permitted area paths (optional) |

## Validate the permissions

1. In **Organization settings** > **Users**, find **Graph Connector Federated Credential App** for Federated Credential, or the Microsoft 365 admin account for Microsoft Entra ID OAuth. Confirm that the access level is **Basic**.
1. In each project to be indexed, go to **Project settings** > **Permissions**. Select the group you assigned during setup and open **Members**. Confirm that it includes the application or user.
1. If your organization uses custom groups or restricts area paths, ask the Azure DevOps admin to confirm that the account has the permissions in the preceding table. For steps, see [View permissions](/azure/devops/organizations/security/view-permissions) and [Set area path permissions](/azure/devops/organizations/security/set-permissions-access-work-tracking#set-area-and-iteration-path-permissions).

For **Microsoft Entra ID OAuth**, ask the Microsoft 365 admin who deploys the connector to sign in to Azure DevOps with the same account they use to authenticate the connector. They should open a work item in each project to be indexed to confirm that their account has access. The Azure DevOps admin must grant project access to this Microsoft 365 admin account.

Provide the Microsoft 365 admin with the organization name and chosen authentication method. The information to enter during deployment depends on that method:

- **Federated Credential**: You don't need to enter a client ID or client secret. Complete the application access steps in the preceding section before deployment.
- **Microsoft Entra ID OAuth**: The Microsoft 365 admin needs the **Application (client) ID** and client secret **value** created in the [OAuth app configuration steps](azure-devops-work-items-deployment.md#microsoft-entra-id-oauth). If another admin prepares the app, share these credentials securely with the Microsoft 365 admin. The Microsoft 365 admin must sign in with the account granted Azure DevOps access during setup.

## Next step

> [!div class="nextstepaction"]
> [Deploy the Azure DevOps Work Items connector](azure-devops-work-items-deployment.md)
