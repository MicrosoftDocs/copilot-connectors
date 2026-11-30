---
title: ServiceNow connector
description: Set up the ServiceNow admin-published federated connector to use live ServiceNow ITSM data in Microsoft 365 Copilot Chat and Cowork through the ServiceNow ITSM MCP Server.
author: anirudhyadavMS
ms.author: anirudhyadav
ms.date: 11/26/2026
ms.topic: how-to
ms.localizationpriority: medium
ms.audience: Admin
---

# ServiceNow connector

<!-- cSpell:ignore anirudhyadavMS anirudhyadav ITSM JWT -->

**Applies to:** Microsoft 365 Copilot Chat and Copilot Cowork
**Audience:** Microsoft 365 administrators and ServiceNow administrators.

## Overview

The ServiceNow connector brings live IT service management (ITSM) data from your ServiceNow instance into Microsoft 365 Copilot. It's an admin-published federated connector: Microsoft maintains the connector template, definition, and quality evaluations, and you supply only your organization-specific values, the ServiceNow MCP endpoint URL and an OAuth client, and then publish it to the audience you choose.

The connector uses the [ServiceNow ITSM MCP Server](https://www.servicenow.com/docs/r/it-service-management/itsm-mcp-server-overview.html), which runs on your own ServiceNow instance. Copilot uses the server's tools to discover the available ServiceNow operations at runtime. The ServiceNow administrator decides which tools the server exposes. ServiceNow enforces the signed-in user's roles, access control lists (ACLs), and user criteria on every request, so users can access only the ServiceNow data they're authorized to see.

> [!NOTE]
> The connector supports only the ServiceNow ITSM MCP Server (`sn_itsm_mcp_server_itsm_default`). Other ServiceNow MCP servers, including custom servers you create in MCP Server Console, aren't supported.

### How this connector compares with the ServiceNow synced connectors

This connector doesn't index anything into Microsoft Graph. It doesn't replace the [ServiceNow Knowledge](servicenow-knowledge-overview.md), [ServiceNow Catalog](servicenow-catalog-overview.md), or [ServiceNow Tickets](servicenow-tickets-overview.md) synced connectors. The two options are complementary: if you already use the synced connectors, for example to ground an IT help agent, you can add this connector to give Copilot Chat and Cowork users live access to tickets and catalog items without changing your existing agents.

| Aspect | ServiceNow connector (federated) | ServiceNow synced connectors (Knowledge, Catalog, Tickets) |
| --- | --- | --- |
| Data access | Live, at query time through MCP | Crawled and indexed into Microsoft Graph |
| Identity | Each user signs in with their own ServiceNow account (OAuth) | Service account, with permissions mapped through user criteria sync |
| Scope | Knowledge articles, catalog items, and tickets through one connector | Knowledge, Catalog, and Tickets as separate connectors |
| Actions | Read, plus create and update where the server exposes those tools, with user approval | Read only |
| Where it's available | Copilot Chat and Copilot Cowork | Copilot Chat, Microsoft Search, agents, and Copilot Studio |
| Setup location | Microsoft 365 admin center > **Copilot** > **Connectors** > **Gallery** | Microsoft 365 admin center > **Copilot** > **Connectors** > **Gallery** |

### How the connector works

1. A user enters a prompt in Copilot Chat or Cowork, and Copilot selects the ServiceNow connector.
1. On first use, Copilot prompts the user to sign in to ServiceNow. ServiceNow returns an OAuth authorization code to the Microsoft redirect endpoint, and Microsoft stores the user's token in its enterprise token store.
1. Copilot calls the ITSM MCP Server tools with the user's token.
1. ServiceNow enforces the user's roles, ACLs, and user criteria, and returns only what the user is allowed to see.

| Component | Owner | Value or location |
| --- | --- | --- |
| MCP endpoint | ServiceNow admin | `https://<your-instance>.service-now.com/sncapps/mcp-server/mcp/sn_itsm_mcp_server_itsm_default` |
| OAuth inbound integration | ServiceNow admin | **Machine Identity Console** > **Inbound integrations** (authorization code grant) |
| Redirect URL | ServiceNow admin (registered on the integration) | `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect` |
| Connector | Microsoft 365 admin | Microsoft 365 admin center > **Copilot** > **Connectors** |
| Audience | Microsoft 365 admin | Selected users or groups, or your whole organization |

## What users can do

Users can ask Copilot to work with ServiceNow ITSM data in natural language. Depending on the tools the ServiceNow administrator enables on the ITSM MCP Server and the user's ServiceNow permissions, users can:

- **Find knowledge:** Search knowledge articles and retrieve article details.
- **Work with incidents:** Look up, summarize, and track incidents, including status, priority, assignment, and work notes.
- **Track service requests and catalog items:** Find the catalog items they're entitled to and check the status of requests and requested items.
- **Review changes and problems:** Look up change requests and problem records and their related tasks.
- **Explore configuration items:** Look up configuration items in the configuration management database (CMDB).
- **Find people and teams:** Look up assignment groups, users, and requesters.

Activating the ITSM MCP Server in ServiceNow makes all of its registered tools available to connected MCP clients. Because the tool list is dynamic, the exact capabilities, including whether users can create or update records, depend on the tools your ServiceNow administrator enables. For the available tools and their requirements, see [ServiceNow MCP Server tools](https://www.servicenow.com/docs/r/it-service-management/itsm-mcp-server-tools-reference.html).

Copilot never elevates access. Every tool call runs as the signed-in ServiceNow user, so a user who can't see an incident or article in ServiceNow doesn't see it in Copilot either, and ServiceNow attributes every action to that user in its audit history. Copilot asks for the user's approval before it runs a tool that changes data. Test tool configuration changes in a sub-production ServiceNow instance before you apply them in production.

## Prerequisites

Before you set up the connector, ensure you have:

### Licensing

- Microsoft 365 Copilot licenses for the users in the target audience, and Copilot Cowork enabled for those users if you plan to use the connector in Cowork.
- A ServiceNow ITSM entitlement on the instance, plus the ServiceNow AI entitlements that the MCP Server plugins require.
- A ServiceNow release that includes MCP Server Console.

### Microsoft 365

- The Global Administrator or AI Administrator role in the [Microsoft 365 admin center](https://admin.microsoft.com/) (**Copilot** > **Connectors**).
- A Microsoft Entra security group for your pilot audience (recommended).

### ServiceNow

- The following plugins activated on the instance:
  - ServiceNow Otto for IT Service Management (`sn_itsm_gen_ai`).
  - Model Context Protocol Server (`sn_mcp_server`).
  - ITSM MCP Server (`sn_itsm_mcp_server`).
- The ITSM MCP Server activated in MCP Server Console and exposing at least one read-only tool.
- An MCP endpoint that Copilot can reach from the internet. If your instance restricts inbound traffic by IP address, allow the Microsoft 365 Copilot static egress IP addresses for MCP tool calls. For the list, see [Static IP addresses for MCP and federated connectors](federated-connectors-network-requirements.md).
- An OAuth inbound integration (client ID and client secret), described in [Step 2](#step-2-create-an-oauth-inbound-integration-in-servicenow).
- End users provisioned in ServiceNow with a matching identity and at least the `itil` role, plus any roles needed for the data they request.

> [!IMPORTANT]
> The static egress IP addresses for Copilot Chat apply only to MCP requests, not to sign-in or authentication traffic. Configure access to ServiceNow's authentication endpoints separately. For Cowork, follow the network requirements linked from the [static IP guidance](federated-connectors-network-requirements.md#ip-addresses-for-cowork).

### Roles and permissions

| Task | Role required | System |
| --- | --- | --- |
| Create and publish the connector, and choose the audience | Global Administrator or AI Administrator | Microsoft 365 admin center |
| Enable or disable federated connectors for the organization, and manage staged rollout | Global Administrator or AI Administrator | Microsoft 365 admin center |
| Activate plugins | `admin` | ServiceNow |
| Activate and configure the ITSM MCP Server in MCP Server Console | `sn_mcp_server.admin` or `admin` | ServiceNow |
| Create the OAuth inbound integration | `oauth_admin`, `mi_admin`, or `admin` | ServiceNow (Machine Identity Console) |
| Use the connector | Microsoft 365 Copilot license, membership in the published audience, and a ServiceNow account with roles for the requested data | Microsoft 365 and ServiceNow |

### Readiness checklist

| # | Check | Owner |
| --- | --- | --- |
| 1 | The ServiceNow connector appears in the Microsoft 365 admin center connector gallery. | Microsoft 365 admin |
| 2 | The ITSM MCP Server plugins are installed and the server is active. | ServiceNow admin |
| 3 | The MCP endpoint URL is reachable from the internet, with no IP block or private-only route. | Network admin |
| 4 | The OAuth inbound integration uses the `a2aauthscope` auth scope and the JWT token format. | ServiceNow admin |
| 5 | The redirect URL is registered on the OAuth inbound integration. | ServiceNow admin |
| 6 | The client ID and client secret are shared securely with the Microsoft 365 admin. | ServiceNow admin |
| 7 | The pilot Microsoft Entra group is created and populated. | Microsoft 365 admin |
| 8 | Test users can sign in to ServiceNow and see test knowledge articles, catalog items, and incidents. | ServiceNow admin |

## Step 1: Activate the ITSM MCP Server in ServiceNow

A ServiceNow administrator activates the ITSM MCP Server, which is inactive by default.

1. Confirm that the ServiceNow Otto for IT Service Management, Model Context Protocol Server, and ITSM MCP Server plugins are installed.
1. In ServiceNow, go to **All** > **MCP Server Console**.
1. On the **Configuration** tab, select **Servers**, and then select **ITSM MCP Server**.
1. Change the application scope to **ITSM MCP Server**.
1. In the **Deactivate** list, select **Activate**. ServiceNow creates an OAuth client entry for the server that you can use to connect an MCP client.
1. Review the tools the server exposes, such as knowledge search, catalog, incident, and request tools, and turn off any tools you don't want available in Copilot.

When the server is active, its endpoint has this format:

```text
https://<your-instance>.service-now.com/sncapps/mcp-server/mcp/sn_itsm_mcp_server_itsm_default
```

Copy this URL. You need it when you create the connector.

For more information, see [Activate the ITSM MCP Server](https://www.servicenow.com/docs/r/it-service-management/set-up-itsm-mcp-server.html).

## Step 2: Create an OAuth inbound integration in ServiceNow

Copilot uses an OAuth 2.0 authorization code grant to sign users in to ServiceNow. Create a dedicated inbound integration for Copilot.

1. In ServiceNow, go to **All** > **MCP Server Console**. On the **Configuration** tab, select **Servers**, and then select **Set up OAuth** in the **OAuth setup required** banner. Alternatively, go to **All** > **Machine Identity Console** and select the **Inbound integrations** tab.
1. Select **New integration**, and then select **OAuth - Authorization code grant**.
1. Configure the following settings:

   | Setting | Value |
   | --- | --- |
   | Name | A recognizable name, for example, *Microsoft 365 Copilot* |
   | Redirect URLs | `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect` |
   | Auth scope | `a2aauthscope`. This scope lets the integration access the ITSM MCP Server's AI agent tools. |
   | Token Format (under **Advanced options**) | JWT |

1. Select **Save**.
1. Copy the integration's **client ID** and **client secret**, and share them securely with your Microsoft 365 administrator.

> [!IMPORTANT]
> Enter the redirect URL exactly as shown, with no typo or trailing slash. The redirect URL is the callback endpoint where ServiceNow returns the authorization code to Microsoft after the user signs in, so Microsoft can complete authentication and obtain an access token. Copilot completes sign-in through the Microsoft 365 platform's shared OAuth service, so the redirect URL points to `teams.microsoft.com` for every Copilot experience, not only Teams. You don't need to register anything in the Teams Developer Portal. For more information, see [Troubleshoot MCP and API plugin authentication](https://learn.microsoft.com/en-us/plugins/plugin-authentication-troubleshooting).

If sign-in fails, first check the redirect URL, the auth scope, and the token format.

## Step 3: Create the connector in the Microsoft 365 admin center

1. Sign in to the [Microsoft 365 admin center](https://admin.microsoft.com/) and go to **Copilot** > **Connectors** > **Gallery**.
1. Search for *servicenow*. Two entries appear: **ServiceNow Knowledge**, the synced connector under **Content management systems**, and **ServiceNow**, this connector under **IT service management tools**. Select **Add** on **ServiceNow**.

   :::image type="content" source="media/servicenow-connector-gallery.png" alt-text="Screenshot of the Microsoft 365 admin center connector gallery filtered on servicenow, with the ServiceNow connector highlighted under IT service management tools.":::

1. Review the **Display name** and **Description**. Microsoft pre-fills both, and you can change them. If your organization connects more than one ServiceNow instance, for example production and a sub-production instance, use distinct display names so users can tell them apart.
1. In **MCP URL**, enter the ITSM MCP Server URL from [Step 1](#step-1-activate-the-itsm-mcp-server-in-servicenow). The URL is validated against the format `https://<your-instance>.service-now.com/sncapps/mcp-server/mcp/sn_itsm_mcp_server_itsm_default`.
1. For **Authentication type**, keep **OAuth 2.0**. Enter the **OAuth Client ID** and **OAuth Client secret** from [Step 2](#step-2-create-an-oauth-inbound-integration-in-servicenow), and then select **Authorize** and complete the ServiceNow sign-in to verify the connection.
1. After authorization succeeds, review the **Tools** list. Select **View all tools** to see every tool the server exposes.
1. Choose the audience. Start with your pilot Microsoft Entra group, and expand to more users or your whole organization later.
1. Review and accept the notice, and then select **Create**.

   :::image type="content" source="media/servicenow-connector-configuration.png" alt-text="Screenshot of the ServiceNow connector configuration page with display name, description, MCP URL, OAuth client ID and secret, a successful authorization, and the tools list.":::

The configuration is validated before the connector is created. Invalid values block creation and produce an error that describes what to fix. Allow up to 30 minutes for the connector to be ready to test in Copilot.

## Step 4: Validate the connector

After you create the connector:

1. Confirm that the connector appears under **Your connections** with the expected audience.
1. Sign in to Copilot as a pilot user and run the following tests.
1. Record the date, instance URL, integration name, and audience in your change record.

| # | Scenario | Test | Expected result |
| --- | --- | --- | --- |
| 1 | Discovery | Open Copilot Chat or Cowork as a pilot user. | ServiceNow appears in the Chat composer menu or in Cowork. |
| 2 | Sign-in | Enter any ServiceNow prompt. | The sign-in prompt appears, consent succeeds, and no redirect error appears. |
| 3 | Knowledge | "Find the ServiceNow knowledge article on Credential Guard." | The correct article is returned with a citation. |
| 4 | Catalog | "What ServiceNow catalog items can I order for hardware?" | Only catalog items the user is entitled to are returned. |
| 5 | Tickets | "Show my open ServiceNow incidents." | Only incidents the user can see in ServiceNow are returned. |
| 6 | Permission trimming | Repeat a prompt as a user without the required ServiceNow role. | No restricted records are returned. |
| 7 | Audience control | Enter a ServiceNow prompt as a user outside the pilot group. | The connector isn't available. |
| 8 | Cowork | Run the knowledge prompt in Cowork and ask Cowork to use the result in a follow-on task. | The article is retrieved and used in the follow-on task. |

## End-user experience

For users, the ServiceNow connector works like any other federated connector. Once you publish it to their audience, they don't need to install anything.

### How users find the connector

- **Copilot Chat:** ServiceNow appears in the sources and tools menu of the composer.
- **Copilot Cowork:** ServiceNow is listed with the user's other plugins and connectors. Users go to **Plugins**, turn on ServiceNow, and connect.
- **Automatic selection:** Copilot can also choose the connector when a prompt clearly relates to ServiceNow, for example when the prompt mentions *ServiceNow* or *ITSM*.

To drive adoption, announce availability through your usual channels with a few starter prompts and a link to an internal FAQ.

### First-use sign-in

The first time a user asks a ServiceNow question, Copilot prompts them to connect to ServiceNow. Each user signs in with their own ServiceNow credentials, usually through single sign-on, and consents. If your instance requires multifactor authentication, the user completes it during sign-in. Microsoft stores the token, so later prompts run without another sign-in until the token expires or is revoked.

### Example prompts

Prompts that use Outlook email, Teams messages, or document creation require those data sources and features to be available in the Copilot experience you're using. Results depend on the tools enabled on your ITSM MCP Server and your ServiceNow permissions.

| Experience | Scenario | Example prompt |
| --- | --- | --- |
| Copilot Chat | Check your incidents | "Using ServiceNow, show me my open incidents and their current priority." |
| Copilot Chat | Find a knowledge article | "Find the ServiceNow knowledge article that explains how to request VPN access." |
| Copilot Chat | Browse the catalog | "What ServiceNow catalog items are available for requesting a new laptop?" |
| Copilot Chat | Summarize a ticket | "Summarize ServiceNow incident \<incident number\> and the latest work notes." |
| Copilot Cowork | Turn knowledge into a document | "Using ServiceNow ITSM, find the knowledge article for resetting MFA and create a one-page how-to document for new starters." |
| Copilot Cowork | Report on team incidents | "Pull my team's P1 and P2 incidents from ServiceNow this week and draft a status update email to my manager." |
| Copilot Cowork | Raise a request | "Raise a ServiceNow catalog request for a monitor for me." This prompt works only when write tools are enabled, and Cowork asks for approval before it acts. |

## Data handling, privacy, and security

The connector retrieves ServiceNow data at query time and doesn't index or store it permanently. Access is governed by each user's ServiceNow roles, ACLs, and user criteria, and by the audience the administrator selects.

Depending on the tools enabled on the ITSM MCP Server, the connector can create or update ServiceNow records, such as incidents, catalog requests, or work notes. These capabilities are subject to the user's ServiceNow permissions and require the user's approval in Copilot.

Microsoft stores the OAuth client secret and each user's token securely and uses them only for that user's requests. To revoke access, deactivate the inbound integration in ServiceNow or delete the connector in the Microsoft 365 admin center.

For Microsoft's privacy practices, see the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).

## Troubleshooting

| Issue | Likely cause | Resolution |
| --- | --- | --- |
| Redirect URI error at sign-in | The redirect URL isn't registered on the inbound integration, or it has a typo or trailing slash. | Add `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect` exactly to **Redirect URLs** on the integration, and try again. |
| Sign-in completes in ServiceNow, but the connection fails after the redirect | The instance blocks the token request to `https://<your-instance>.service-now.com/oauth_token.do`, for example through adaptive authentication, an IP access control, or another instance security setting. | Ask your ServiceNow administrator to check the adaptive authentication policies and the transaction logs (`syslog_transaction`) for the token request, and to allow the IP ranges required for authentication. MCP static egress IPs don't apply to authentication traffic. If nothing is logged, open a case with ServiceNow Support. |
| Authentication fails because of invalid, revoked, or expired credentials | The client ID or client secret is wrong, or the secret was rotated. | Re-enter the client ID and client secret in the connector's authentication settings. Also check that the auth scope is `a2aauthscope` and the token format is JWT. |
| MCP URL validation fails | The URL isn't in the expected format or isn't reachable from the internet. | Use the `sn_itsm_mcp_server_itsm_default` path, and check IP allow lists and proxies. |
| No tools, or fewer tools than expected | The ITSM MCP Server isn't active, the tools are turned off, or the user lacks the required roles. | Confirm the server is active in MCP Server Console and the tools you need are enabled. Confirm the user has the ServiceNow roles those tools require. |
| Connector not visible to a user | The user isn't in the audience, or the connector is still being provisioned. | Confirm the user is in the selected audience, and allow up to 30 minutes after creation. |
| Copilot doesn't use ServiceNow for a relevant prompt | The user hasn't signed in, or the prompt doesn't clearly relate to ServiceNow. | Confirm the user signed in through the connector. Start a new conversation, or mention ServiceNow in the prompt. |
| Missing data or permission errors | The user's ServiceNow roles or ACLs don't allow access to the records. | Confirm the user's roles, ACLs, and user criteria grant access to the requested tables and records. |

For additional sign-in guidance, see [Troubleshoot MCP and API plugin authentication](https://learn.microsoft.com/en-us/plugins/plugin-authentication-troubleshooting).

## Get support

Open a support request with the service responsible for the issue:

- **ServiceNow Support:** ServiceNow instance configuration, the ITSM MCP Server and its tools, the OAuth inbound integration, token endpoint errors, and ServiceNow data or permissions.
- **Microsoft Support:** Connector setup in the Microsoft 365 admin center, deployment and visibility, and how Copilot displays results.

## Frequently asked questions

### Is my ServiceNow data stored in Microsoft 365?

No. The connector retrieves data at query time and doesn't index or store it permanently.

### Can I control who can use the connector?

Yes. During setup, choose selected users or groups, or your whole organization.

### Does this connector replace the ServiceNow synced connectors?

No. The ServiceNow Knowledge, Catalog, and Tickets synced connectors index content for search and agents. This federated connector uses live data from the ITSM MCP Server. You can use both.

### Can I use the connector in agents or Copilot Studio?

Not currently. The connector is available in Copilot Chat and Copilot Cowork. To ground agents in ServiceNow content, use the ServiceNow synced connectors.

### Can users sign in with Microsoft Entra ID instead of OAuth?

Not directly. The ServiceNow ITSM MCP Server supports OAuth 2.0 only. If your ServiceNow instance is configured for single sign-on with Microsoft Entra ID, users complete that sign-in on the ServiceNow sign-in page.

### Can I see which tools the connector exposes?

Yes. After you authorize the connection during setup, the configuration page lists the tools the server exposes. The tools come from your ServiceNow instance and can change when your ServiceNow administrator turns tools on or off in MCP Server Console.

### Are other ServiceNow MCP servers supported?

No. The connector supports the ITSM MCP Server only.

## Related links

- [Admin-published federated connectors](admin-published-federated-connectors.md)
- [MCP authentication guidance](https://aka.ms/mcpauth)
- [Static IP addresses for MCP and federated connectors](federated-connectors-network-requirements.md)
- [ServiceNow Knowledge connector overview](servicenow-knowledge-overview.md)
- [ServiceNow Tickets connector overview](servicenow-tickets-overview.md)
- [ServiceNow Catalog connector overview](servicenow-catalog-overview.md)
- [Activate the ITSM MCP Server (ServiceNow documentation)](https://www.servicenow.com/docs/r/it-service-management/set-up-itsm-mcp-server.html)
- [Connecting to an MCP server from an MCP client (ServiceNow documentation)](https://www.servicenow.com/docs/r/intelligent-experiences/connect-mcp-server-client.html)
- [ITSM MCP Server tools (ServiceNow documentation)](https://www.servicenow.com/docs/r/it-service-management/itsm-mcp-server-tools-reference.html)
