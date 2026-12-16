---
title: "Release history for Microsoft Graph connector agent"
ms.author: harshkum
author: harshkum
manager: Siva
audience: Admin
ms.audience: Admin
ms.topic: article
ms.localizationpriority: medium
description: "Release history of Microsoft Graph connector agent, which is used to index the on-premises data sources using Microsoft-built connectors"
ms.date: 05/21/2026
---

# Release history for Microsoft Graph connector agent

Indexing on-premises data sources requires installing the Microsoft Graph connector agent. The agent securely transfers data between on-premises data and the Microsoft 365 Copilot connector APIs.

For help with installation, see [Install the agent](connector-agent.md#install-the-agent).

To download the latest version of the Microsoft Graph connector agent, see the [Microsoft Graph connector agent download page](https://aka.ms/gca).

## Version 4.0.8.0 (*December 17, 2026*)

* Improved crawl reliability with automatic retries for temporary ingestion errors and faster detection of stalled OAuth token refreshes.
* Improved Confluence On-Premises connector reliability for authentication, permission processing, and identity crawls.
* Fixed an issue where the Errors tab could time out for connections that sync identities.
* Improved accuracy of crawl error reporting for the Jira Data Center and Veeva Vault connectors, and for items that exceed the size limit.
* Improved dynamic site crawling and robots.txt handling during test connection for the Enterprise websites connector.
* Improved reliability of agent installation, registration, and uninstallation, and fixed server CPU usage reporting.
* Security improvements, bug fixes, and reliability improvements.

## Version 4.0.7.0 (*November 17, 2026*)

* Added incremental identity crawling for the Confluence On-Premises connector, enabling more efficient processing of user and group changes between full crawls.
* Improved incremental identity crawl reliability and accuracy. Identity crawls are now scheduled correctly after scheduled and on-demand full crawls, and user and group changes are checked against the data source to prevent outdated group memberships.
* Improved delete detection to prevent indexed content from being removed when a crawl fails because of authentication errors.
* Improved crawl reliability. Incremental crawls resume from the correct point after an agent restart, connections no longer get stuck in an incremental crawl state after a schema update, and pausing a connection pauses all of its active crawls.
* Improved accuracy of crawl error reporting. Stale errors are cleared after successful crawls, and items that can't be processed are reported as item errors instead of being indexed as empty content.
* Improved OAuth token refresh for the Jira Data Center and Confluence On-Premises connectors, reducing failures during crawls, connection edits and preview when tokens expire.
* Improved SharePoint on-premises connector crawl reliability. Document libraries with unsupported custom fields, such as Lookup columns, now crawl successfully (Lookup column values aren't indexed), and items with missing optional metadata are indexed without losing content.
* Fixed an issue where the file share connector skipped files when content parsing returned no properties. These files are now indexed using their file metadata.
* Security improvements, bug fixes, and reliability improvements.

## Version 4.0.6.0 (*November 2, 2026*)

* Updated the Chromium browser version to Chromium 156 (Enterprise websites connector uses to crawl dynamic sites).
* If your organization restricts outbound traffic, allow HTTPS access to `storage.googleapis.com`. The agent downloads the Chromium browser from this location the first time it crawls a dynamic site.
* Security improvements, bug fixes, and reliability improvements.

## Version 4.0.5.0 (*October 13, 2026*)

* Improved identity synchronization reliability and scale with enhanced incremental group and membership processing, improved handling of identity changes, and better recovery from failed writes.
* Added incremental membership identity crawling for Jira Data Center, enabling more efficient processing of membership changes during identity crawls.
* Improved crawl resiliency and recovery to prevent content and identity items from being omitted during crawl retries or restarts, while preserving crawl statistics during recovery.
* Improved Confluence On-Premises connector setup and troubleshooting with earlier validation of unsupported configurations and better actionable error messages for connection and crawl failures.
* Improved Confluence On-Premises connector performance and reliability by optimizing user identity lookups and improving item processing and pagination behavior.
* Added support for the Customer Request Type custom field in Jira, allowing this field to be processed by the connector.
* Improved on-premises schema handling to correctly process Microsoft Graph labels when reading connector schemas.
* Security improvements, bug fixes, and reliability improvements.

## Version 4.0.4.0 (*September 13, 2026*)

* Improved Confluence On-Prem connector crawl reliability and content navigation handling.
* Added actionable error messages and troubleshooting guidance for Confluence connector authentication and crawl issues.
* Improved Confluence On-Prem user information processing and email resolution.
* Enhanced user identity cache handling and identity resolution reliability.
* Improved Graph connector agent statistics reporting and real-time visibility into indexing operations.
* Improved Azure SQL connector diagnostics with actionable error messages.
* Improved credential validation diagnostics and troubleshooting experience for connector admins.
* Improved reliability of file and content ingestion processing.
* Improved GitHub connector error reporting and troubleshooting experience.
* Security improvements, bug fixes, and reliability improvements.

## Version 4.0.3.0 (*August 18, 2026*)

* Updated Confluence On-Premises plugin support to version 2.0.3 to improve performance for large user groups.
* Improved user information lookup efficiency for the Confluence On-Premises connector.
* Improved SharePoint On-Premises connector crawl reliability during concurrent crawls.
* Fixed Jira Data Center project discovery issues.
* Added support for Jira custom resolution fields.
* Improved File Share connector diagnostics and support for larger files.
* Improved user identity resolution and credential failure troubleshooting.
* Bug fixes and reliability improvements.

## Version 4.0.2.0 (*July 29, 2026*)

* Fixed a Microsoft Graph connector agent connection issue.
* Included security improvements, bug fixes, and reliability improvements.

## Version 4.0.1.0 (*July 22, 2026*)

* Improved crawl reliability for Jira Data Center connector.
* Included security improvements, bug fixes, and reliability improvements.

## Version 4.0.0.0 (*July 20, 2026*)

* Added support for .NET 10. (Ensure at least .NET 10 version to avoid unexpected behavior).
* Added support for GCA statistics.
* Improved Confluence user information processing performance.
* Improved reliability of delete detection during connector processing.
* Improved performance for the Intranet connector.
* Fixed parsing of docx files containing embedded Visio (.vsdx) diagrams.
* Surface actionable access-denied error(E1037) during file connector crawls.
* Included security improvements, bug fixes, and reliability improvements.

## Version 3.1.23.0 (*June 16, 2026*)

* Updated bundled Git library to version 2.50.0 to improve reliability of git-based connector crawls.
* Added support for multi-instance add and delete URL in fileshare and intranet (this version is the minimum version to support this feature).
* Added parser output size limit for the SharePoint on-premises connector to improve crawl reliability on large documents.
* Improved reliability and efficiency of recovery crawls.
* Bug fixes and reliability improvements.

## Version 3.1.22.0 (*May 13, 2026*)

* Improved file download concurrency for the SharePoint connector to increase indexing throughput.
* Fixed admin access validation during test connection for the Jira Data Center connector.
* Fixed crawl failures caused by OAuth token expiration for the Jira Data Center connector.
* Improved Confluence connector indexing for child pages when a CQL filter returns no match on the parent page.
* Fixed semantic label numbering for connection schemas.
* Improved connection reliability by adding fail-safe retry tracking to prevent repeated crashes from malformed items.
* Improved reliability and efficiency of multi-instance recovery crawls.
* Improved Fileshare connection validation and authentication setup.
* Bug fixes and reliability improvements.

## Version 3.1.21.0 (*April 10, 2026*)

* Bug fixes and reliability improvements.

## Version 3.1.20.0 (*March 31, 2026*)

* Updated Confluence on-premises connector to use OAuth 2.0 for retrieving groups and group members.
* Improved admin error messages for file share authentication to provide clearer guidance on resolving issues.
* Improved exception handling for the file share connector to prevent crawl failures on unexpected errors.
* Improved Bitbucket Server git clone crawling.
* Bug fixes and reliability improvements.

## Version 3.1.19.0 (*March 12, 2026*)

* Improved git clone feature for on-premises connectors.
* Improved repository filtering, preview, and incremental crawl for Bitbucket connector.
* Added first-party authentication support for government cloud environments.
* Improved file share connector reliability and exception handling.
* Added retry logic for authentication token refresh failures for Confluence on-premises connector.
* Bug fixes and reliability improvements.

## Version 3.1.18.0 (*February 11, 2026*)

* Added Browse Project permissions during crawl for Jira Data Center.
* Improved reliability of user and group synchronization for on-premises connections.
* Updated Bitbucket Server Knowledge connector to align with Bitbucket Cloud for consistent search behavior.
* Crawl error fixes for Documentum connector.
* Bug fixes and reliability improvements.

## Version 3.1.17.0 (*February 5, 2026*)

* Bug fixes and critical updates.

## Version 3.1.16.0 (*January 16, 2026*)

* Bug fixes and reliability improvements.

## Version 3.1.15.0 (*December 20, 2025*)

* Bug fixes and reliability improvements.

## Version 3.1.14.0 (*November 21, 2025*)

* Improved OAuth handling for Confluence on-premises to prevent token refresh issues.
* Added support for anonymous access in Confluence connectors.
* Bug fixes and reliability improvements.

## Version 3.1.12.0 (*September 1, 2025*)

* Improved robustness for GitHub connector.
* Bug fixes and reliability improvements.

## Version 3.1.11.0 (*June 30, 2025*)

* Support for Microsoft 365 Copilot Search.
* Support for GitHub server connectors.
* Bug fixes and reliability improvements.

## Version 3.1.10.0 (*June 18, 2025*)

* Bug fixes and reliability improvements.

## Version 3.1.9.0 (*May 23, 2025*)

* Bug fixes and reliability improvements.

## Version 3.1.8.0 (*April 28, 2025*)

* Bug fixes and reliability improvements.

## Version 3.1.7.0 (*March 31, 2025*)

* Bug fixes and reliability improvements.

## Version 3.1.5.0 (*February 10, 2025*)

* Bug fixes and reliability improvements.

## Version 3.1.4.0 (*January 13, 2025*)

* Bug fixes and reliability improvements.

## Version 3.1.3.0 (*December 19, 2024*)

* Bug fixes and reliability improvements.

## Version 3.1.2.0 (*November 11, 2024*)

* Bug fixes and reliability improvements.

## Version 3.1.1.0 (*October 10, 2024*)

* Bug fixes and reliability improvements.

## Version 3.1.0.0 (*September 24, 2024*)

* This update marks the General Availability of [Confluence On-premises](confluence-onpremises-deployment.md) connector.
* Bug fixes and reliability improvements.

## Version 3.0.1.0 (*September 12, 2024*)

* Bug fixes and reliability improvements.

## Version 3.0.0.0 (*August 08, 2024*)

* This update includes a critical security patch that enhances the secure communication between endpoints. Upgrade to this version immediately as Microsoft deprecates the previous versions by September 30, 2024. For more details, follow the communication from Microsoft in the Message Center.

## Version 2.4.0.0 (*July 05, 2024*)

* Support for .NET 8. The .NET 8 upgrade flow for the host machine starts after you select the **Upgrade** button in the connection pane. Make sure to upgrade the machine's version to .NET 8 to avoid unexpected behavior. If the upgrade process fails, manually upgrade to the .NET version before upgrading the agent.
* Feature to show elaborate index statistics for a connection. This feature gives more information about the current state of items in the index. For more information, see [View details](view-details.md#view-connection-statistics).
* Bug fixes and reliability improvements.

## Version 2.3.7.0 (*June 12, 2024*)

* Bug fixes and reliability improvements.

## Version 2.3.6.0 (*May 15, 2024*)

* Bug fixes and reliability improvements.

## Version 2.3.5.0 (*May 09, 2024*)

* Bug fixes and reliability improvements.

## Version 2.3.4.0 (*April 17, 2024*)

* Fixed an issue where the item URL was ingested with changed case.
* Other bug fixes and reliability improvements.

## Version 2.3.3.0 (*April 1, 2024*)

* Fixed upgrade failure issue.
* Other bug fixes and reliability improvements.

## Version 2.3.2.0 (*March 20, 2024*)

* Enterprise Websites Microsoft 365 Copilot connector: Added error reporting for redirection-related errors.
* Fixed identity sync crawl errors.
* Other bug fixes and reliability improvements.

## Version 2.3.1.0 (*January 29, 2024*)

* Enabled OAuth2 support for Confluence Microsoft 365 Copilot connector.
* Added schema edit support for the Graph connector SDK.
* Added support for SID or UPN identity type in Graph Connector Agent.
* Bug fixes and reliability improvements.

## Version 2.3.0.0 (*December 12, 2023*)

* Configurable payload size for File Share Microsoft 365 Copilot connector to reduce ingestion failures.
* ID Sync framework improvements to resolve crawl errors.
* Bug fixes and reliability improvements.

## Version 2.2.8.0 (*November 18, 2023*)

* Bug fixes and reliability improvements.

## Version 2.2.7.0 (*October 17, 2023*)

* Bug fixes and reliability improvements: Fixed an issue discovered in the last version that caused some connections to fail during crawls.

## Version 2.2.6.0 (*October 10, 2023*)

* Bug fixes and reliability improvements.

## Version 2.2.5.0 (*August 30, 2023*)

* Added functionality to keep trying multiple instances if they're unreachable in the first crawl. Before this update, if connectivity with one of the instances was interrupted, Graph connector agent didn't retry the path in the subsequent crawl and threw a warning for the instance path.
* Bug fixes and reliability improvements.

## Version 2.2.4.0 (*August 28, 2023*)

* Bug fixes and reliability improvements.

## Version 2.2.3.0 (*July 21, 2023*)

* Bug fixes and reliability improvements.

## Version 2.2.2.0 (*June 21, 2023*)

* Bug fixes and reliability improvements.

## Version 2.2.1.0 (*June 07, 2023*)

* Bug fixes and reliability improvements.

## Version 2.2.0.0 (*May 31, 2023*)

* Added surfacing of errors when the endpoint `graph.microsoft.com` isn't allowed in the customer network. To learn more about the domains that need to be unblocked in the customer network, see [this page](connector-agent.md).
* Bug fixes and reliability improvements.

## Version 2.1.0.0 (*April 10, 2023*)

* Fixed slow crawl by optimizing local file logging.
* Semantic search for Intranet connector - parsing of HTML content to store annotations for each item to power future intelligent search capabilities.
* Bug fixes and reliability improvements.

## Version 2.0.1.0 (*March 27, 2023*)

* Bug fixes and reliability improvements.

## Version 2.0.0.0 (*March 15, 2023*)

* Microsoft Graph connectors SDK GA: Updated SDK test utility with more test cases. [Learn more about Graph Connectors SDK](/graph/custom-connector-sdk-overview).
* Support for .NET 7. This version upgrade requires a manual installation of the Graph Connector Agent and the **Upgrade** feature isn't available until this new version is installed. If you're upgrading from Graph Connector Agent 1.x to 2.x, see [this page](connector-agent.md).
* Improved troubleshooting of common Graph Connector Agent issues through **Health Check** feature in Registration details page. Now, you can select the **Health check** button, as in the image, to check Graph Connector Agent health.

* Bug fixes and performance improvements.

## Version 1.8.9.0 (*February 9, 2023*)

* Bug fixes and reliability improvements.

## Version 1.8.8.0 (*January 19, 2023*)

* Bug fixes and reliability improvements.

## Version 1.8.7.0 (*January 11, 2023*)

* Bug fixes and reliability improvements.

## Version 1.8.6.0 (*December 16, 2022*)

* Bug fixes and reliability improvements.

## Version 1.8.5.0 (*December 06, 2022*)

* Security enhancements.
* Bug fixes and reliability improvements.

## Version 1.8.2.0 (*October 06, 2022*)

* Upgrade Graph Connector Agent with just one click in the UI. For later builds, if there are any upgrades available for Graph Connector Agent, the one-click upgrade feature is available in the connection details pane. For builds older than this version, there's an option to download and install the GCA build.

* Bug fixes and reliability improvements.

## Version 1.8.1.0 (*not supported*) (*August 29, 2022*)

* Security enhancements.
* Bug fixes and reliability improvements.

## Version 1.8.0.0 (*not supported*) (*July 25, 2022*)

* Support for incremental crawls and OAuth for Microsoft Graph connectors SDK
* Bug fixes and reliability improvements.

## Version 1.7.0.0 (*not supported*) (*June 16, 2022*)

* Security enhancements
* Bug fixes and reliability improvements.

## Version 1.6.0.0 (*not supported*) (*May 09, 2022*)

* Dashboard changes to enable monitoring of multiple instances of a connector
* Bug fixes and reliability improvements.

## Version 1.5.1.0 (*not supported*) (*March 21, 2022*)

* Bug fixes and reliability improvements
* Change in default property labels assignment for 'Enterprise websites' connector

## Version 1.5.0.0 (*not supported*) (*February 16, 2022*)

* Ability to update client secret and certificate used for authentication.
* OAuth 2.0 support for Intranet On-premises connector.
* Support for parsing of OneNote (.one) file.
* Fixed issues in parsing Word files (.doc*) and last modified date for PowerPoint files (.ppt*)

## Version 1.4.0.0 (*not supported*) (*January 13, 2022*)

* Support for multiple instances of a connector
* Bug fixes and reliability improvements

## Version 1.3.1.0 (*not supported*) (*October 28, 2021*)

* File-share Copilot connectors documents per second improvements
* Other performance improvements
* Bug fixes

## Version 1.3.0.0 (*not supported*) (*October 8, 2021*)

* General reliability improvements
* Bug fixes

## Version 1.2.1.0 (*not supported*) (*September 3, 2021*)

* Bug fixes

## Version 1.2.0.0 (*not supported*) (*August 16, 2021*)

* Support for localized strings in 33 languages: English - US, Arabic, Bulgarian, Catalan, Czech, Danish, German, Greek, Spanish, Estonian, Finnish, Hebrew, Croatian, Hungarian, Italian, Japanese, Korean, Lithuanian, Latvian, Dutch, Norwegian, Polish, Portuguese, Russian, Slovak, Slovenian, Serbian (Latin), Swedish, Thai, Turkish, Ukrainian, Chinese - China, Chinese - Taiwan
* Resumption of full crawl if there was an agent crash
* Bug fixes

## Version 1.1.0.0 (*not supported*) (*July 9, 2021*)

* Support for Exclusions rules for the File Share Copilot connector
* Performance improvements
* Bug fixes
