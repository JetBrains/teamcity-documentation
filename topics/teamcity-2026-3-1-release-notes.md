[//]: # (title: TeamCity 2026.3.1 Release Notes)
[//]: # (help-id: TeamCity 2026.3.1 Release Notes)

**Build 268456, 17 December 2026**

### Task

* [**TW-86800**](https://youtrack.jetbrains.com/issue/TW-86800) — Trigger a scheduled build via rest api

### Bug

* [**TW-105545**](https://youtrack.jetbrains.com/issue/TW-105545) — Agent-side DSL failed generator build is accepted when it produced the generated_settings artifact
* [**TW-106354**](https://youtrack.jetbrains.com/issue/TW-106354) — Opening a project's Overview page in TeamCity 2026.3 (268273) returns HTTP 400 "Request header is too large" 
* [**TW-106197**](https://youtrack.jetbrains.com/issue/TW-106197) — Adding fallback instance types to an EC2 cloud image stops all instances from starting when the launch template defines security groups at the top level
* [**TW-105345**](https://youtrack.jetbrains.com/issue/TW-105345) — Failed migration - Cannot find data type BigIntType.
* [**TW-101181**](https://youtrack.jetbrains.com/issue/TW-101181) — Parameterized VCS roots and checkout rules ignore override.dep.* values
* [**TW-106139**](https://youtrack.jetbrains.com/issue/TW-106139) — Amazon EC2: spot fleet instance start fails with "Request has expired" instead of refreshing AWS Connection credentials
* [**TW-106382**](https://youtrack.jetbrains.com/issue/TW-106382) — Rephrase "Automatic server update is enabled" on the Updates page
* [**TW-99967**](https://youtrack.jetbrains.com/issue/TW-99967) — Kubernetes cloud plugin: intermittent HTTP 401 Unauthorized when initializing cloud client for EKS cluster
* [**TW-106236**](https://youtrack.jetbrains.com/issue/TW-106236) — "Edit Favorites" dialog: adding or removing a favorite from the tree after a search does not update the dialogue UI
* [**TW-106242**](https://youtrack.jetbrains.com/issue/TW-106242) — Parallel tests batches not reused in feature branch: same commit gets a new test split
* [**TW-106237**](https://youtrack.jetbrains.com/issue/TW-106237) — filter in "add roles" dialog doesn't work properly
* [**TW-103014**](https://youtrack.jetbrains.com/issue/TW-103014) — S3 presigned URL issuing fails with Default Credentials Provider Chain AWS connection
* [**TW-106209**](https://youtrack.jetbrains.com/issue/TW-106209) — Commit Status Publisher: one publisher that fails to initialize stops all other publishers on the build configuration
* [**TW-105309**](https://youtrack.jetbrains.com/issue/TW-105309) — DSL offload: Add label for the agent pool selector
* [**TW-105987**](https://youtrack.jetbrains.com/issue/TW-105987) — Broken Project Overview page layout while pipelines are loading
* [**TW-106017**](https://youtrack.jetbrains.com/issue/TW-106017) — Agent page keeps showing "Will be enabled automatically …" after the schedule is cancelled
* [**TW-106155**](https://youtrack.jetbrains.com/issue/TW-106155) — CSAT popup: unnecessary tooltip in the "Ask me later" menu
* [**TW-106156**](https://youtrack.jetbrains.com/issue/TW-106156) — CSAT popup: focus outline around "Ask me later" is clipped
* [**TW-106113**](https://youtrack.jetbrains.com/issue/TW-106113) — CSAT popup: "Ask me later" menu does not open in Safari
* [**TW-92728**](https://youtrack.jetbrains.com/issue/TW-92728) — Artifacts are not getting downloaded due to which personal builds are failing.
* [**TW-106018**](https://youtrack.jetbrains.com/issue/TW-106018) — TeamCity may not be able to load a build from the queue if it has corrupted secure parameter
* [**TW-105675**](https://youtrack.jetbrains.com/issue/TW-105675) — Secondary nodes stop processing cross-node events for up to 35 minutes after VCS changes cache cleanup
* [**TW-105574**](https://youtrack.jetbrains.com/issue/TW-105574) — Agent-side DSL compilation cannot be enabled on a Perforce VCS root without stream support: "Cannot generate settings on agent for revision without branch"
* [**TW-105683**](https://youtrack.jetbrains.com/issue/TW-105683) — Some items are not visible in Code Inspections
* [**TW-105774**](https://youtrack.jetbrains.com/issue/TW-105774) — Code Inspection: hover popup renders incorrectly and a white pixel appears before the first-row folder icon
* [**TW-106241**](https://youtrack.jetbrains.com/issue/TW-106241) — Security patch signature verification and FUS metadata updates ignore proxy settings from internal.properties during server startup
* [**TW-102149**](https://youtrack.jetbrains.com/issue/TW-102149) — Incorrect Bitbucket Cloud connection callback URL hint 

### Performance Problem

* [**TW-105695**](https://youtrack.jetbrains.com/issue/TW-105695) — Build configuration page: "Failed to start" & "Canceled" counters in the build filter dropdown scan up to 50,000 builds and holds HTTP threads for minutes
* [**TW-106399**](https://youtrack.jetbrains.com/issue/TW-106399) — VCS changes cleaner overflows PostgreSQL subtransactions and stalls the database after Clean-up
* [**TW-98483**](https://youtrack.jetbrains.com/issue/TW-98483) — Slow native git changes collection with a large number of refs
* [**TW-106324**](https://youtrack.jetbrains.com/issue/TW-106324) — Every server node reads the whole node_events table several times a minute to find new nodes
* [**TW-105720**](https://youtrack.jetbrains.com/issue/TW-105720) — Force-pushed branch during git changes collection might stall other operations if many chains are queued
* [**TW-106432**](https://youtrack.jetbrains.com/issue/TW-106432) — PostgreSQL: vacuum of custom_data_body runs back to back on servers with many custom data domains
* [**TW-105040**](https://youtrack.jetbrains.com/issue/TW-105040) — Slow main node shutdown with PostgreSQL due to a custom_data_body dead-row check for each build configuration, project and VCS root


### Security

18 security problems have been fixed.
To learn more about fixed vulnerabilities directly related to TeamCity, check out our [Security Bulletin](https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity&version=2026.3.1).

Security bulletins are typically published few days after the release date.


