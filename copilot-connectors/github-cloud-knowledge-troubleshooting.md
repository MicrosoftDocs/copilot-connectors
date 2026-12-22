---
title: "Troubleshoot issues with the GitHub Cloud Knowledge connector"
ms.author: jasonjoh
author: jasonjoh
manager: calvind
audience: Admin
ms.audience: Admin
ms.topic: troubleshooting-general
ms.date: 12/22/2026
ms.localizationpriority: Medium
description: "Find troubleshooting information for the GitHub Cloud Knowledge Microsoft 365 Copilot connector."
---

# Troubleshoot issues with the GitHub Cloud Knowledge connector

The GitHub Cloud Knowledge Microsoft 365 Copilot connector enables organizations to index markdown and text files from GitHub repositories into Microsoft 365 Copilot and Microsoft Search experiences. This article provides troubleshooting information for common errors that you might encounter when deploying or managing the connector.

To verify GitHub configuration information to help troubleshoot errors, see [Set up the GitHub service for GitHub Cloud Knowledge connector ingestion](github-cloud-knowledge-admin-setup.md).

## GitHub Cloud Knowledge connector troubleshooting

The following table lists common errors and steps to resolve them:

| Error message or issue | Possible cause | Resolution |
|-------------------------|---------------|------------|
| **Authentication failed** — **OAuth (Recommended)** | Wrong GitHub account or missing app installation | [Verify that the active GitHub account is an owner of the target organization](github-cloud-knowledge-admin-setup.md#sign-in-to-the-github-account) and confirm that the Microsoft-managed app is installed in the target organization. Then select **Authorize** again. |
| **Authentication failed** — **Customized GitHub app (installation)** | Incorrect Client ID or private key | Verify that the Client ID and `.pem` file belong to the same installed GitHub App. See [Create credentials for the GitHub app](github-cloud-knowledge-admin-setup.md#create-credentials-for-the-github-app). |
| **Authentication failed** — **Customized GitHub app (on behalf of user)** (deprecated) | Incorrect client ID or client secret | Verify the Client ID and client secret for the GitHub App. If the secret is invalid, generate a new client secret in GitHub, update the existing connection in Microsoft 365, and authorize access again. Don't generate a client secret for either of the two new-connection options. |
| **SSO not supported** | The GitHub authorization flow doesn't support SSO sign-in during setup | For **OAuth (Recommended)**, if the organization owner uses an enterprise-managed account with SSO, have the owner [sign in through SSO](github-cloud-knowledge-admin-setup.md#sign-in-to-the-github-account) in the same browser profile before selecting **Authorize**. |
| **No data indexed** | The connector can't access the target repositories | Ask the GitHub organization owner to [verify repository access for the installed app](github-cloud-knowledge-admin-setup.md#verify-repository-access-for-the-installed-app) in the target organization. If GitHub restricts access by IP address, also [check the allow list](github-cloud-knowledge-admin-setup.md#configure-firewall-settings). |
| **Permission mapping errors** | GitHub identities not mapped to Microsoft Entra ID | Review the [identity mapping settings](github-cloud-knowledge-deployment.md#mapping-identities). Verify that the selected GitHub field matches the intended Microsoft Entra ID property. If direct mapping fails, apply regex transformations. |
| **Rate limit exceeded** | **OAuth (Recommended)** using a single account | Use separate user accounts for **OAuth (Recommended)** to avoid hitting GitHub rate limits. |
| **Case-sensitive search issues** | Repository and file names are case-sensitive | When using Index Browser or troubleshooting search results, be sure to match the casing for repository and file names. |

## Related content

- [GitHub Cloud Knowledge connector overview](github-cloud-knowledge-overview.md)
- [Deploy the GitHub Cloud Knowledge connector](github-cloud-knowledge-deployment.md)
