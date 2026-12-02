[//]: # (title: TeamCity 2026.2.3 Release Notes)
[//]: # (help-id: TeamCity 2026.2.3 Release Notes)

**Build 239430, 02 December 2026**

### Task

* [**TW-105814**](https://youtrack.jetbrains.com/issue/TW-105814) — Address CVE-2026-114938 in TeamCity Java runtimes

### Bug

* [**TW-102149**](https://youtrack.jetbrains.com/issue/TW-102149) — Incorrect Bitbucket Cloud connection callback URL hint 
* [**TW-105274**](https://youtrack.jetbrains.com/issue/TW-105274) — Cannot import backup without build configurations: "ProjectsImportException: File with path 'database_dump/build_type' doesn't exist"
* [**TW-105621**](https://youtrack.jetbrains.com/issue/TW-105621) — Error can occur on security patches update check
* [**TW-105784**](https://youtrack.jetbrains.com/issue/TW-105784) — Non-trivial test names ending with empty squared brackets [] result in a new test ID each time when reported
* [**TW-105932**](https://youtrack.jetbrains.com/issue/TW-105932) — Clean-up never starts again after a secondary node takes over the main role while a clean-up is unfinished
* [**TW-105898**](https://youtrack.jetbrains.com/issue/TW-105898) — A non-numeric or missing agent_pool_id on a cloud image silently moves its agent type to the Default pool

### Performance Problem

* [**TW-105969**](https://youtrack.jetbrains.com/issue/TW-105969) — "Commit current project settings" on a large versioned-settings root blocks the project settings persist queue for hours
* [**TW-105171**](https://youtrack.jetbrains.com/issue/TW-105171) — Server restarts triggered by Kubernetes liveness probe: all http-nio worker threads block on BuildTypeOrderedBuildsImpl.getSnapshot or on permission recalculation under load; WebSocket close-frame handling prolongs unresponsiveness
* [**TW-105379**](https://youtrack.jetbrains.com/issue/TW-105379) — Unnecessary trigger activation when build configuration in an archived project is restored from VCS
* [**TW-105685**](https://youtrack.jetbrains.com/issue/TW-105685) — VCS roots without repository state slow down triggers processing
* [**TW-105695**](https://youtrack.jetbrains.com/issue/TW-105695) — Build configuration page: "Failed to start" counter in the build filter dropdown scans up to 50,000 builds and holds HTTP threads for minutes
* [**TW-105706**](https://youtrack.jetbrains.com/issue/TW-105706) — Pending Changes tab title consumes CPU on build configurations with many branches: every /app/tabs call merges and sorts the whole build history once per active branch
* [**TW-105779**](https://youtrack.jetbrains.com/issue/TW-105779) — slow cleanup of test name duplicates may slow down the whole cluster


### Security

16 security problems have been fixed.
To learn more about fixed vulnerabilities directly related to TeamCity, check out our [Security Bulletin](https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity&version=2026.2.3).

Security bulletins are typically published few days after the release date.


