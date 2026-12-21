---
title: "Deploy the ServiceNow Tickets connector"
ms.author: jasonjoh
author: jasonjoh
manager: calvindrover
ms.reviewer: mayanksethi
audience: Admin
ms.audience: Admin
ms.topic: how-to
ms.date: 09/19/2026
ms.localizationpriority: Medium
description: "Find information about how to deploy the ServiceNow Tickets Copilot connector in the Microsoft 365 admin center, including prerequisites, configuration steps, and customization options."
---

# Deploy the ServiceNow Tickets Copilot connector

The ServiceNow Tickets Microsoft 365 Copilot connector allows organizations to index ticket records from ServiceNow and makes them searchable across Microsoft 365 experiences, including Microsoft 365 Copilot and Microsoft Search. This article describes the steps to deploy and customize the ServiceNow Tickets connector.

To prepare the ServiceNow instance for your authentication method, start with the [ServiceNow Tickets setup checklist](servicenow-tickets-admin-setup.md#setup-checklist).

## Prerequisites

Before you deploy the ServiceNow Tickets connector, make sure that the ServiceNow environment is configured in your organization. The following table summarizes the steps to configure the ServiceNow environment and deploy the connector.

| Role | Task |
|------|------|
| ServiceNow admin | [Configure the environment](servicenow-tickets-admin-setup.md#configure-the-servicenow-environment) |
| ServiceNow admin/Network admin | [Grant table access and complete the deployment prerequisites](servicenow-tickets-admin-setup.md#step-2-grant-table-access) |
| Microsoft 365 admin | [Deploy the connector in the Microsoft 365 admin center](#deploy-the-connector) |
| Microsoft 365 admin | [Customize connector settings](#customize-settings) |

Before you deploy the connector, make sure that you meet the following prerequisites:

- You're a Microsoft 365 admin.
- You have access to your organization’s ServiceNow instance URL.
- You created a ServiceNow service account with read access to required tables.
- The network firewall allows access to Microsoft connector IP ranges.
- You provisioned OAuth or OpenID Connect credentials, if applicable.

## Deploy the connector

Use the authentication method and ServiceNow account you prepared in the setup checklist.

To add the ServiceNow Tickets connector for your organization:

1. In the Microsoft 365 admin center, in the left pane, choose **Copilot** > **Connectors**.
2. Go to the **Connectors** tab, and in the left pane, choose **Gallery**.
3. From the list of available connectors, choose **ServiceNow Tickets**.

### Set display name

The display name is used to identify references in Copilot responses to help users recognize the associated file or item. The display name also signifies trusted content and is used as a content source filter.

You can accept the default **ServiceNow** display name, or customize the value to use a display name that users in your organization recognize.

For more information about connector display names and descriptions, see [Enhance Copilot discovery of connector content](/microsoft-365/copilot/connectors/enhance-copilot-discovery).

### Set instance URL

To connect to your ServiceNow data, you need your organization's ServiceNow instance URL, which is typically the following format:

`https://<your-organization-name>.service-now.com`

You can find your instance name in the ServiceNow admin dashboard or by checking the sign in URL used by your organization.

### Choose authentication type

To authenticate and sync content from ServiceNow, choose one of the following supported methods:

- **Federated Auth** (recommended) - For details, see [Federated Auth](#federated-auth-federated-identity-credentials).
- **Basic authentication** - Use a ServiceNow account with read access to required tables and to the `task` and `sys_user` tables to authenticate your instance.
- **ServiceNow OAuth** - Configure an OAuth endpoint in ServiceNow and provide client ID and secret. For details, see [OAuth 2.0](#oauth-20).
- **Microsoft Entra ID OpenID Connect** - Register an application in Microsoft Entra ID and configure an OAuth OIDC provider in ServiceNow. For details, see [Microsoft Entra ID OpenID Connect](#microsoft-entra-id-openid-connect).

#### Federated Auth (Federated Identity Credentials)

Federated Auth uses a Microsoft application with OpenID Connect (OIDC) so that the connector authenticates to your ServiceNow instance without storing or rotating a client secret. Before you begin, make sure you have:

- A ServiceNow admin account with privileges to create OIDC providers and users.
- Your Microsoft Entra tenant ID (Directory ID), available from the Azure portal under **Microsoft Entra ID** > **Overview**.

<a id="step-1-get-the-service-principal-object-id"></a>

#### Get the service principal object ID

You need the Service Principal Object ID of the first-party connector application in your tenant. This is the Object ID of the service principal (enterprise application), not a new app registration.

**Option A: PowerShell (recommended)**

1. Install the Azure PowerShell module (if not already installed):
    ```powershell
    Install-Module -Name Az -AllowClobber -Scope CurrentUser
    ```
2. Sign in to your Azure account:
    ```powershell
    Connect-AzAccount
    ```
3. Retrieve the service principal by using the application ID provided by Microsoft:
    ```powershell
    Get-AzADServicePrincipal -ApplicationId "933838e2-bec1-440f-a634-9363c82e5b6d"
    ```
4. From the output, copy the **Id** value. This is the service principal object ID.

**Option B: Microsoft Graph API**

1. Call the service principals endpoint:

    ```http
    GET https://graph.microsoft.com/v1.0/servicePrincipals?$filter=appId eq '933838e2-bec1-440f-a634-9363c82e5b6d'
    ```

2. In the JSON response, copy the **id** field. This is the service principal object ID.

> [!TIP]
> If you get a permissions error in Graph Explorer, select **Modify Permissions** and grant consent for the required permissions.

<a id="step-2-create-the-oidc-provider-in-servicenow"></a>

#### Create the OIDC provider in ServiceNow

1. In ServiceNow, go to **All** > **System OAuth** > **Application Registry**.
2. Select **New**.
3. The configuration steps differ depending on your ServiceNow version.

    **For Yokohama and earlier versions**
    - Choose **Configure an OIDC provider to verify ID tokens**.

    **For Zurich and later versions**
    - Select **New Inbound Integration Experience** > **New Integration**.
    - Choose **Third party ID token issued by OIDC supporting identity provider**.

4. Fill in the fields as described in the OIDC provider configuration tables below.

**OIDC provider configuration**

Use the following values in the registration form.

| Field | Value |
| --- | --- |
| Name | Microsoft Entra ID |
| Provider name | Microsoft Entra ID (select existing or create new) |
| Client ID | `933838e2-bec1-440f-a634-9363c82e5b6d` |
| Active | Checked |

Under **OAuth OIDC Provider Configuration**, determine whether a Microsoft Entra ID option already appears in the **OIDC Provider** dropdown. If it exists, select it. If not, select **Create a new configuration** and provide the following values.

| Field | Value |
| --- | --- |
| OIDC Provider Configuration Name | Microsoft Entra ID |
| OIDC Metadata URL | `https://login.microsoftonline.com/<tenantId>/v2.0/.well-known/openid-configuration` (replace `<tenantId>` with your Microsoft Entra tenant ID) |
| OIDC Configuration Cache Lifespan | 120 |
| User Claim | `sub` or `oid` |
| User Field | User ID |
| Enable JTI Verification | Disabled |

For **User Claim**, enter `sub` when the Microsoft Entra ID token's subject should match the ServiceNow user, or `oid` when the object ID should match the ServiceNow user. This field has no default, so you must set it. If sign-in fails to resolve the user, switch the value.

Set **Scope Restriction** (labeled **Auth Scope** in some releases) to **Useraccount scoped** (`useraccount`).

<a id="step-3-create-the-servicenow-integration-user"></a>

#### Create the ServiceNow integration user

1. In ServiceNow, go to **All** > **User Administration** > **Users**.
2. Select **New**.
3. Set the following fields.

| Field | Value |
| --- | --- |
| User ID | Object ID of the Microsoft connector's service principal in your tenant |
| Identity Type | Machine |
| Active | Checked |

4. Save the user record.

**Assign roles to the integration user**

Open the user record and, in the **Roles** related list, add these roles: `itil`, `user_admin`.

> [!NOTE]
> If you assigned a customer role to the service account you created for crawling and connection setup, add that custom role to this integration user.

#### Verification

Before you grant table access, verify the OIDC configuration and the integration user:

1. **OIDC provider** — Go to **System OAuth** > **Application Registry** and confirm the Microsoft Entra ID entry is **Active** with the correct Client ID and metadata URL.
2. **OAuth scope and user claim** — On the OAuth OIDC entity, confirm that **Scope Restriction** (labeled **Auth Scope** in some releases) is set to **Useraccount scoped** (`useraccount`). On the OIDC Provider Configuration, confirm that **User Claim** is `sub` or `oid` and that it matches the value stored as the integration user's **User ID**.
3. **Integration user** — Go to **User Administration** > **Users**, find the user by the service principal object ID, and confirm that the correct roles are assigned.

Next, [grant table access to this integration user](servicenow-tickets-admin-setup.md#step-2-grant-table-access). When you create the connection in the Microsoft 365 admin center, select **Federated Auth** as the authentication method and provide your ServiceNow instance URL. The connector authenticates using the OIDC token issued by Microsoft Entra ID.

#### OAuth 2.0

Provision an OAUTH endpoint in your ServiceNow instance for the ServiceNow Tickets connector to access. For more information, for previous versions of Service now, see [Create an endpoint for clients to access the instance](https://www.servicenow.com/docs/bundle/xanadu-platform-security/page/administer/security/task/t_CreateEndpointforExternalClients.html); for Zurich versions, see [Configure an OAuth authorization code grant](https://www.servicenow.com/docs/r/platform-security/authentication/configure-an-oauth-authorization-code-grant.html).

Use the information in the following table to complete the endpoint creation form.

| Field | Description | Recommended value |
|   --- | --- | --- |
| Name | Unique value that identifies the application that you require OAuth access for. | Microsoft Search |
| Client ID | A read-only, autogenerated unique ID for the application. The instance uses the client ID when it requests an access token. | NA |
| Client secret | With this shared secret string, the ServiceNow instance and Microsoft Search authorize communications with each other. | Follow security best practices by treating the secret as a password. |
| Redirect URL | A required callback URL that the authorization server redirects to. | For **M365 Enterprise**: https://<span>gcs.office.</span>com/v1.0/admin/oauth/callback,</br> For **M365 Government**: https://<span>gcsgcc.office.<span>com/v1.0/admin/oauth/callback |
| Logo URL | A URL that contains the image for the application logo. | NA |
| Active | Select the check box to make the application registry active. | Set to active |
| Refresh token lifespan | The number of seconds that a refresh token is valid. By default, refresh tokens expire in 100 days (8,640,000 seconds). | 31,536,000 (one year) |
| Access token lifespan | The number of seconds that an access token is valid. | 43,200 (12 hours) |
| Auth Scope | The level of access an application has to a resource | useraccount |

Choose the ServiceNow account that authorizes crawling. It needs at least read access to the `task` and `sys_user` tables. [Grant the required table permissions](servicenow-tickets-admin-setup.md#step-2-grant-table-access) to that account. When you create the connection, enter the endpoint's client ID and client secret and authorize crawling with the same account.

#### Microsoft Entra ID OpenID Connect

To use Microsoft Entra ID OpenID Connect:

1. Register a new app as a single tenant in Microsoft Entra ID. You don't need a redirect URI. For more information, see [Register an application](/azure/active-directory/develop/quickstart-register-app#register-an-application). 
2. Copy the **Application (client) ID** and **Directory (tenant) ID** for the app.
3. Create a client secret for the app and save it securely.
    - Go to **Manage** > **Certificates and secrets**.
    - Choose **+ new client secret**.
    - Provide a name and choose **Save**.
4. Use the following PowerShell cmdlets to retrieve the service principal object ID.

```powershell
    Install-Module -Name Az -AllowClobber -Scope CurrentUser
```

```powershell
    Connect-AzAccount
```

```powershell
    Get-AzADServicePrincipal -ApplicationId "Application-ID"
```

Replace "Application-ID" with the Application (client) ID of the app you just registered. Note the value of the ID object from the PowerShell output; this value is the Service Principal Object ID.<br>
Alternatively, you can retrieve the information from the Microsoft Entra admin center: <br>
        a. On the app registration, go to **Overview**. <br>
        b. Choose **managed application in local directory**. <br>
        c. Choose the URL and copy the **ObjectID**. This is the Service Principal Object ID.

5. In your ServiceNow instance, register a new OAuth OIDC entity. For details, see [Create an OAuth OIDC provider](https://docs.servicenow.com/bundle/xanadu-platform-security/page/administer/security/task/add-OIDC-entity.html). Use the values listed in the following table in the registration form; leave other fields as default.

| Field | Description | Value |
| --- | --- | --- |
| Name | A unique name for the OAuth OIDC entity. | Microsoft Entra ID |
| Client ID | From Microsoft Entra ID registration | Application (client) ID |
| Client Secret | Generated automatically by ServiceNow | Leave the generated value unchanged |

> [!NOTE]
> After you create the OAuth OIDC entity, the client secret is generated automatically in ServiceNow. You can leave this auto-generated client secret as is; you don't need to replace it with the client secret from the Microsoft Entra admin center.

6. In the **OAuth OIDC Provider Configuration** field, select the search icon, and then select **New**.

7. Fill out OIDC provider configuration form as follows:

| Field | Value |
| --- | --- |
|  OIDC Provider |  Microsoft Entra ID |
|  OIDC Metadata URL | Use the following URL: `https://login.microsoftonline.com/<tenantId>/v2.0/.well-known/openid-configuration`.<br/><br/>Replace `<tenantId>` with the Directory (tenant) ID. |
|  OIDC Configuration Cache Life Span |  120 |
|  Application | Global |
|  User Claim | `sub` or `oid` |
|  User Field | User ID |
|  Enable JTI claim verification | Disabled |

For **User Claim**, enter `sub` when the Microsoft Entra ID token's subject should match the ServiceNow user, or `oid` when the object ID should match the ServiceNow user. This field has no default, so you must set it. If sign-in fails to resolve the user, switch the value.

Set **Scope Restriction** (labeled **Auth Scope** in some releases) to **Useraccount scoped** (`useraccount`).

8. Choose **Submit** to save the configuration.

9. Create a ServiceNow account. For details, see [Create a user in ServiceNow](https://docs.servicenow.com/bundle/xanadu-platform-administration/page/administer/users-and-groups/task/t_CreateAUser.html). Use the following values; leave other fields as default:

| Field | Recommended value |
| --- | --- |
| User ID | Service Principal ID |
| Web service access only | Checked |

10. Assign the **itil** role read access to the `task` and `sys_user` tables to the ServiceNow account. For details, see [Assign a role to a user](https://docs.servicenow.com/bundle/xanadu-platform-administration/page/administer/users-and-groups/task/t_AssignARoleToAUser.html). Next, [grant table access to this user](servicenow-tickets-admin-setup.md#step-2-grant-table-access). When you create the connection in the Microsoft 365 admin center, enter the Entra app's **Application (client) ID** and **client secret**.

> [!NOTE]
> Don't enable `Assignment required`. For more information, see [Assignment required](/entra/identity/enterprise-apps/application-properties#assignment-required).

After you enter the authentication details, select **Authorize**.

## Customize settings

Before you publish the connection, set up the **Content** and **Users** settings for the connector. You can also choose to configure the **Sync details** (optional) for the connector.

The following table lists the default values that are set.

| Category | Default value |
|----------|----------------|
| Users | Only people with access to this data source |
| Content | Incident table selected by default; filter set to `Active=true^sys_created_on>javascript:gs.beginningOfLast6Months()`.|
| Sync | Full crawl: daily<br>Incremental crawl: every 15 minutes |

### Customize user settings

#### Access permissions

On the **Users** tab, the ServiceNow Tickets connector supports search permissions visible to **Only people with access to this data source**. Don't select **Everyone** - this option isn't supported.

- Under **Access permissions**, select **Only people with access to this data source**.
- Provide at least one rule for all the tables selected for indexing. For each table in the side panel, select the down arrow to expand, and then select **Add rule**.
- For each table, allow read permissions for users by selecting the allowed user fields from the dropdown list. Indexed ticket items are visible only to users who have access to them via any of the user fields that you can select, such as Assigned to, Opened by, or Closed by.
- You can also provide access to the tables based on roles. Ensure that you provide the exact name of the table as it appears in ServiceNow. The following are examples of role names: 

    - itil
    - asset
    - admin or security_admin
    - snc_internal
    - Table-specific roles such as sn_request_write, sn_request_approver_read, sn_request_read.
    - Any other custom roles like incident_read, change_manager, hr_admin.

    > [!NOTE]
    > `itil` is the most common role for IT agents, technicians, and fulfillers. It provides Fulfiller/Agent Access (Read, Write, Create) to core IT Service Management (ITSM) tables like Incident (incident), Problem (problem), Change (change_request).

- Users in either the added roles or the user fields get access to the table records.
- Choose **Save** for each table.

> [!NOTE]
> The Preview section displays sample tickets without enforcing the selected access permissions. Those permissions are enforced after deployment when the connector returns results.

#### Mapping identities

Choose whether your ServiceNow instance has Microsoft Entra ID provisioned users or non-Microsoft Entra ID users:

1. Choose the default mapping option **Microsoft Entra ID** if the email ID of ServiceNow users is the same as the user principal name (UPN), or email of the users in Microsoft Entra ID.
2. Choose the **Non-Microsoft Entra ID** option if the email ID of ServiceNow users is different from the UPN of users in Microsoft Entra ID. You can provide a custom mapping formula. For more information, see [Map your non-Entra ID identities](map-non-entra-id.md).

### Customize content settings

You can:

- Modify the query string to filter tickets to index.
- Select more tables beyond the default `incident` table.
- Define schema attributes for each nondefault or custom property (searchable, queryable, retrievable, refinable).
- Customize the URL format for ticket links using expressions and rules based on entity type or the tables selected for indexing.

#### Query string

ServiceNow uses the following default filter: `sys_created_on>javascript:gs.beginningOfLast6Months()`.

Modify this filter to index only specific ticket items based on your organization's needs. Use the ServiceNow encoded query string builder to create custom filters. For more information, see [Generate an encoded query string through a filter](https://www.servicenow.com/docs/bundle/xanadu-platform-user-interface/page/use/using-lists/task/t_GenEncodQueryStringFilter.html). 

#### Manage indexed properties

The indexed properties affect how users can search, filter, and view catalog ticket items in Microsoft 365 Copilot.

You can add or remove available tables from your ServiceNow data source. Microsoft 365 selects the `incident` table by default. You can choose to select more tables from the dropdown.

> [!NOTE]
> You can view but not edit the schema attributes (Searchable, Queryable, Retrievable, Refinable), semantic labels, and aliases for these default properties. You can, however, add more custom properties, and you can edit their attributes when you create the connection. For a published connection, you can't edit any of the property attributes. 

The following table lists the properties that the ServiceNow Tickets connector indexes by default.

| Property |Semantic Label |Description |Schema Attributes|
| :---: | :---: | --- | :---: |
| AccessUrl  | `url` | The target URL of the ticket in the data source. | Retrieve |
| AssignedTo | | Name of the person to whom the ticket is assigned | Query, Refine, Retrieve |
| AssignmentGroup | | The team or department responsible for working on and resolving the ticket. | Query, Refine, Retrieve |
| BusinessDaysTaken | | A system-calculated field that shows the number of business days it took to complete the ticket. | |
| Category | | The broad classification of the ticket, such as "Hardware," "Software," or "Network." | |
| CausedBy | | Links the current ticket to another record (like a problem or a change request) that caused the issue. | |
| CausedByURL | |  The URL field provides a direct link to that causing record. | |
| ClosedAt | | The date and time the ticket was closed. | Query, Retrieve |
| ClosedBy | | The user who closed the ticket. | Query, Retrieve |
| CompletedWork | | Resolution Notes where agents can log the work they performed to resolve the ticket. | Query, Retrieve |
| ConfigurationItem | | A reference to the specific piece of item or service affected that the ticket relates to. | Query, Retrieve, Search |
| Description `[Content]` | | Description for the item | Search |
| DueDate | | The date by which the ticket should be resolved | Query, Retrieve |
| EntityType | | The display value of the ticket type, such as Incident, Requested Item, and so on. | Query, Refine, Retrieve | 
| FollowUp | |  A field used to schedule a follow-up action or reminder for the ticket. | Query, Retrieve |
| IconUrl   | `IconUrl` | Icon URL that represents the ticket's type. | Retrieve |
| ItemCategoryPath | | The path of the item's category | Query, Refine, Retrieve |
| Location | | The physical location associated with the user or the configuration item. | Query, Retrieve, Search |
| Number | | A unique, system-generated identifier for the ticket (for example, INC0012345). | Query, Retrieve, Search |
| OpenedBy   | `Authors` | Name of people who participated/collaborated on the item in the data source. | Query, Retrieve |
| Parent | |  Provides the ticket number of the parent ticket. | Query, Retrieve |
| ParentURL | | Provides the URL of the parent tickets | Retrieve |
| Priority | | The importance of the ticket, often calculated based on the ticket's Impact and Urgency. | Query, Refine, Retrieve |
| RequestedBy | | The user who submitted the ticket or requested the service. | Query, Refine, Retrieve |
| Severity | |  The degree to which the incident affects the business, which is a factor in determining its Priority. | |
| ShortDescription   | `Title` | The title of the item that you want to be shown in search and other experiences. | Retrieve, Search |
| Status | | The current state of the ticket in its lifecycle, such as "New," "In Progress," or "Closed." | Query, Refine, Retrieve |
| Subcategory | | A more specific classification within the main category, like "Laptop" under "Hardware." | |
| SysClassName | | The ServiceNow table identifier from `sys_class_name`, such as `incident` or `sc_req_item`. | Query, Refine, Retrieve | 
| SysCreatedBy   | `Created by` | Name of the person who created the item in the data source. |  Query, Retrieve |
| SysCreatedOn   | `Created date time` | Date and time that the item was created in the data source. |  Query, Retrieve |
| SysId | | The unique 32-character ID for the ticket record, used for back-end identification | |
| SysTags  | | Keywords or tags that can be added to the ticket to improve searchability. | Query, Refine, Retrieve |
| SysUpdatedBy   | `Last modified by` | Name of the person who most recently edited the item in the data source. | Query, Retrieve  |
| SysUpdatedOn  | `Last modified date time` | Date and time the item was last modified in the data source. | Query, Refine, Retrieve  |

#### Set a default expression for AccessURL

To define a custom expression for the **AccessURL** property:

1. On the **Content** tab, go to **Manage properties**.
1. In the **Properties** table, select the **AccessURL** property.
1. In the side panel, under **Default expression**, enter your custom expression in the **New default expression** field. Use `${PropertyName}` syntax for dynamic values. For the `table` parameter, use `SysClassName`. For example: `https://instancedomain.service-now.com/esc?id=ticket&table=${SysClassName}&sys_id=${SysId}&view=sp`.
1. **Select Save changes**.
1. To preview the result, select **Preview data** and scroll to the customized property.

> [!NOTE]
> You can customize the **AccessURL** property for both new and existing ServiceNow Tickets connections. You don't need to create a new connection.

#### Add rules for conditional expressions

You can override the default expression for specific ticket items by using rules based on property filters. To add a rule: 

1. Under **Set additional rules to configure expressions**, select **Add new rule**.
1. In the rule panel:

    1. Choose a filter property (for example, Entity Type).
    1. Enter one or more values (comma-separated, case-sensitive).
    1. Define the custom expression for those values.

1. Select **Save changes**.
1. To preview, select **Preview data** and scroll to the customized property.

> [!NOTE]
> If multiple rules apply to an item, the first rule in the list is used. Changes take effect after the next full crawl.

For more information, see [Customize values for certain schema properties](deployment-overview.md#customize-values-for-certain-schema-properties).

### Customize sync intervals

You can change the default values for crawl frequency:

- **Full crawl** – Reindexes all content, removes deleted content, and updates all permissions. The default frequency is daily.
- **Incremental crawl** – Syncs only changed content, not permissions updates. The default frequency is every 15 minutes.

Note the following points:

- Identities (users and groups) or access permissions are only updated with full crawls. Incremental crawls don't update access permissions or group memberships.
- During a full crawl, including the first full crawl, content sync and identity sync (reading users and permissions) run in parallel. The full crawl is complete when both content and identity sync are completed.
- The periodic full crawls are faster than the first full crawl because the first crawl includes first-time discovery and ingestion of users, permissions, and content items. Periodic full crawls only ingest the newly discovered items, users, and user criteria.

For more information about full and incremental crawls, see [Guidelines for crawl settings](/microsoft-365/copilot/connectors/deployment-overview#guidelines-for-crawl-settings).

## Roll out

To roll out to a limited audience, choose the toggle next to **Rollout to limited audience** and specify the users and groups to roll the connector out to. For more information, see [Staged rollout](staged-rollout.md).

Choose **Create** to deploy the connection. The ServiceNow Tickets Copilot connector starts indexing content right away.

After you create your connection, you can review the status (including count of indexed users and items) by selecting the connector in the **Connectors** section of the [Microsoft 365 admin center](https://admin.microsoft.com/).

When the connection status is ready, you can validate the indexed ticket item using the index browser by providing the `sys_id` of any ticket item and checking its permissions for users. For more information, see [Search and validate indexed content](indexed-content.md).

## Related content

- [ServiceNow Tickets connector overview](servicenow-tickets-overview.md)
- [Set up the ServiceNow service for connector ingestion](servicenow-tickets-admin-setup.md)
- [Troubleshoot issues with the ServiceNow Tickets connector](servicenow-tickets-troubleshooting.md)
