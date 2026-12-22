---
title: "Deploy the GitHub Cloud Knowledge connector"
ms.author: jasonjoh
author: jasonjoh
manager: calvind
audience: Admin
ms.audience: Admin
ms.topic: how-to
ms.date: 12/22/2026
ms.localizationpriority: Medium
description: "Find information about how to deploy the GitHub Cloud Knowledge Microsoft 365 Copilot connector in the Microsoft 365 admin center, including prerequisites, configuration steps, and customization options."
---

# Deploy the GitHub Cloud Knowledge connector

The GitHub Cloud Knowledge connector enables organizations to index markdown and text files from GitHub repositories into Microsoft 365 Copilot and Microsoft Search experiences. This article describes the steps to deploy and customize the connector. For general information about Copilot connector deployment, see [Set up Copilot connectors in the Microsoft 365 admin center](/microsoft-365/copilot/connectors/deployment-overview).

For advanced GitHub configuration information, see [Set up the GitHub service for connector ingestion](github-cloud-knowledge-admin-setup.md).

## Prerequisites

Before you deploy the GitHub Cloud Knowledge connector, make sure that the GitHub Cloud environment is configured in your organization. The following table summarizes the steps to configure the environment and deploy the connector.

| Task | Role |
| ---- | ---- |
| [Configure the environment](github-cloud-knowledge-admin-setup.md) | GitHub admin |
| [Deploy the connector](#deploy-the-connector) | Microsoft 365 admin |
| [Customize connector settings](#customize-settings-optional) (optional) | Microsoft 365 admin |

Before you deploy the GitHub Cloud Knowledge connector, make sure that:

- You're a Microsoft 365 admin for your organization.
- Your organization meets the [GitHub Cloud Knowledge connector limitations](github-cloud-knowledge-overview.md#github-cloud-knowledge-connector-capabilities-and-limitations), and the connector can access GitHub via API.
- Users who access indexed GitHub data have corresponding Microsoft Entra ID identities for permission mapping.
- For **OAuth (Recommended)**, if the GitHub organization owner uses an enterprise-managed account with single sign-on (SSO), ask the owner to [sign in to the target organization through SSO](github-cloud-knowledge-admin-setup.md#sign-in-to-the-github-account) before setup. The connector's GitHub authorization flow doesn't support SSO sign-in during setup.

Choose one authentication method and arrange the GitHub handoff before deployment:

- **OAuth (Recommended):** Ask a GitHub organization owner to install the Microsoft-managed app in the target organization and confirm access to the intended repositories. Installation can happen in advance. Arrange for an owner to participate during deployment: when you select **Authorize**, the owner must sign in to GitHub in that authorization flow. You don't need app credentials.
- **Customized GitHub app (installation):** Ask the GitHub admin to [prepare a new or existing app for this connector](github-cloud-knowledge-admin-setup.md#use-a-custom-github-app-for-authentication-optional). Before continuing, get the organization name, Client ID, and private key (`.pem`) through a secure channel, and confirmation that the app is installed with access to the intended repositories.

## Deploy the connector

To add the GitHub Cloud Knowledge connector for your organization:

1. In the Microsoft 365 admin center, in the left pane, choose **Copilot** > **Connectors**.
1. Choose the **Gallery** tab.
1. From the list of available connectors, choose **GitHub Cloud Knowledge**.

### Set display name

The display name identifies references in Copilot responses and signifies trusted content. You can accept the default **GitHub Cloud Knowledge** display name, or choose a name that users in your organization recognize.

For more information, see [Enhance Copilot discovery of connector content](/microsoft-365/copilot/connectors/enhance-copilot-discovery).

### Choose authentication type

Select the authentication method you prepared and follow its instructions. For either method, **Organization name** means the name, not the full URL. For example, for `https://github.com/contoso`, use `contoso`.

- **OAuth (Recommended)**:

    1. In the Microsoft 365 admin center, select **OAuth (Recommended)** and enter the **Organization name**.
    1. If the [Copilot GitHub App](https://github.com/apps/m365-connector-github-knowledge) isn't installed, select **GitHub App Install**. In the GitHub tab, have the organization owner select the target organization, grant access to the repositories to index, and complete the installation. If the app is already installed, [verify its repository access](github-cloud-knowledge-admin-setup.md#verify-repository-access-for-the-installed-app) instead of reinstalling it.
    1. Return to the Microsoft 365 admin center and select the checkbox confirming that the app is installed and has access to the intended repositories. You must select this checkbox before you can select **Authorize**.
    1. Before selecting **Authorize**, make sure the active GitHub account in this browser profile belongs to an owner of the target organization. If the owner uses an enterprise-managed account with SSO, confirm that the owner is [already signed in through SSO](github-cloud-knowledge-admin-setup.md#sign-in-to-the-github-account). Select **Authorize** and have the owner complete the GitHub authorization, even if the app was installed earlier.
    1. After authorization, return to the Microsoft 365 admin center to [review the connection settings](#review-settings-before-you-create-the-connection) before you select **Create**.

    > [!NOTE]
    > **OAuth (Recommended)** is currently in preview.

- **Customized GitHub app (installation)**: Use a private key generated from your GitHub app. Enter the client ID and organization name, and upload the private key. No GitHub user sign-in is required to authorize the connection.

> [!NOTE]
> **Customized GitHub app (on behalf of user)** is deprecated. To reauthorize an existing connection that uses this method, enter the app's Client ID and client secret, then authorize access. For new connections, select **OAuth (Recommended)** or **Customized GitHub app (installation)**.

For **Customized GitHub app (installation)**, see [how to prepare your GitHub App](github-cloud-knowledge-admin-setup.md#use-a-custom-github-app-for-authentication-optional).

### Review settings before you create the connection

The following table lists the default values that are set.

| Category | Default value |
|----------|---------------|
| Users    | Only people with access to this data source |
| Content  | Markdown and text files from selected repositories |
| Sync     | Incremental crawl every 15 minutes; full crawl daily |

If these settings meet your needs, continue to [Roll out](#roll-out). To change access permissions, identity mapping, content settings, or sync intervals, choose **Custom setup** and follow [Customize settings](#customize-settings-optional) before rollout.

### Rollout

To roll out to a limited audience, choose the toggle next to **Rollout to limited audience** and specify the users and groups. For more information, see [Staged rollout for Microsoft 365 Copilot connectors](/microsoft-365/copilot/connectors/staged-rollout).

Choose **Create** to deploy the connection. The GitHub Cloud Knowledge connector starts indexing content right away.

After you create your connection, you can review the status in the **Connectors** section of the [Microsoft 365 admin center](https://admin.microsoft.com).

## Customize settings (optional)

You can customize the default values for the GitHub Cloud Knowledge connector settings. To customize settings, on the connector page in the admin center, choose **Custom setup**.

### Customize user settings

#### Access permissions

Choose whether indexed data is visible to:

- **Only people with access to this data source** (default)
- **Everyone**

If you choose **Only people with access to this data source**, indexed data appears in the search results for users who have access to them. If you choose **Everyone**, indexed data appears in the search results for all users.

#### Mapping identities

To ensure that permissions are applied correctly, map GitHub user identities to Microsoft Entra ID. Choose one of the following options for mapping:

  - **Email:** Maps GitHub email to Microsoft Entra ID user properties.
  - **Login:** Maps GitHub logins with Microsoft Entra ID user properties.
  - **Name:** Maps GitHub name with Microsoft Entra ID user properties.

If direct mapping fails, use regular expressions (regex) to transform the data. For example: `[a-zA-Z0-9]+`. For more information, see [Map Microsoft Entra identities](/microsoft-365/copilot/connectors/map-entra-id).

If the organization admin sets default member permissions to restrict repository access, the connector respects this setting. Users can't view organization repositories unless they're explicitly added as collaborators.

For enterprises that use the Bring Your Own Key (BYOK) model instead of Enterprise Managed Users (EMU), each user must enable the permission to share the required identity field in their GitHub account settings. This step ensures proper identity mapping between GitHub and your organization’s directory.

### Customize content settings

On the **Content** tab, preview sample data and review how GitHub metadata maps to indexed properties.

Choose the repositories and file types (Markdown or plain text) you want this connection to index. If a repository you need is missing, ask the GitHub organization owner to [verify that the installed app has access to it](github-cloud-knowledge-admin-setup.md#verify-repository-access-for-the-installed-app).

#### Manage properties

You can add or remove properties, assign schema attributes, and define semantic labels. The following table shows the default indexed properties:

| Property      | Semantic Label | Description                     | Schema Attributes |
|---------------|---------------|---------------------------------|-------------------|
| File name     | Title         | Name of the file               | Searchable, Retrievable |
| Repository    | Source        | GitHub repository name         | Searchable, Queryable |
| Content       | Body          | Markdown or text file content  | Searchable, Retrievable |

### Customize sync intervals

The refresh interval determines how often your data is synced. Default values:

- Incremental crawl: Every 15 minutes
- Full crawl: Daily

You can change these values as needed. For more information, see [Guidelines for crawl settings](/microsoft-365/copilot/connectors/deployment-overview#guidelines-for-crawl-settings).

When you finish customizing the settings, return to [Roll out](#roll-out) to create the connection.

## Related content

- [GitHub Cloud Knowledge connector overview](github-cloud-knowledge-overview.md)
- [Troubleshoot issues with the GitHub Cloud Knowledge connector](github-cloud-knowledge-troubleshooting.md)
- [Set up Copilot connectors in the Microsoft 365 admin center](/microsoft-365/copilot/connectors/deployment-overview)
