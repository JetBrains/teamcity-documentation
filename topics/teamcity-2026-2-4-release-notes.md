[//]: # (title: TeamCity 2026.2.4 Release Notes)
[//]: # (help-id: TeamCity 2026.2.4 Release Notes)

**Build 239496, 17 December 2026**

### Bug

* [**TW-105345**](https://youtrack.jetbrains.com/issue/TW-105345) — Failed migration - Cannot find data type BigIntType.
* [**TW-99967**](https://youtrack.jetbrains.com/issue/TW-99967) — Kubernetes cloud plugin: intermittent HTTP 401 Unauthorized when initializing cloud client for EKS cluster
* [**TW-103014**](https://youtrack.jetbrains.com/issue/TW-103014) — S3 presigned URL issuing fails with Default Credentials Provider Chain AWS connection
* [**TW-106018**](https://youtrack.jetbrains.com/issue/TW-106018) — TeamCity may not be able to load a build from the queue if it has corrupted secure parameter
* [**TW-106241**](https://youtrack.jetbrains.com/issue/TW-106241) — Security patch signature verification and FUS metadata updates ignore proxy settings from internal.properties during server startup
* [**TW-103405**](https://youtrack.jetbrains.com/issue/TW-103405) — teamcity.search.history_age property breaks build indexing

### Performance Problem

* [**TW-105695**](https://youtrack.jetbrains.com/issue/TW-105695) — Build configuration page: "Failed to start" & "Canceled" counters in the build filter dropdown scan up to 50,000 builds and holds HTTP threads for minutes
* [**TW-106399**](https://youtrack.jetbrains.com/issue/TW-106399) — VCS changes cleaner overflows PostgreSQL subtransactions and stalls the database after Clean-up
* [**TW-106324**](https://youtrack.jetbrains.com/issue/TW-106324) — Every server node reads the whole node_events table several times a minute to find new nodes
* [**TW-106432**](https://youtrack.jetbrains.com/issue/TW-106432) — PostgreSQL: vacuum of custom_data_body runs back to back on servers with many custom data domains
* [**TW-105040**](https://youtrack.jetbrains.com/issue/TW-105040) — Slow main node shutdown with PostgreSQL due to a custom_data_body dead-row check for each build configuration, project and VCS root


### Security

One security problem has been fixed.
To learn more about fixed vulnerabilities directly related to TeamCity, check out our [Security Bulletin](https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity&version=2026.2.4).

Security bulletins are typically published few days after the release date.


