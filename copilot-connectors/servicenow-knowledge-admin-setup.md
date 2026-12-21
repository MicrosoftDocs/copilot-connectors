---
title: "Set up the ServiceNow service for ServiceNow Knowledge connector ingestion"
ms.author: jasonjoh
author: jasonjoh
manager: calvind
ms.reviewer: mayanksethi
audience: Admin
ms.audience: Admin
ms.topic: concept-article
ms.date: 10/09/2026
ms.localizationpriority: Medium
description: "Get the steps that the ServiceNow admin needs to complete for your organization to configure the ServiceNow Knowledge Copilot connector."
---

# Set up the ServiceNow service for ServiceNow Knowledge connector ingestion

The ServiceNow Knowledge Microsoft 365 Copilot connector enables organizations to index ServiceNow knowledge-base articles into Microsoft 365 Copilot and search experiences. This article provides information about the configuration steps that ServiceNow admins must complete before your organization deploys the [ServiceNow Knowledge connector](servicenow-knowledge-overview.md).

For information about how to deploy the connector, see [Deploy the ServiceNow Knowledge connector](servicenow-knowledge-deployment.md).

## Setup checklist

Start with the [environment checklist](#configure-the-environment), including the check for advanced script-based user criteria. Choose your authentication method in step 1, then follow the steps for your user criteria flow.

### Step 1: Prepare authentication

| Authentication method | How to prepare | ServiceNow User ID for table access | Simple flow | Advanced flow |
| --- | --- | --- | --- | --- |
| Federated Auth (recommended) | [Get the tenant ID and service principal object ID](servicenow-knowledge-deployment.md#federated-auth-federated-identity-credentials). With those IDs, configure the OIDC provider and integration user by script (`federated_auth_setup.js`) or manually. | The object ID of the Microsoft connector's service principal in your tenant. | 1 → [2](#step-2-grant-table-access) → [5](#step-5-create-the-connection) | 1 → [2](#step-2-grant-table-access) → [3](#step-3-create-the-user-criteria-api) → [4](#step-4-add-incremental-identity-sync) (optional) → [5](#step-5-create-the-connection) |
| Microsoft Entra ID OpenID Connect | [Register your own app, configure the ServiceNow OIDC provider, and create the integration user](servicenow-knowledge-deployment.md#microsoft-entra-id-openid-connect) manually. | The object ID of **your app's service principal**, not its application (client) ID. | 1 → [2](#step-2-grant-table-access) → [5](#step-5-create-the-connection) | 1 → [2](#step-2-grant-table-access) → [3](#step-3-create-the-user-criteria-api) → [4](#step-4-add-incremental-identity-sync) (optional) → [5](#step-5-create-the-connection) |
| OAuth 2.0 | [Create the OAuth endpoint](servicenow-knowledge-deployment.md#oauth-20) manually. Keep its client ID and secret for deployment. Choose the ServiceNow account that will authorize crawling. | The User ID of the ServiceNow account that will authorize crawling, not the OAuth client ID. | 1 → [2](#step-2-grant-table-access) → [5](#step-5-create-the-connection) | 1 → [2](#step-2-grant-table-access) → [3](#step-3-create-the-user-criteria-api) → [4](#step-4-add-incremental-identity-sync) (optional) → [5](#step-5-create-the-connection) |
| Basic authentication | Identify the ServiceNow account whose username and password you'll enter during deployment. | The User ID of that account (for example, `microsoft.copilot`). | 1 → [2](#step-2-grant-table-access) → [5](#step-5-create-the-connection) | 1 → [2](#step-2-grant-table-access) → [3](#step-3-create-the-user-criteria-api) → [4](#step-4-add-incremental-identity-sync) (optional) → [5](#step-5-create-the-connection) |

If authentication is already configured, reuse that identity for table access. For Basic or OAuth, if you need a new service account, choose its User ID now and create it in step 2.

### Configure the environment

| Checklist item | Role |
|------|------|
| [Identify the instance URL](#identify-the-servicenow-instance-url) | ServiceNow admin |
| [Identify the portal configuration](#identify-the-servicenow-portal-configuration) | ServiceNow admin |
| [Define attribute mapping](#define-servicenow-attribute-mapping) | ServiceNow admin |
| [Check for advanced scripts and hierarchical permissions](#check-for-advanced-scripts-and-hierarchical-permissions-in-servicenow) | ServiceNow admin |

### Set up prerequisites

The ServiceNow admin completes steps 2 through 4 as applicable. When a step offers two options, use one option, not both. The Microsoft 365 admin completes [step 5: Create the connection](#step-5-create-the-connection).

Before you choose a script or the manual procedure for step 2, identify the [tables required for your configuration](#create-service-account-and-set-up-permissions-to-index-items). If you have knowledge bases in the **Human Resources: Core** (`sn_hr_core`) application scope, also check which [HR Service Delivery role](#additional-roles-for-hr-service-delivery-hrsd-content) to assign to the connector user.

#### Step 2: Grant table access

Use the ServiceNow user ID from step 1. Choose one option:

- **Option A: Script.** Run [row_level_acl_setup.js](servicenow-knowledge-setup-scripts.md#create-service-account-and-grant-row-level-access) with that `USER_ID`.
- **Option B: Manual.** [Grant table access](granting-table-access-servicenow-knowledge.md) to the same user.

[Query the target table as the connector user](servicenow-knowledge-setup-scripts.md#verify-row-level-access). This check only verifies that table. For Basic or OAuth, confirm that the account has the `knowledge` role and use the [Copilot Connector Checker Tool](#verify-service-account-permissions) to check permissions across the required tables. Keep the crawl role name for any later scripts.

If rows are returned but expected field values are missing, confirm which tables restrict field access for the connector user. For those tables only, use [field_level_acl_setup.js](servicenow-knowledge-setup-scripts.md#grant-field-level-access-if-needed) with a dry run first, or [grant field access manually](granting-table-access-servicenow-knowledge.md#grant-field-level-access). Verify that users without the crawl role retain the access they need.

For **Simple**, continue to the [checks before step 5](#before-you-create-the-connection). For **Advanced**, continue to step 3.

#### Step 3: Create the user criteria API

For the **Advanced** flow only, choose one option:

- **Option A: Script.** Run [scripted_rest_api_setup.js](servicenow-knowledge-setup-scripts.md#set-up-rest-api-for-advanced-flow).
- **Option B: Manual.** [Create the API in ServiceNow](#set-up-rest-api).

Open **Scripted REST APIs** > **Microsoft Copilot** and confirm that `GetAllUserCriteriaV2` uses `POST /user_criteria_v2`. Record the API namespace for the Microsoft 365 admin to enter in step 5. If you don't need incremental identity sync, skip step 4 and [complete the predeployment checks](#before-you-create-the-connection).

#### Step 4: Add incremental identity sync

This step is optional and applies only to the **Advanced** flow. On the API from step 3, choose one option:

- **Option A: Script.** Run [incremental_identity_sync_setup.js](servicenow-knowledge-setup-scripts.md#set-up-incremental-identity-sync).
- **Option B: Manual.** [Configure the resource and auditing](#set-up-rest-api-for-incremental-identity-sync).

Verify that the API has a `GET /user_changes` resource and that test changes and deletions appear in the audit tables.

### Before you create the connection

Complete the following prerequisites that apply to your instance:

| Checklist item | Role |
|------|------|
| [Identify item count for ingestion](#identify-item-count-for-ingestion) | ServiceNow admin |
| [Set up hierarchical permissions](#set-up-hierarchical-permissions) | ServiceNow admin |
| [Add Microsoft 365 IP address to allowlist](#add-microsoft-365-ip-address-to-the-allowlist) | ServiceNow admin/Network admin |
| [Resolve issues with SSO configuration](#resolve-connector-setup-issues-with-servicenow-sso-configuration) | ServiceNow admin |

### Step 5: Create the connection

Confirm that the [predeployment checks that apply to your instance](#before-you-create-the-connection) are complete. Then [deploy the connector in the Microsoft 365 admin center](servicenow-knowledge-deployment.md#deploy-the-connector) by using the instance URL, the authentication method from step 1, and the selected user criteria flow. For Federated Auth, select **Federated Auth** and provide your ServiceNow instance URL. For Advanced, enter the API namespace from step 3.

Before you select **Create**, use **Preview data** to check the returned knowledge articles and their fields. The preview doesn't verify access to every required table.

## Configure the ServiceNow environment

The following sections describe how to configure the ServiceNow environment to enable and optimize the connection.

### Identify the ServiceNow instance URL

The ServiceNow instance URL generally has the following format:

`https://<your-organization-name>.service-now.com`

To verify the URL for your ServiceNow instance, check the ServiceNow admin dashboard or the sign in URL used by your organization.

If you have a custom URL:

- In your ServiceNow instance, go to **All** > **Custom URL** > **Custom URLs**.

### Identify the ServiceNow portal configuration

By default, when users select links generated by Copilot for ServiceNow content, the URLs follow the standard format:

`https://<your-organization-name>.service-now.com/kb_view.do?sys_kb_id=bf1ab5ee47c31e90af178339736d`

If your organization uses a different URL, you can customize the URL when you deploy the connector. For more information, see [Customize values for certain schema properties](deployment-overview.md#customize-values-for-certain-schema-properties).

### Define ServiceNow attribute mapping

By default, Microsoft Entra ID maps identities from your data source by checking whether the email ID of ServiceNow users matches the user principal name (UPN) or **Mail** attribute in Microsoft Entra ID.

If this default mapping doesn't meet your organization's needs, you can define a custom mapping formula. For more information, see [Map your non-Entra ID identities](map-non-entra-id.md).


### Check for advanced scripts and hierarchical permissions in ServiceNow

Determine whether knowledge articles in your ServiceNow environment have the following settings:

- Advanced scripts enabled in **User Criteria**
- Hierarchical permissions configured


These settings can affect indexing behavior and access control when content surfaces in Microsoft 365 experiences like Copilot.


To check whether any **User Criteria** has advanced scripts enabled, run the following API call:


`<ServiceNowURL>/api/now/table/user_criteria?advanced=true&sysparm_limit=1`

If your instance uses advanced script-based user criteria, select **Advanced flow** when you deploy the connector. For more information, see [Choose flow based on user criteria](servicenow-knowledge-deployment.md#choose-flow-based-on-user-criteria).

#### What are hierarchical permissions?

ServiceNow Knowledge supports setting permissions at both the knowledge base (parent) level and the individual article (child) level. The system evaluates these permissions together to determine whether a user has access to an article. This model is referred to as hierarchical permissions.


The ServiceNow Knowledge connector supports hierarchical permissions. This feature isn't available in government or sovereign clouds or dedicated forests in multitenant environments. For more information, see [Set up hierarchical permissions](#set-up-hierarchical-permissions).


## Set up connector prerequisites

The following sections describe the prerequisite steps to complete before deploying the ServiceNow connector.

> [!TIP]
> You can automate the prerequisite setup steps by using background scripts instead of the manual steps described in this article. For more information, see [Set up prerequisites using background scripts](servicenow-knowledge-setup-scripts.md).

### Create service account and set up permissions to index items

To connect to ServiceNow and allow the ServiceNow Knowledge connector to update items regularly, you need a service account with read access to specific ServiceNow table records. The following table lists the required table records.

| Feature | Read access required tables | Description |
| ------- | --------------------------- | ----------- |
|   Index knowledge articles available to _Everyone_ | kb_knowledge | For crawling knowledge articles |
|   Index extended table properties | sys_db_object | Read extended table details for templates |
|  | sys_dictionary | Read extended table properties and crawl templates |
|  | sys_properties | Read system configuration properties to correctly evaluate article permissions (required for both Simple and Advanced flows) |
|  | sys_attachment | For crawling attachments to knowledge articles |
|  | kb_feedback | For crawling comments on knowledge articles |
|   Index and support user criteria permissions | kb_uc_can_read_mtom | Who can read this knowledge base |
|  | kb_uc_can_contribute_mtom | Who can contribute to this knowledge base |
|  | kb_uc_cannot_read_mtom | Who can't read this knowledge base |
|  | kb_uc_cannot_contribute_mtom | Who can't contribute to this knowledge base |
|  | sys_user | Read user table |
|  | sys_user_has_role | Read role information of users |
|  | sys_user_grmember** | Read group membership of users |
|  | user_criteria | Read user criteria permissions |
|  | kb_knowledge_base | Read knowledge base information |
|  | sys_user_group | Read user group segments |
|  | sys_user_role | Read user roles |
|  | cmn_location** | Read location information |
|  | cmn_department** | Read department information |
|  | core_company** | Read company attributes |
|   Index knowledge blocks | kb_knowledge_block | Read knowledge block records, including their content, user criteria, and metadata |
|  | m2m_kb_knowledge_to_block | Read the many-to-many mapping that links knowledge articles to their embedded blocks |
|   Support incremental identity sync (Advanced flow) | sys_audit | Detect identity-relevant changes to users and user criteria since the last crawl |
|  | sys_audit_delete | Detect deleted users, removed role and group memberships, and deleted user criteria |

\** Access to these tables is only required when you choose the simple flow. If you choose advanced flow for reading user criteria, you don't need access to these tables.

You can create and assign a role for the service account you use to connect with Microsoft Search. For more information, see [Assign a role to a user](https://www.servicenow.com/docs/bundle/xanadu-platform-administration/page/administer/users-and-groups/task/t_AssignARoleToAUser.html). You can assign read access to the tables to the role you create.

You can also assign the following roles to the service account to ensure that knowledge articles get indexed without any blocking ACL issues. Assigning these roles is optional.

- `knowledge_admin`
- `user_criteria_admin`
- `user_admin`

For information about how to create a user, assign a role, and grant read permissions on all the applicable table records, see [Grant table access to a user in ServiceNow](granting-table-access-servicenow-knowledge.md).

If the service account doesn't have the required permissions—or if row or field-level permissions are restricted—specific items are excluded from indexing on the Microsoft side.

> [!NOTE]
> Don't explicitly apply `snc_read_only` to the service account. This role denies any write action to any table the user has access to. The account needs to write token and other authentication-related information into some tables. Because tokens are refreshed on a regular basis, this account can't be made read-only after initial authentication. The service account needs write access to the `oauth_credential` table for authentication.

> [!IMPORTANT]
> - The `sys_properties` table is required for both Simple and Advanced flows. The connector reads `glide.knowman.apply_article_read_criteria` and `glide.knowman.block_access_with_no_user_criteria` from this table. If the service account can't read these properties, the connector silently defaults to the most restrictive settings (`true` for both), which blocks articles without explicit user criteria from appearing in search results. No error is shown in the admin center when this happens.
> - If the service account doesn't have access to the full User Criteria table, inconsistent behavior related to user permissions can occur, including unintended content oversharing. This issue is particularly relevant for knowledge bases in non-global application scopes such as HR Service Delivery (`sn_hr_core`). For more information, see [Additional roles for HR Service Delivery (HRSD) content](#additional-roles-for-hr-service-delivery-hrsd-content).

#### Additional roles for HR Service Delivery (HRSD) content

If your ServiceNow instance uses the HR Service Delivery module with knowledge bases in the **Human Resources: Core** (`sn_hr_core`) application scope, assign one of the following roles to the service account.

| Role | Description |
|------|-------------|
| `sn_hr_core.content_reader` | Satisfies the HR Core-scoped ACL on the `user_criteria` table. This is the minimum-privilege option. |
| `sn_hr_core.admin` | Provides scope-level admin access to all data within the HR Core application scope, including user criteria. This is a broader option that avoids the need to configure individual ACLs for HR-scoped tables. |

These roles are independent — `sn_hr_core.admin` doesn't contain `sn_hr_core.content_reader` in the default ServiceNow role hierarchy. They grant access through different mechanisms: `sn_hr_core.content_reader` satisfies a specific ACL, while `sn_hr_core.admin` provides implicit scope-level access. Assign one or the other based on your organization's least-privilege requirements.

> [!WARNING]
> Without one of these roles, the service account can query the `user_criteria` table through the global-scope ACL but HR-scoped user criteria rows are silently filtered out. The connector receives empty results rather than an error, and might treat HR knowledge articles as accessible to all users. This condition can result in unintended exposure of sensitive HR content—such as compensation policies, benefits information, or disciplinary procedures—in Copilot and Microsoft Search results.


### Verify service account permissions

For Basic or OAuth authentication, use the **Copilot Connector Checker Tool** to confirm that all required permissions for ServiceNow Knowledge are configured correctly:


1. Open the [Copilot Connector Checker Tool](https://testconnectivity.microsoft.com/tests/CopilotServiceNowGraphConnectors/input).
1. Choose the authentication type in the **Authentication Type** field: Basic or OAuth (recommended).
1. Complete the fields and choose **Perform Test**.
1. The tool automatically validates connectivity, verifies credentials, checks table-level permissions, provides a summary of results, and recommends next steps as needed.

If you have feedback about the tool, choose the **Feedback** link at the bottom of the page.

### Identify item count for ingestion

The indexing process applies the following default filter. To change this filter, edit the query string during connector setup. For more information, see [Customize query string](servicenow-knowledge-deployment.md#query-string).


`active=true^workflow_state=published`

To verify the item count expected for ingestion:

1. Go to the following URL: `https://<instance-name>.service-now.com/api/now/table/kb_knowledge?sysparm_fields=sys_id&workflow_state=published`. This URL opens a list of `sys_ids`.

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

When you set up the connector and complete item sync, you can check the indexed item count against this expected count to verify that all articles are indexed. For more information, see [View connection statistics](view-details.md#view-connection-statistics).


### Set up REST API

To enable the connector to fetch advanced user criteria, create the `GetAllUserCriteriaV2` resource on the **Microsoft Copilot** scripted REST API. This resource evaluates each user against only the user criteria applied to knowledge articles—the set that the connector sends in the request—and lets the connector evaluate multiple users in a single request.

> [!NOTE]
> The older `GetAllUserCriteria` resource and its script are deprecated. Use the `GetAllUserCriteriaV2` resource and the new script in this section. The new version evaluates only the user criteria sent by the connector instead of all active user criteria, and it supports multiple users in one request. These changes reduce unnecessary processing and improve identity sync efficiency.

> [!TIP]
> You can automate this setup by using a background script. For more information, see [Set up REST API for advanced flow](servicenow-knowledge-setup-scripts.md#set-up-rest-api-for-advanced-flow).

- Elevate your role in ServiceNow to `security_admin`.

Create access control:

1. In ServiceNow, go to **All > System Security > Access Control (ACL)**.
1. Choose **New** to create a new ACL.
1. Set the following values:

   - **Type**: `REST_Endpoint`
   - **Operation**: `Execute`
   - **Name**: `Microsoft Copilot`
   - **Role**: `admin` *(or the same role assigned to the crawling account)*
1. Choose **Submit**.

Create the scripted REST API:

1. Go to **All > System Web Services > Scripted Web Services > Scripted REST APIs**.
1. Choose **New**.
1. Enter the following information:

   - **Name**: `Microsoft Copilot`
   - **API ID**: `microsoft_copilot`
1. Choose **Submit**.
1. From the **Scripted REST API** list page, choose **Microsoft Copilot**.
1. Set **Default ACLs** to **Microsoft Copilot**. To avoid any problems with authorization, also add the **Scripted REST External Default** ACL.

Add the resource to the API:

1. Go to **All > System Web Services > Scripted Web Services > Scripted REST APIs**, and then open **Microsoft Copilot**.
1. On the **Resources** tab, choose **New**.
1. Enter the following information:

   - **Name**: `GetAllUserCriteriaV2`
   - **HTTP method**: `POST`
   - **Relative Path**: `/user_criteria_v2`
   - **Script**: Paste the following code:

    ```js
    (function execute(/*RESTAPIRequest*/ request, /*RESTAPIResponse*/ response) {
        try {
            var requestBody = request.body.data;
            var users = requestBody.users || [];
            var userCriterias = requestBody.user_criteria || [];

            if (users.length === 0) {
                response.setStatus(400);
                return {
                    error: "At least one user sys_id is required."
                };
            }

            if (userCriterias.length === 0) {
                response.setStatus(400);
                return {
                    error: "At least one user_criteria sys_id is required."
                };
            }
            var result = [];
            for (var i = 0; i < users.length; i++) {
                var userSysId = String(users[i]);
                try {
                    var matchingCriteriaIds =
                        sn_uc.UserCriteriaLoader.getMatchingCriteria(
                            userSysId,
                            userCriterias
                        );
                    result.push({
                        user: userSysId,
                        user_criteria: matchingCriteriaIds
                    });
                } catch (userError) {
                    result.push({
                        user: userSysId,
                        error: userError.message
                    });
                    gs.error(
                        "Error evaluating user criteria for user " +
                        userSysId + ": " +
                        userError.message
                    );
                }
            }
            return result;
        } catch (e) {
            gs.error(
                "UserCriteriaLoader API Error: " +
                e.message
            );
            response.setStatus(500);
            return {
                error_message: "Error processing request",
                error_details: e.message
            };
        }

    })(request, response);
    ```

1. Make sure both of the following options are checked:

   - **Requires authentication**
   - **Requires ACL authorization**
1. Make sure that **ACLs** is set to **Microsoft Copilot**. To avoid any problems with authorization, also add the **Scripted REST External Default** ACL.
1. Choose **Submit**.

To verify the setup:

1. Confirm that the following is the **Resource Path**: `/api/<API Namespace>/microsoft_copilot/user_criteria_v2`.

The Microsoft 365 admin enters the **API Namespace** when they [deploy the ServiceNow Knowledge connector](servicenow-knowledge-deployment.md). In the following example, the API namespace is `abcdef`:

`POST /api/abcdef/microsoft_copilot/user_criteria_v2`

The connector sends a POST request whose body specifies the users to evaluate (`users`) and the user criteria applied to the articles being indexed (`user_criteria`), both as arrays of sys_ids:

```json
{
    "users": ["<user_sys_id_1>", "<user_sys_id_2>"],
    "user_criteria": ["<user_criteria_sys_id_1>", "<user_criteria_sys_id_2>"]
}
```

### Set up REST API for incremental identity sync

Incremental identity sync keeps identity changes—new or removed users, role assignments, group memberships, and user criteria definitions—up to date between full crawls. It applies only to **Advanced flow** connections and requires ServiceNow auditing so that the connector can detect changes.

Add a second resource named `user_changes` to the same **Microsoft Copilot** scripted REST API that you created in [Set up REST API](#set-up-rest-api). You don't create a new scripted REST API or a new API namespace—the connector uses the same API namespace that you already configured for the Advanced flow.

Add the resource to the API:

1. Go to **All > System Web Services > Scripted Web Services > Scripted REST APIs**, and then open **Microsoft Copilot**.
1. On the **Resources** tab, choose **New**.
1. Enter the following information:

   - **Name**: `user_changes`
   - **HTTP method**: `GET`
   - **Relative Path**: `/user_changes`
   - **Script**: Paste the following code:

    ```js
    /**
     * ServiceNow Scripted REST API Resource: user_changes
     *
     * Detects identity-relevant changes on a ServiceNow instance since a given
     * timestamp. Used by the Microsoft Graph Connector for ServiceNow to perform
     * incremental identity synchronization.
     *
     * Prerequisites:
     *   - The Audit plugin (com.glide.audit) must be active.
     *   - Auditing must be enabled on the following sys_user fields:
     *       department, company, location, active
     *   - Auditing must be enabled on the 'user' field of:
     *       sys_user_has_role, sys_user_grmember
     *   - Auditing must be enabled on user_criteria fields:
     *       role, group, company, department, location, script, active, match_all
     *   - Delete auditing must be enabled on tables:
     *       sys_user, sys_user_has_role, sys_user_grmember, user_criteria
     *
     * Deployment:
     *   1. Create a Scripted REST API (e.g. "Graph Connector Identity Sync")
     *   2. Add this as a resource with:
     *        Name: user_changes
     *        HTTP Method: GET
     *        Relative path: /user_changes
     *
     * Query Parameters:
     *   since      (required) - ISO 8601 or ServiceNow datetime. Lower-bound timestamp.
     *   checkpoint (optional) - Which detection source to query. Values:
     *       all                        - Run all detection methods (default)
     *       sys_user_fields            - Identity field changes via sys_audit
     *       sys_user_has_role          - Role assignment additions/modifications
     *       sys_user_has_role_deleted  - Deleted role assignments (via sys_audit_delete)
     *       sys_user_grmember          - Group membership additions/modifications
     *       sys_user_grmember_deleted  - Deleted group memberships (via sys_audit_delete)
     *       sys_user_deactivated       - Deactivated users (treated as deleted)
     *       sys_audit_delete_user      - Hard-deleted users
     *       user_criteria              - Changes to user_criteria definitions
     *
     * Response (on the wire):
     *   ServiceNow wraps whatever is passed to response.setBody() in a "result" envelope.
     *   The connector requires that envelope to be a JSON array and deserializes result[0]
     *   into its ChangesResponse model, so the body is set to a single-element array:
     *
     *   {
     *     "result": [
     *       {
     *         "changes": [
     *           { "id": "<sys_id>", "type": "user"|"user_criteria", "action": "added"|"modified"|"deleted", "timestamp": "..." }
     *         ],
     *         "totalCount": N,
     *         "checkpoint": "<checkpoint_value_used>",
     *         "since": "<since_value_used>"
     *       }
     *     ]
     *   }
     */
    (function process(/*RESTAPIRequest*/ request, /*RESTAPIResponse*/ response) {

        var since = String(request.queryParams.since).trim();
        var checkpoint = request.queryParams.checkpoint
            ? String(request.queryParams.checkpoint)
            : 'all';

        // Validate required parameter
        if (!since || since === 'undefined' || since === 'null') {
            response.setStatus(400);
            response.setBody({ error: 'Missing required query parameter: since' });
            return;
        }

        // Map<key, {id, type, action, timestamp}>  key = type + ':' + id for dedup
        var changesMap = {};

        function addChange(id, type, action, timestamp) {
            if (!id) {
                return;
            }
            var key = type + ':' + id;
            if (!changesMap[key]) {
                changesMap[key] = { id: id, type: type, action: action, timestamp: timestamp };
            } else {
                // Priority: deleted > added > modified
                var existing = changesMap[key];
                if (action === 'deleted') {
                    existing.action = 'deleted';
                } else if (action === 'added' && existing.action !== 'deleted') {
                    existing.action = 'added';
                }
                // Keep latest timestamp
                if (timestamp > existing.timestamp) {
                    existing.timestamp = timestamp;
                }
            }
        }

        // =======================================================================
        // Checkpoint: sys_user_fields
        // Queries sys_audit for identity-relevant field changes on sys_user.
        // Requires auditing enabled on: department, company, location, active
        // =======================================================================
        if (checkpoint === 'all' || checkpoint === 'sys_user_fields') {
            var identityFields = 'active,department,company,location';

            var auditGr = new GlideRecord('sys_audit');
            auditGr.addQuery('tablename', 'sys_user');
            auditGr.addQuery('sys_created_on', '>=', since);
            auditGr.addQuery('fieldname', 'IN', identityFields);
            auditGr.orderBy('sys_created_on');
            auditGr.query();

            while (auditGr.next()) {
                var docId = auditGr.getValue('documentkey');
                var auditTs = auditGr.getValue('sys_created_on');
                var auditType = auditGr.getValue('type');
                var action = (auditType === 'INSERT') ? 'added' : 'modified';
                addChange(docId, 'user', action, auditTs);
            }
        }

        // =======================================================================
        // Checkpoint: sys_user_has_role
        // Direct table query for role assignment additions/modifications.
        // =======================================================================
        if (checkpoint === 'all' || checkpoint === 'sys_user_has_role') {
            var roleGr = new GlideRecord('sys_user_has_role');
            roleGr.addQuery('sys_updated_on', '>=', since);
            roleGr.query();

            while (roleGr.next()) {
                var roleUserId = roleGr.getValue('user');
                var roleTs = roleGr.getValue('sys_updated_on');
                addChange(roleUserId, 'user', 'modified', roleTs);
            }
        }

        // =======================================================================
        // Checkpoint: sys_user_has_role_deleted
        // Detects deleted role assignments via sys_audit_delete, then resolves
        // the affected user by looking up the sys_audit INSERT record for the
        // deleted M2M record's 'user' field.
        // =======================================================================
        if (checkpoint === 'all' || checkpoint === 'sys_user_has_role_deleted') {
            var deletedRoleKeys = [];
            var deletedRoleTimestamps = {};

            var delRoleGr = new GlideRecord('sys_audit_delete');
            delRoleGr.addQuery('tablename', 'sys_user_has_role');
            delRoleGr.addQuery('sys_created_on', '>=', since);
            delRoleGr.query();

            while (delRoleGr.next()) {
                var delRoleDocKey = delRoleGr.getValue('documentkey');
                var delRoleTs = delRoleGr.getValue('sys_created_on');
                deletedRoleKeys.push(delRoleDocKey);
                deletedRoleTimestamps[delRoleDocKey] = delRoleTs;
            }

            // Resolve which user each deleted role assignment belonged to
            if (deletedRoleKeys.length > 0) {
                var roleAuditGr = new GlideRecord('sys_audit');
                roleAuditGr.addQuery('tablename', 'sys_user_has_role');
                roleAuditGr.addQuery('documentkey', 'IN', deletedRoleKeys.join(','));
                roleAuditGr.addQuery('fieldname', 'user');
                roleAuditGr.addQuery('type', 'INSERT');
                roleAuditGr.query();

                while (roleAuditGr.next()) {
                    var roleDocKey = roleAuditGr.getValue('documentkey');
                    var roleUserVal = roleAuditGr.getValue('newvalue');
                    if (roleUserVal && deletedRoleTimestamps[roleDocKey]) {
                        addChange(roleUserVal, 'user', 'modified', deletedRoleTimestamps[roleDocKey]);
                    }
                }
            }
        }

        // =======================================================================
        // Checkpoint: sys_user_grmember
        // Direct table query for group membership additions/modifications.
        // =======================================================================
        if (checkpoint === 'all' || checkpoint === 'sys_user_grmember') {
            var groupGr = new GlideRecord('sys_user_grmember');
            groupGr.addQuery('sys_updated_on', '>=', since);
            groupGr.query();

            while (groupGr.next()) {
                var groupUserId = groupGr.getValue('user');
                var groupTs = groupGr.getValue('sys_updated_on');
                addChange(groupUserId, 'user', 'modified', groupTs);
            }
        }

        // =======================================================================
        // Checkpoint: sys_user_grmember_deleted
        // Detects deleted group memberships via sys_audit_delete, then resolves
        // the affected user by looking up the sys_audit INSERT record for the
        // deleted M2M record's 'user' field.
        // =======================================================================
        if (checkpoint === 'all' || checkpoint === 'sys_user_grmember_deleted') {
            var deletedGrpKeys = [];
            var deletedGrpTimestamps = {};

            var delGrpGr = new GlideRecord('sys_audit_delete');
            delGrpGr.addQuery('tablename', 'sys_user_grmember');
            delGrpGr.addQuery('sys_created_on', '>=', since);
            delGrpGr.query();

            while (delGrpGr.next()) {
                var delGrpDocKey = delGrpGr.getValue('documentkey');
                var delGrpTs = delGrpGr.getValue('sys_created_on');
                deletedGrpKeys.push(delGrpDocKey);
                deletedGrpTimestamps[delGrpDocKey] = delGrpTs;
            }

            // Resolve which user each deleted group membership belonged to
            if (deletedGrpKeys.length > 0) {
                var grpAuditGr = new GlideRecord('sys_audit');
                grpAuditGr.addQuery('tablename', 'sys_user_grmember');
                grpAuditGr.addQuery('documentkey', 'IN', deletedGrpKeys.join(','));
                grpAuditGr.addQuery('fieldname', 'user');
                grpAuditGr.addQuery('type', 'INSERT');
                grpAuditGr.query();

                while (grpAuditGr.next()) {
                    var grpDocKey = grpAuditGr.getValue('documentkey');
                    var grpUserVal = grpAuditGr.getValue('newvalue');
                    if (grpUserVal && deletedGrpTimestamps[grpDocKey]) {
                        addChange(grpUserVal, 'user', 'modified', deletedGrpTimestamps[grpDocKey]);
                    }
                }
            }
        }

        // =======================================================================
        // Checkpoint: sys_user_deactivated
        // Detects recently deactivated users. Treated as deleted since the user
        // should be removed from the identity set.
        // =======================================================================
        if (checkpoint === 'all' || checkpoint === 'sys_user_deactivated') {
            var deactivatedGr = new GlideRecord('sys_user');
            deactivatedGr.addQuery('active', false);
            deactivatedGr.addQuery('sys_updated_on', '>=', since);
            deactivatedGr.query();

            while (deactivatedGr.next()) {
                var deactivatedId = deactivatedGr.getUniqueValue();
                var deactivateTs = deactivatedGr.getValue('sys_updated_on');
                addChange(deactivatedId, 'user', 'deleted', deactivateTs);
            }
        }

        // =======================================================================
        // Checkpoint: sys_audit_delete_user
        // Detects hard-deleted users via sys_audit_delete.
        // =======================================================================
        if (checkpoint === 'all' || checkpoint === 'sys_audit_delete_user') {
            var deleteGr = new GlideRecord('sys_audit_delete');
            deleteGr.addQuery('tablename', 'sys_user');
            deleteGr.addQuery('sys_created_on', '>=', since);
            deleteGr.query();

            while (deleteGr.next()) {
                var deletedDocId = deleteGr.getValue('documentkey');
                var deleteTimestamp = deleteGr.getValue('sys_created_on');
                addChange(deletedDocId, 'user', 'deleted', deleteTimestamp);
            }
        }

        // =======================================================================
        // Checkpoint: user_criteria
        // Detects changes to user_criteria definitions via sys_audit.
        // When a user_criteria changes, all users evaluated against that criteria
        // may have different access - the connector must re-evaluate.
        //
        // Monitored fields: role, group, company, department, location,
        //                   script, active, match_all
        // =======================================================================
        if (checkpoint === 'all' || checkpoint === 'user_criteria') {
            var ucFields = 'role,group,company,department,location,script,active,match_all';

            var ucAuditGr = new GlideRecord('sys_audit');
            ucAuditGr.addQuery('tablename', 'user_criteria');
            ucAuditGr.addQuery('sys_created_on', '>=', since);
            ucAuditGr.addQuery('fieldname', 'IN', ucFields);
            ucAuditGr.orderBy('sys_created_on');
            ucAuditGr.query();

            while (ucAuditGr.next()) {
                var ucDocId = ucAuditGr.getValue('documentkey');
                var ucTs = ucAuditGr.getValue('sys_created_on');
                var ucType = ucAuditGr.getValue('type');
                var ucAction = (ucType === 'INSERT') ? 'added' : 'modified';
                addChange(ucDocId, 'user_criteria', ucAction, ucTs);
            }

            // Also detect deleted user_criteria via sys_audit_delete
            var ucDeleteGr = new GlideRecord('sys_audit_delete');
            ucDeleteGr.addQuery('tablename', 'user_criteria');
            ucDeleteGr.addQuery('sys_created_on', '>=', since);
            ucDeleteGr.query();

            while (ucDeleteGr.next()) {
                var ucDeletedId = ucDeleteGr.getValue('documentkey');
                var ucDeleteTs = ucDeleteGr.getValue('sys_created_on');
                addChange(ucDeletedId, 'user_criteria', 'deleted', ucDeleteTs);
            }
        }

        // =======================================================================
        // Build and return response
        // =======================================================================
        var keys = Object.keys(changesMap);
        var changes = [];

        for (var i = 0; i < keys.length; i++) {
            changes.push(changesMap[keys[i]]);
        }

        response.setBody([{
            changes: changes,
            totalCount: changes.length,
            checkpoint: checkpoint,
            since: since
        }]);

    })(request, response);
    ```

1. Make sure both of the following options are checked:

   - **Requires authentication**
   - **Requires ACL authorization**
1. Make sure that **ACLs** is set to **Microsoft Copilot**. To avoid any problems with authorization, also add the **Scripted REST External Default** ACL.
1. Choose **Submit**.

To verify the setup, confirm that the **Resource Path** is `/api/<API Namespace>/microsoft_copilot/user_changes`. The connector calls this resource with a required `since` parameter (an ISO 8601 timestamp) and an optional `checkpoint` parameter that selects a single change source. In the following example, the API namespace is `abcdef`:

`GET /api/abcdef/microsoft_copilot/user_changes?since=<ISO8601>&checkpoint=all`

Enable auditing so that the connector can detect changes:

1. Confirm that the **Audit** plugin (`com.glide.audit`) is active.
1. Grant the service account **read** access to `sys_audit` and `sys_audit_delete`. Confirm that it also has read access to `sys_user`, `sys_user_has_role`, `sys_user_grmember`, and `user_criteria`, which the script queries directly.
1. Enable auditing on each table listed in the following table. Enable auditing at the **table level**—turn on the **Audit** attribute on the table's dictionary record. ServiceNow records field changes in `sys_audit` only when the table itself is audited; setting the audit flag on individual fields alone doesn't capture field changes. Table-level auditing also records deletions in `sys_audit_delete`. The **Monitored fields** column lists the fields the connector evaluates for identity changes.

| Table | Monitored fields |
| ----- | -------------- |
| `sys_user` | `department`, `company`, `location`, `active` |
| `sys_user_has_role` | `user` |
| `sys_user_grmember` | `user` |
| `user_criteria` | `role`, `group`, `company`, `department`, `location`, `script`, `active`, `match_all` |

After you enable auditing, validate the setup: make a test change (and a test deletion) to an audited record, confirm that entries appear in `sys_audit` and `sys_audit_delete`, and then call the resource as the service account and confirm an HTTP 200 response.

### Set up hierarchical permissions

Hierarchical permissions allow the ServiceNow Knowledge connector to evaluate user permissions for any ServiceNow knowledge article. The connector evaluates the user criteria applied at the knowledge base (parent) and the knowledge article (child) level according to the rules that ServiceNow uses. For more information about how ServiceNow evaluates article permission, see [Managing access to knowledge bases and knowledge articles](https://www.servicenow.com/docs/bundle/xanadu-servicenow-platform/page/product/knowledge-management/concept/user-access-knowledge.html).

To set up hierarchical permissions, provide read access to the `sys_properties` table to the service account used for connector setup. The connector reads two system properties - `glide.knowman.apply_article_read_criteria` and `glide.knowman.block_access_with_no_user_criteria` - to determine the permission evaluation flow. If the service account can't read these properties, the connector defaults to the most restrictive settings, which can cause articles without explicit user criteria to not appear in search results. For more information, see [Grant table access to a service account in ServiceNow](/microsoft-365/copilot/connectors/granting-table-access-servicenow-knowledge).


If the user and role are already set up, follow the steps in the [Grant row-level access](/microsoft-365/copilot/connectors/granting-table-access-servicenow-knowledge#grant-row-level-access) and [Grant field-level access](/microsoft-365/copilot/connectors/granting-table-access-servicenow-knowledge#grant-field-level-access) sections and add the same role that you assigned to the service account to these new ACLs you create for the `sys_properties` table access.


- Use **\*** in the field name to apply access to all fields for the table.

 Internally, you need read only access to the name and value field for the following properties, which are critical for evaluating hierarchical ACL:

- **glide.knowman.apply_article_read_criteria**
- **glide.knowman.block_access_with_no_user_criteria**

If you don't want to provide access to all the fields in the `sys_properties` table, to restrict the account to have access only to required fields:

1. Create a new ACL and grant access to row-level access to the `sys_properties` table only for the specific properties you want to read. Provide the following values:

    1. Type: record
    1. Application: Global
    1. Active: checked
    1. Decision Type: Allow if
    1. Admin overrides: checked
    1. Operation: read
    1. Name: **System Property \[sys_properties\]**. Keep the adjacent field cell as **--None--**.
    1. Applies To:
        1. Select **Name**, operator **is**, and provide the field name: **glide.knowman.apply_article_read_criteria**.
        1. Select the **OR** operator.
        1. In the second line, select **Name**, operator **is**, and provide the field name: **glide.knowman.block_access_with_no_user_criteria**.
    1. Under **Conditions > Requires Roles**, select the role for which you want to allow this ACL, and create the ACL.

1. Create another new ACL and grant access to the **Name** field for the property. Provide the following values:
    1. Type: record
    1. Application: Global
    1. Active: checked
    1. Decision Type: Allow if
    1. Admin overrides: checked
    1. Operation: read
    1. Name: **System Property \[sys_properties\]**. In the adjacent field, select **Name**.
    1. Applies To:
        1. Select **Name**, operator **is**, and provide the field name: **glide.knowman.apply_article_read_criteria**.
        1. Select the **OR** operator.
        1. In the second line, select **Name**, operator **is**, and provide the field name: **glide.knowman.block_access_with_no_user_criteria**.
    1. Under **Conditions > Requires Roles**, select the role for which you want to allow this ACL, and create the ACL.

1. Create another new ACL and grant access to the **Value** field for the property. Provide the following values:
    1. Type: record
    1. Application: Global
    1. Active: checked
    1. Decision Type: Allow if
    1. Admin overrides: checked
    1. Operation: read
    1. Name: **System Property \[sys_properties\]**. In the adjacent field, select **Value**.
    1. Applies To:
        1. Select **Name**, operator **is**, and provide the field name: **glide.knowman.apply_article_read_criteria**.
        1. Select the **OR** operator.
        1. In the second line, select **Name**, operator **is**, and provide the field name: **glide.knowman.block_access_with_no_user_criteria**.
    1. Under **Conditions > Requires Roles**, select the role for which you want to allow this ACL, and create the ACL.

By creating the three ACLs, you can restrict the service account to only the necessary permissions. With this restriction, the service account can fetch the required details to determine the permission evaluation flow in your ServiceNow instance.


### Add Microsoft 365 IP address to the allowlist

If any network configurations, such as firewall or proxy settings, block access to ServiceNow, add the IP addresses listed in [IP firewall rules](deployment-overview.md#ip-firewall-rules) to the allowlist.


For information about ServiceNow-specific controls, see [IP Address Access Control](https://www.servicenow.com/docs/bundle/washingtondc-platform-security/page/administer/login/task/t_AccessControl.html).

### Resolve connector setup issues with ServiceNow SSO configuration

If you configure your ServiceNow instance with single sign-on (SSO), you might encounter the following issues during connector setup:


- During the OAuth process, a **Logout successfully** window might appear without prompting for ServiceNow credentials.
- Microsoft 365 admin credentials might be used to authorize the ServiceNow connection instead of the intended service account.

By default, ServiceNow attempts to connect by using Microsoft 365 admin credentials through SSO from a browser sign in. This behavior can cause the connection to fail and result in the **Logout successfully** message.


To resolve these issues:

1. Open a private browser window and sign in by using the ServiceNow service account credentials.

1. In a new tab, sign in to the Microsoft 365 admin center by using Microsoft 365 admin credentials.


    > [!NOTE]
    > The initial sign in might default to ServiceNow SSO. If that happens, switch to the correct credentials.

1. Retry the OAuth configuration. You should now see a window prompting you to authorize the connection by using the service account credentials.


## Next step

Provide the Microsoft 365 admin with the instance URL, the authentication details for your selected method, and the user criteria flow. For **Advanced**, also provide the namespace from the **Microsoft Copilot** scripted REST API.

> [!div class="nextstepaction"]
> [Deploy the ServiceNow Knowledge connector](servicenow-knowledge-deployment.md)
