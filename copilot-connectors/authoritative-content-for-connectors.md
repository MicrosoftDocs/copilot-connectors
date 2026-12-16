---
title: Authoritative content for Microsoft 365 Copilot connectors
description: Learn how to mark a Microsoft 365 Copilot connector connection as authoritative so users can identify content trusted by your organization.
ms.author: souravpoddar
author: souravpoddar
manager: srramam
audience: Admin
ms.audience: Admin
ms.topic: how-to
ms.localizationpriority: medium
ms.date: 12/15/2026
---

# Authoritative content for Microsoft 365 Copilot connectors

Authoritative content helps users identify official, organization-trusted information from Microsoft 365 Copilot connectors. When you mark a connection as authoritative, all items in that connection receive the authoritative designation after a full crawl completes. Content from the connection displays an authoritative badge in Microsoft 365 Copilot Chat and Search.

The following example shows the badge and **From your organisation** label on a ServiceNow knowledge article in Copilot Search.

:::image type="content" alt-text="Screenshot of a ServiceNow knowledge article in Copilot Search with the authoritative badge and From your organisation label." source="media/authoritative-content/user-facing-badge.png" lightbox="media/authoritative-content/user-facing-badge.png":::

Use this feature for sources that your organization maintains as a source of truth, such as an approved IT knowledge base or an official policy repository. Administrators manage the designation at the connection level in the Microsoft 365 admin center.

This article describes how to mark a connection as authoritative, find authoritative connections, and remove the designation.

## Before you begin

- You must be an AI administrator or Search administrator.
- The **Mark as authoritative** setting is currently supported only for ServiceNow Knowledge connections. You need an existing ServiceNow Knowledge connection.
- You can mark up to three connections as authoritative in your organization.
- If the connection is paused, resume crawling before changing the setting.

For information about setting up connections, see [Deploy Microsoft 365 Copilot connectors](deployment-overview.md).

## Why use authoritative content

Use authoritative content to:

- Help users recognize information that your organization identifies as trusted.
- Distinguish official knowledge sources from other connected content.
- Manage trusted-source designations centrally.

For example, if your organization maintains approved troubleshooting articles in a knowledge base, you can mark its connection as authoritative. Users can then recognize content from that connection by its authoritative badge.

> [!IMPORTANT]
> Marking a connection as authoritative applies the designation to **all items in the connection**, not just selected articles or documents. You can't use this setting to mark individual items as authoritative or exclude specific items within the same connection. Before enabling it, review the entire connection's content and ownership to make sure that all included content is appropriate to identify as trusted by your organization.

## How changes take effect

Changing the setting saves the connection's authoritative status. A full crawl is required to apply that status to the items in the connection. The user-facing badge reflects the change as soon as the full crawl completes.

The same process applies when you turn the setting off: a full crawl must complete before the authoritative designation is removed from the items and the user-facing badge is updated.

> [!IMPORTANT]
> Saving the setting alone doesn't complete the update for users. Make sure a full crawl completes after you turn **Mark as authoritative** on or off.

## Mark a connection as authoritative

1. In the [Microsoft 365 admin center](https://admin.microsoft.com), go to **Copilot** > **Connectors** > **Your Connections**.
1. Select the connection that you want to mark as authoritative.
1. On the **Detail** tab, expand **Copilot controls**.
1. Turn on **Mark as authoritative**.
1. In the **Save & Sync Now** dialog, select **Confirm** to save the setting and start a full sync.
1. Wait for the full crawl to complete before checking the user-facing badge in Microsoft 365 Copilot Chat and Search.

:::image type="content" alt-text="Screenshot of Copilot controls in the connection details pane, showing the Mark as authoritative toggle." source="media/authoritative-content/admin-toggle.png" lightbox="media/authoritative-content/admin-toggle.png":::

An authoritative badge also identifies the connection in **Your Connections** and in the connection details pane. This admin badge identifies the saved designation; check crawl completion separately to verify that the change has been applied to the items.

## Find authoritative connections

To view connections marked as authoritative:

1. In the [Microsoft 365 admin center](https://admin.microsoft.com), go to **Copilot** > **Connectors** > **Your Connections**.
1. Open the **Type** filter.
1. Select **Sync-Authoritative**.

:::image type="content" alt-text="Screenshot of the Type filter in Your Connections, showing the Sync-Authoritative option." source="media/authoritative-content/authoritative-filter.png" lightbox="media/authoritative-content/authoritative-filter.png":::

The list shows connections marked as authoritative. Select a connection to review its details or change the setting.

## Remove the authoritative designation

If a source is no longer an official source of truth, remove its authoritative designation.

1. In the [Microsoft 365 admin center](https://admin.microsoft.com), go to **Copilot** > **Connectors** > **Your Connections**.
1. Select the connection.
1. On the **Detail** tab, expand **Copilot controls**.
1. Turn off **Mark as authoritative**.
1. In the **Save & Sync Now** dialog, select **Confirm**.
1. Wait for the full crawl to complete. The authoritative designation is then removed from the items, and the user-facing badge is updated.

## Troubleshooting

### The setting is unavailable

The setting is currently supported only for ServiceNow Knowledge connections. Check that you're using a ServiceNow Knowledge connection and are signed in with an AI administrator or Search administrator role.

If the connection is paused, resume crawling to change the authoritative content setting.

If you're trying to mark another connection as authoritative, check whether your organization already has three authoritative connections.

### The setting was saved, but sync didn't start

You might see the following message:

> The authoritative setting was saved, but the sync couldn't start. Start a full sync to apply it.

The setting is saved, but the change hasn't been applied to the items. In the connection details pane, use **Start crawl** to start a full crawl, and wait for it to complete.

### The user-facing badge hasn't changed

Check that the full crawl completed after the latest setting change. An incremental crawl doesn't replace the full crawl required to apply or remove the authoritative designation. If the full crawl failed, review the connection's **Error** tab and resolve the reported issues before running it again.

## Maintain authoritative connections

Review authoritative connections regularly with the content owners. Keep the connected content current, and remove the designation when a source becomes outdated or is no longer maintained as official organizational content.

For SharePoint sources, use the separate [SharePoint authoritative sites](/sharepoint/sharepoint-authoritative-sites) configuration.

## Related content

- [Deploy Microsoft 365 Copilot connectors](deployment-overview.md)
- [Staged rollout for connectors](staged-rollout.md)
- [SharePoint authoritative sites in Copilot Search](/sharepoint/sharepoint-authoritative-sites)
