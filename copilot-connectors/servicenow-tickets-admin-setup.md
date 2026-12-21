---
title: "Set up the ServiceNow service for ServiceNow Tickets connector ingestion"
ms.author: jasonjoh
author: jasonjoh
manager: calvindrover
ms.reviewer: mayanksethi
audience: Admin
ms.audience: Admin
ms.topic: concept-article
ms.date: 10/07/2026
ms.localizationpriority: Medium
description: "Get the steps that the ServiceNow admin needs to complete for your organization to configure the ServiceNow Tickets Copilot connector."
---

# Set up the ServiceNow service for ServiceNow Tickets connector ingestion

The ServiceNow Tickets Microsoft 365 Copilot connector allows organizations to index ticket records from ServiceNow and makes them searchable across Microsoft 365 experiences, including Microsoft 365 Copilot and Microsoft Search. This article provides information about the configuration steps that ServiceNow admins need to complete in order for your organization to deploy the [ServiceNow Tickets connector](servicenow-tickets-overview.md).

For information about how to deploy the connector, see [Deploy the ServiceNow Tickets connector](servicenow-tickets-deployment.md).

## Setup checklist

Start with the [environment checklist](#configure-the-environment). Then prepare one authentication method, grant its ServiceNow user read access, and complete the prerequisites before the Microsoft 365 admin creates the connection.

### Configure the environment

| Task | Role |
|------|------|
| [Identify the instance URL](#identify-the-servicenow-instance-url) | ServiceNow admin |
| [Identify the portal configuration](#identify-the-servicenow-portal-configuration) | ServiceNow admin |
| [Define attribute mapping](#define-servicenow-attribute-mapping) | ServiceNow admin |

Review the [default table and schema selections](#review-default-table-and-schema-configurations) before granting access. The default table is `incident`; you can add other child tables of `task` as needed.

### Step 1: Prepare authentication

| Authentication method | What to prepare | ServiceNow user to grant access to in step 2 |
| --- | --- | --- |
| Federated Auth (recommended) | [Get the tenant ID and service principal object ID, configure the OIDC provider, and create the integration user](servicenow-tickets-deployment.md#federated-auth-federated-identity-credentials). | The integration user whose **User ID** is the object ID of the Microsoft connector's service principal in your tenant. |
| Microsoft Entra ID OpenID Connect | [Register your own app, configure the OIDC provider, and create the integration user](servicenow-tickets-deployment.md#microsoft-entra-id-openid-connect). Keep the Entra app's client ID and client secret for deployment. | The integration user whose **User ID** is the object ID of your app's service principal, not the application (client) ID. |
| OAuth 2.0 | [Configure the ServiceNow OAuth endpoint](servicenow-tickets-deployment.md#oauth-20). Keep its client ID and client secret for deployment. | The ServiceNow account that will authorize crawling, not the OAuth application. |
| Basic authentication | Identify the ServiceNow account you will use to read tickets, including the `task` and `sys_user` tables. | The ServiceNow account whose credentials you enter during deployment. |

### Step 2: Grant table access

As the ServiceNow admin, review the [roles and table permissions required for Tickets](#create-service-account-and-assign-read-permissions). [Grant table access manually](granting-table-access-servicenow-tickets.md) to the user you identified in step 1. In that user's record, confirm that the **Roles** list includes the role you used to grant table access. If your configuration requires read access to `sys_db_object`, configure both row-level and field-level ACLs for that table.

<a id="set-up-prerequisites"></a>

### Step 3: Complete deployment prerequisites

Confirm which ticket tables and fields to index, and then review the following checks for your instance.

| Task | Role |
|------|------|
| [Identify item count for ingestion](#identify-item-count-for-ingestion) | ServiceNow admin |
| [Add Microsoft 365 IP address to allowlist](#add-microsoft-365-ip-address-to-the-allowlist) | Network admin |
| [Resolve issues with SSO configuration](#resolve-connector-setup-issues-with-servicenow-sso-configuration) | ServiceNow admin |
| [Review default table and schema configurations](#review-default-table-and-schema-configurations) | ServiceNow admin |

### Step 4: Create the connection

Give the Microsoft 365 admin the instance URL and the ticket tables and fields to index. The Microsoft 365 admin can then [deploy the Tickets connector](servicenow-tickets-deployment.md#deploy-the-connector) by using the authentication method you selected in step 1.

## Configure the ServiceNow environment

The following sections describe the admin tasks to configure the ServiceNow Tickets environment to enable and optimize the connection.

### Identify the ServiceNow instance URL

To connect Copilot connectors to your ServiceNow data, you need your organization’s ServiceNow instance URL. The URL is typically the following format:

`https://<your-organization-name>.service-now.com`

If you have a custom URL:

- In your ServiceNow instance, go to **All** > **Custom URL** > **Custom URLs**.


### Identify the ServiceNow portal configuration

By default, when users select links generated by Copilot for ServiceNow Tickets content, the URLs follow the standard format:

`https:// <your-organization-name>.service-now.com/sp?&sys_id=<sys_id>&view=sp&id=ticket&table=<entityType> `

If your organization uses a different URL, you can customize the URL when you deploy the connector. For more information, see [Customize values for certain schema properties](deployment-overview.md#customize-values-for-certain-schema-properties).

### Define ServiceNow attribute mapping

By default, Microsoft Entra ID maps identities from your data source by checking whether the email ID of ServiceNow users matches the user principal name (UPN) or **Mail** attribute in Microsoft Entra ID.

If this default mapping doesn’t meet your organization’s needs, define a custom mapping formula. For more information, see [Map your non-Entra ID identities](map-non-entra-id.md).

## Set up connector prerequisites

The following sections describe the prerequisite steps to complete before deploying the ServiceNow Tickets connector.

### Create service account and assign read permissions

Create a ServiceNow service account with the **itil role** assigned and read access to the table records listed in the following table.

**Feature** | **Read access required tables** | **Description**
--- | :---: | ---
Index base [Task table fields](https://docs.servicenow.com/bundle/sandiego-platform-administration/page/administer/task-table/reference/r_ImportantTaskTableFields.html#r_ImportantTaskTableFields) | `task` | Read default fields from task tables
Index ticket attachments | `sys_attachment` | Read attachment metadata
| | `sys_attachment_doc` | Read attachment content
Sync user tables | `sys_user` | Read user access details for tickets
| | `sys_user_has_role` | Read role information of users
| | `sys_user_grmember` | Read group membership of users
| | `sys_user_group` | Read user group segments
| | `sys_group_has_role` | Read  group roles
| | `sys_user_role` | Read user roles
| | `sys_user_role_contains` | Reads role inheritance
| | `cmn_location` | Read location information
| | `cmn_department` | Read department information
| | `core_company` | Read company attributes

Optionally, if you want to index custom properties from [extended tables](https://docs.servicenow.com/bundle/washingtondc-application-development/page/administer/table-administration/concept/table-extension-and-classes.html) of the *task* table, provide read access to the following tables.

**Feature** | **Read access required tables** | **Description**
--- | :---: | ---
Index custom fields from a specific table | `sys_dictionary` | Crawling custom fields from a specific table like incident, problem, or change_management
Select a custom table from your organization| `sys_db_object` | Find the list of extended task tables, including custom tables

You can [create and assign a role](https://docs.servicenow.com/bundle/washingtondc-platform-administration/page/administer/users-and-groups/task/t_AssignARoleToAUser.html) for the service account you use to connect with Microsoft Search and Microsoft 365 Copilot, and assign read access to the role.

Also, you can assign the following roles to the service account so that ticket items get indexed without any blocking ACL issues. Assigning these roles is optional.

- `itil`
- `user_admin`

For information about how to set read access to table records, see [Securing Table Records](https://developer.servicenow.com/dev.do#!/learn/learning-plans/sandiego/new_to_servicenow/app_store_learnv2_securingapps_sandiego_securing_table_records). For information about how to create a user, assign a role, and grant read permissions on all the applicable table records, see [Grant table access to an account in ServiceNow](granting-table-access-servicenow-tickets.md).

When you assign read access to `sys_db_object`, create two access control lists (ACLs): one for row access and one for field access.

If the service account doesn’t have the required permissions—or if row or field-level permissions are restricted—specific items are excluded from indexing on the Microsoft side.

> [!NOTE]
> Don't explicitly apply snc_read_only to the service account. This role denies any write action to any table the user has access to. The account needs to write token and other authentication-related information into some tables. Because tokens are refreshed on a regular basis, this account can't be made read-only after initial authentication. The service account needs write access to the `oauth_credential` table for authentication.

### Identify item count for ingestion

The following default filter is applied during indexing. If you need to make changes, edit the query string during connector setup. For more information, see Customize query string.

`Active=true^sys_created_on>javascript:gs.beginningOfLast6Months()`

To verify the item count expected for ingestion:

1. Go to the following URL: `https://<instance-name>.service-now.com/api/now/table/incident?sysparm_fields=sys_id&active=true^sys_created_on>javascript:gs.beginningOfLast6Months()`.

    > [!NOTE]
    > If you edit the default query string for indexing selected articles, use the corresponding URL to reflect those query conditions.

1. Open Developer Tools in the same window and type the following code in the console window:

    ```dotnetcli
        fetch('<<same URL as in 1>>')
        .then(res => res.json())
        .then(data => console.log("Count of sys_ids:", data.result.length))
        .catch(err => console.error(err));
    ```

1. Note the item count.

When the connector is deployed and item sync is completed, you can check the indexed item count against this expected count to verify that all articles are indexed. For more information, see [View connection statistics](view-details.md#view-connection-statistics).

### Add Microsoft 365 IP address to the allowlist

If any network configurations—such as firewall or proxy settings—block access to ServiceNow, make sure to add the IP addresses listed in [IP firewall rules](deployment-overview.md#ip-firewall-rules) to the allowlist.

For information about ServiceNow-specific controls, see [IP Address Access Control](https://www.servicenow.com/docs/bundle/washingtondc-platform-security/page/administer/login/task/t_AccessControl.html).

### Resolve connector setup issues with ServiceNow SSO configuration

If your ServiceNow instance is configured with single sign-on (SSO), you might encounter the following issues during connector setup:

- During the OAuth process, a **Logout successfully** window might appear without prompting for ServiceNow credentials.
- Microsoft 365 admin credentials might be used to authorize the ServiceNow connection instead of the intended service account.

By default, ServiceNow attempts to connect using Microsoft 365 admin credentials through SSO from a browser sign in. This behavior can cause the connection to fail and result in the **Logout successfully** message.

To resolve these issues:

1. Open a private browser window and sign in using the ServiceNow service account credentials.
2. In a new tab, sign in to the Microsoft 365 admin center using Microsoft 365 admin credentials.

    > [!NOTE]
    > The initial sign in might default to ServiceNow SSO. If that happens, switch to the correct credentials.

3. Retry the OAuth configuration. You should now see a window prompting you to authorize the connection using the service account credentials.

### Review default table and schema configurations

Review the default schema and table selections for the connector. By default, the `incident` table is selected. You can add other child tables of `task` as needed.

## Next step

> [!div class="nextstepaction"]
> [Deploy the ServiceNow Tickets connector](servicenow-tickets-deployment.md)
