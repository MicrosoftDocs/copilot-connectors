---
title: Set up the GitHub service for GitHub Cloud Knowledge connector ingestion
description: "Get the steps that the GitHub admin needs to complete to configure the service for your organization so you can deploy the GitHub Cloud Knowledge Microsoft 365 Copilot connector."
author: jasonjoh
ms.author: jasonjoh
ms.reviewer: sasidharkasi
manager: calvind
ms.date: 12/22/2026
ms.topic: concept-article
---

# Set up the GitHub service for GitHub Cloud Knowledge connector ingestion

The GitHub Knowledge Microsoft 365 Copilot connector enables organizations to index markdown and text files in your GitHub repositories into Microsoft 365 Copilot and search experiences. This article provides information about the configuration steps that GitHub admins must complete before your organization deploys the GitHub Cloud Knowledge connector.

For information about how to deploy the connector, see [Deploy the GitHub Knowledge connector](/microsoft-365/copilot/connectors/github-cloud-knowledge-deployment).

## Setup checklist

Use **OAuth (Recommended)** for the simplest setup. Have the organization name and the list of repositories to index ready. A GitHub organization owner can install the Microsoft-managed app in advance, but an owner must also participate when the Microsoft 365 admin selects **Authorize**. You don't need to register an app, generate a private key, or provide app credentials.

If an owner can install an app but can't participate in authorization during deployment, use [**Customized GitHub app (installation)**](#use-a-custom-github-app-for-authentication-optional) instead. In the checklist below, skip the rows for the authentication method you aren't using.

| **Task**                                              | **Role**     |
|-------------------------------------------------------|--------------|
| [Identify the GitHub organization name](#identify-the-github-organization-name) | GitHub admin |
| [Ensure API access to the target GitHub instance](#ensure-api-access-to-the-target-github-instance)  | GitHub admin |
| [Identify Microsoft Entra ID mapping rules](#identify-microsoft-entra-id-mapping-rules) | GitHub admin |
| [Install the Microsoft-managed GitHub App for **OAuth (Recommended)**](github-cloud-knowledge-deployment.md#choose-authentication-type) | GitHub organization owner |
| [Sign in when the Microsoft 365 admin selects **Authorize** during deployment for **OAuth (Recommended)**](#sign-in-to-the-github-account) | GitHub organization owner |
| [Create and install your GitHub App for **Customized GitHub app (installation)**](#use-a-custom-github-app-for-authentication-optional) | GitHub admin |
| [Check the GitHub IP allow list](#configure-firewall-settings) (if used) | GitHub organization or enterprise owner |


## Identify the GitHub organization name

In GitHub, select your profile photo and then **Your organizations**. Give the Microsoft 365 admin the name of the organization that owns the repositories to index. For example, for `https://github.com/contoso`, provide `contoso`.

## Ensure API access to the target GitHub instance

If your organization restricts access by IP address, [check its allow list](#configure-firewall-settings). After you install the app, [verify its repository access](#verify-repository-access-for-the-installed-app).

## Identify Microsoft Entra ID mapping rules

Work with the Microsoft 365 admin to identify which GitHub user field (email, login, or name) matches the corresponding Microsoft Entra ID user property. If you need a custom mapping, the Microsoft 365 admin sets it up during deployment. See [Mapping identities](github-cloud-knowledge-deployment.md#mapping-identities).

## Sign in to the GitHub account

> [!IMPORTANT]
> For **OAuth (Recommended)**, sign in with an account that's an **owner of the target GitHub organization**. Repository access alone isn't enough to authorize the connection. GitHub uses the account currently active in your browser for authorization, so signing in with the wrong account can grant the connector access to the wrong set of repositories.
>
> If you have multiple GitHub accounts, sign out of the others first, or use a separate browser profile or an InPrivate/incognito window to sign in by using the owner account you want.

For **OAuth (Recommended)**, if the organization owner uses an enterprise-managed account with single sign-on (SSO), have the owner sign in through SSO before setup. Use the same browser profile for SSO and for the **Authorize** step in Microsoft 365. See [About authentication with single sign-on](https://docs.github.com/en/authentication/authenticating-with-single-sign-on/about-authentication-with-single-sign-on).

## Use a custom GitHub app for authentication (optional)

If you select **OAuth (Recommended)**, use the Microsoft-managed GitHub App and skip the custom app steps in this section.

By using **Customized GitHub app (installation)**, the connector authenticates by using the installed app’s Client ID and private key. The Microsoft 365 admin doesn't sign in to GitHub to authorize the connection.

- **New app:** Complete the checklist in the following section.
- **Existing app:** If you already have an app configured for this connector, use the checklist to verify its settings and permissions, its installation in the target organization, and its access to the intended repositories. Confirm that you have its Client ID and a usable private key. Complete only the missing steps. You don't need to register another app or generate another key if the existing ones meet these requirements.

| **Task**                             | **Role**     |
|--------------------------------------|--------------|
| [Create and configure the GitHub app](#create-and-configure-the-github-app)  | GitHub admin |
| [Create credentials for the GitHub app](#create-credentials-for-the-github-app) | GitHub admin |
| [Install the GitHub app](#install-the-github-app)  | GitHub organization owner |

### Create and configure the GitHub app

Ask a GitHub organization owner to register and install the app. If your organization delegates registration, a user with the **App Manager** organization role can register the app. In that case, ask an organization owner to install it. For more information, see [Roles in an organization](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/roles-in-an-organization#permissions-for-organization-roles).

To create a GitHub app for use with the GitHub Cloud Knowledge connector:

1. In GitHub, select your profile photo on the top right, select **Your organizations**, and choose the organization the connector should pull data from.

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/github-your-organization.png" alt-text="Screenshot of GitHub profile menu showing Your organizations option.":::

2. On the organization overview page, select **Settings**.

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/github-settings.png" alt-text="Screenshot of GitHub organization overview page with Settings button highlighted.":::

3. In the left sidebar, scroll down to **Developer settings** and select **GitHub Apps**.

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/github-apps.png" alt-text="Screenshot of GitHub organization settings sidebar showing Developer settings and GitHub Apps option.":::

4. Select **New GitHub App**.

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/new-github-app.png" alt-text="Screenshot of GitHub Apps page with New GitHub App button.":::

5. Configure the app:

    - **GitHub App name**: Enter the name of your choice.
    - **Homepage URL**: Copy the URL from your browser's address bar.
    - **Callback URL**:
      - For Microsoft 365 for enterprise: `https://gcs.office.com/v1.0/admin/oauth/callback`
      - For Microsoft 365 Government: `https://gcsgcc.office.com/v1.0/admin/oauth/callback`

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/callback-url.png" alt-text="Screenshot of GitHub App configuration form showing app name, homepage URL, and callback URL fields.":::

6. Under **Webhook**, clear **Active**. This setting controls whether the app receives webhook events and is separate from the Webhooks permissions in the next step.

7. Set the following permissions:

    **Repository permissions**
    - Contents - **Read-only**
    - Metadata - **Read-only**
    - Administration - **Read-only**
    - Webhooks - **Read and Write**

    **Organization permissions**
    - Members - **Read-only**
    - Administration - **Read-only**
    - Webhooks - **Read and Write**

    **Account permissions**
    - Email addresses - **Read-only**

    > [!NOTE]
    > Webhook support is currently available in preview. Be sure to set the Webhooks (Read and Write) permissions at both the Repository and Organization levels. Webhooks allow you to take advantage of enhanced automation and real-time updates to ensure a more seamless and responsive integration experience.

8. Under **Where can this GitHub App be installed**, select **Any account** to allow installation outside the account that owns the app, and then select **Create GitHub App**.

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/create-github-app.png" alt-text="Screenshot of GitHub App permissions and installation settings section.":::

### Create credentials for the GitHub app

On the GitHub app settings page, copy the **Client ID**, not the **App ID**.

For **Customized GitHub app (installation)**, use a private key, not a client secret. If you selected **OAuth (Recommended)**, skip this section; you don't need to provide app credentials.

- **Customized GitHub app (installation):** On the **General** page of the GitHub app, scroll down to the **Private keys** section and select **Generate a private key**. Save the downloaded `.pem` file securely.

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/generate-private-key.png" alt-text="Screenshot of the GitHub App Private keys section with Generate a private key button." lightbox="./media/github-cloud-knowledge-admin-setup/generate-private-key.png":::

- **Customized GitHub app (on behalf of user) (deprecated):** On the **General** page of the GitHub app, select **Generate a new client secret** to generate and copy the **client secret**.

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/github-app-credentials.png" alt-text="Screenshot of GitHub with Generate a new client secret highlighted." lightbox="./media/github-cloud-knowledge-admin-setup/github-app-credentials.png":::

### Install the GitHub app

1. On the **General** page of the GitHub app, select **Install App**.

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/install-app.png" alt-text="Screenshot of GitHub App General page with Install App button.":::

2. Select the organization where you want the app to be installed.

    :::image type="content" source="./media/github-cloud-knowledge-admin-setup/install-authorize.png" alt-text="Screenshot of GitHub App installation page showing organization selection.":::

3. Select **All repositories**, or select **Only select repositories** and choose the repositories to index. Confirm the installation. The app can access only the repositories included in its installation.

## Verify repository access for the installed app

For either authentication method, ask the GitHub organization owner to check which repositories the installed app can access:

1. In the target organization's **Settings**, under **Third-party access**, select **GitHub Apps**.
1. Select **Configure** next to the Microsoft-managed app for **OAuth (Recommended)** or your own app for **Customized GitHub app (installation)**.
1. Under **Repository access**, check whether **All repositories** or **Only select repositories** is selected. If access is limited to selected repositories, confirm that the ones you want to index are listed. Add any missing repositories and save your changes.

For more information, see [Reviewing and modifying installed GitHub Apps](https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps).

## Configure firewall settings

If your organization doesn't use a GitHub IP allow list, skip this step. If it uses a GitHub Enterprise Cloud IP allow list, ask an organization owner to open the organization’s **Settings** > **Authentication security** > **IP allow list**. If the list is managed at the enterprise level, ask an enterprise owner to update it there. See [Managing allowed IP addresses for your organization](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization).

Allow the connector IP ranges for your region and Microsoft 365 environment:

| Region | Microsoft 365 Enterprise                  | Microsoft 365 Government                 |
|--------|-------------------------------------------|------------------------------------------|
| NAM    | 52.250.92.252/30, 52.224.250.216/30       | 52.245.230.216/30, 20.141.117.64/30      |
| EUR    | 20.54.41.208/30, 51.105.159.88/30         | NA                                       |
| APC    | 52.139.188.212/30, 20.43.146.44/30        | NA                                       |

IP restrictions can cause the connector to stop working and lead to crawl failures. To resolve this issue, add the connector's IP address to the allowlist.

## Next step

- **OAuth (Recommended):** Give the Microsoft 365 admin the organization name and confirm which repositories the Microsoft-managed app can access. Installing the app doesn't authorize the connection. Arrange for an organization owner to sign in to GitHub when the Microsoft 365 admin selects **Authorize**.
- **Customized GitHub app (installation):** After the organization owner confirms that the app is installed with access to the intended repositories, give the Microsoft 365 admin the installation confirmation, organization name, Client ID, and private key (`.pem`) through a secure channel. The Microsoft 365 admin can then complete deployment without signing in to GitHub.

> [!div class="nextstepaction"]
> [Deploy the GitHub Knowledge connector](github-cloud-knowledge-deployment.md)
