[//]: # (title: TeamCity 2026.3 Release Notes)
[//]: # (help-id: TeamCity 2026.3 Release Notes)

**Build 268273, 02 December 2026**

### Feature

* [**TW-97076**](https://youtrack.jetbrains.com/issue/TW-97076) — Improve "Share Feedback" flow to be more interactive
* [**TW-88505**](https://youtrack.jetbrains.com/issue/TW-88505) — Make search on the Dependencies tab search for dependencies by build configuration id
* [**TW-101941**](https://youtrack.jetbrains.com/issue/TW-101941) — Further tune CSAT popup appearance conditions
* [**TW-84312**](https://youtrack.jetbrains.com/issue/TW-84312) — Matrix builds: Allow to exclude parameter combinations/ run subset of matrix parameters
* [**TW-96574**](https://youtrack.jetbrains.com/issue/TW-96574) — Build Overview Tab UX improvements
* [**TW-96812**](https://youtrack.jetbrains.com/issue/TW-96812) — Support Maven 4
* [**TW-100636**](https://youtrack.jetbrains.com/issue/TW-100636) — Support execution timeouts for Pipelines
* [**TW-101163**](https://youtrack.jetbrains.com/issue/TW-101163) — TeamCity Pipelines Maven step cannot use project-level Maven Server-Side Settings
* [**TW-100318**](https://youtrack.jetbrains.com/issue/TW-100318) — Ask for the pull request owner in TeamCity if we can't match pull request author to any TeamCity user
* [**TW-73139**](https://youtrack.jetbrains.com/issue/TW-73139) — Sakura UI: files diff view
* [**TW-100277**](https://youtrack.jetbrains.com/issue/TW-100277) — Brave Mode for TeamCity MCP
* [**TW-100509**](https://youtrack.jetbrains.com/issue/TW-100509) — Support all tabs for Pipeline/Job runs
* [**TW-105200**](https://youtrack.jetbrains.com/issue/TW-105200) — Distributed Caching, phase 1: the base support for a shared store and the first caches

### Task

* [**TW-105501**](https://youtrack.jetbrains.com/issue/TW-105501) — Update Maven to 3.9.16 and Maven Resolver to 1.9.27 in Kotlin DSL
* [**TW-98059**](https://youtrack.jetbrains.com/issue/TW-98059) — Show Pending Changes for Pipelines
* [**TW-102167**](https://youtrack.jetbrains.com/issue/TW-102167) — Cache Artifacts Metadata with Redis (for a multi-node setup)
* [**TW-105814**](https://youtrack.jetbrains.com/issue/TW-105814) — Address CVE-2026-114938 in TeamCity Java runtimes
* [**TW-95092**](https://youtrack.jetbrains.com/issue/TW-95092) — Merge runners: support Python runner in pipeline jobs
* [**TW-102381**](https://youtrack.jetbrains.com/issue/TW-102381) — Cache Published Properties with Redis (for a multi-node setup)
* [**TW-105648**](https://youtrack.jetbrains.com/issue/TW-105648) — Fix Python runner script field multiline input
* [**TW-79866**](https://youtrack.jetbrains.com/issue/TW-79866) — REST for Compatibles agents page
* [**TW-103136**](https://youtrack.jetbrains.com/issue/TW-103136) — Stop restricting network operations in secondary node security manager

### Bug

* [**TW-103755**](https://youtrack.jetbrains.com/issue/TW-103755) — AI Assistant returns latest documentation links instead of versioned links on On-Premises
* [**TW-103622**](https://youtrack.jetbrains.com/issue/TW-103622) — AI Assistant in TCC returns links to on-prem documentations
* [**TW-103754**](https://youtrack.jetbrains.com/issue/TW-103754) — AI Assistant generates broken TeamCity Cloud documentation links on On-Premises
* [**TW-103927**](https://youtrack.jetbrains.com/issue/TW-103927) — DSL Offloading: Agent-Based Compilation Does Not Work If the Server URL in pom.xml Does Not Match
* [**TW-105912**](https://youtrack.jetbrains.com/issue/TW-105912) — Kotlin DSL is executed each time during the build settings freeze if build attaches the VCS root with versioned settings w/o checkout rules
* [**TW-104594**](https://youtrack.jetbrains.com/issue/TW-104594) — Failure during executing persist task created by secondary-node bypasses the settings persist health report 
* [**TW-104595**](https://youtrack.jetbrains.com/issue/TW-104595) — error during commit configuration changes into configuration repository should be consider like failure of executing persist task
* [**TW-92927**](https://youtrack.jetbrains.com/issue/TW-92927) — Read only node does not give up CAN_PROCESS_BUILD_MESSAGES responsibility when main node requires an exclusive lock
* [**TW-106053**](https://youtrack.jetbrains.com/issue/TW-106053) — Empty or missing agent_pool_id silently changes the pool of an existing cloud image
* [**TW-100140**](https://youtrack.jetbrains.com/issue/TW-100140) — Pipeline dependencies states are not refreshed automatically on pipeline overview chart, while the chain is running
* [**TW-99370**](https://youtrack.jetbrains.com/issue/TW-99370) — Builds stuck in queue with "settings have not been finalized"
* [**TW-102746**](https://youtrack.jetbrains.com/issue/TW-102746) — Propagate extended Pull Requests branch spec to the whole build chain 
* [**TW-103509**](https://youtrack.jetbrains.com/issue/TW-103509) — Dry-run before settings being applied fails as pom.xml doesn't exist if it is called on the settings creation
* [**TW-104817**](https://youtrack.jetbrains.com/issue/TW-104817) — Add detailed trigger information to "Triggered" field of DSL generator build
* [**TW-104869**](https://youtrack.jetbrains.com/issue/TW-104869) — Wrong permissions are checked to show a link to maven settings 
* [**TW-105070**](https://youtrack.jetbrains.com/issue/TW-105070) — Pipelines: some values in nested compound options are lost (Docker build: "Path to file must be specified")
* [**TW-105274**](https://youtrack.jetbrains.com/issue/TW-105274) — Cannot import backup without build configurations: "ProjectsImportException: File with path 'database_dump/build_type' doesn't exist"
* [**TW-105316**](https://youtrack.jetbrains.com/issue/TW-105316) — Pipelines: Merge Runners: the step card shows "null" or an empty value when a runner parameter is not set
* [**TW-105349**](https://youtrack.jetbrains.com/issue/TW-105349) — Merge Runners: Python: visual editor form lets required fields stay empty 
* [**TW-105457**](https://youtrack.jetbrains.com/issue/TW-105457) — Compatible Agents tab hides cloud images with identical names in the same agent pool
* [**TW-105621**](https://youtrack.jetbrains.com/issue/TW-105621) — Error can occur on security patches update check
* [**TW-105658**](https://youtrack.jetbrains.com/issue/TW-105658) — Pipelines: validation errors on Save use internal parameter names (scriptFile) instead of YAML keys (filename)
* [**TW-105770**](https://youtrack.jetbrains.com/issue/TW-105770) — Artifact download intermittently returns 404 after the artifacts list expires from the distributed cache
* [**TW-105784**](https://youtrack.jetbrains.com/issue/TW-105784) — Non-trivial test names ending with empty squared brackets [] result in a new test ID each time when reported
* [**TW-105875**](https://youtrack.jetbrains.com/issue/TW-105875) — Audit page fails to load after a downgrade if the newer version logged an action type with additional objects
* [**TW-105932**](https://youtrack.jetbrains.com/issue/TW-105932) — Clean-up never starts again after a secondary node takes over the main role while a clean-up is unfinished
* [**TW-105898**](https://youtrack.jetbrains.com/issue/TW-105898) — A non-numeric or missing agent_pool_id on a cloud image silently moves its agent type to the Default pool
* [**TW-103930**](https://youtrack.jetbrains.com/issue/TW-103930) — Build-scoped tokens are not injected into dynamically generated builds
* [**TW-95458**](https://youtrack.jetbrains.com/issue/TW-95458) — DSL: Kubernetes Cloud Profile remove "default service account" support 
* [**TW-105305**](https://youtrack.jetbrains.com/issue/TW-105305) — Agent-side DSL generation starts on an agent running with java 25, but doesn't work on it
* [**TW-105826**](https://youtrack.jetbrains.com/issue/TW-105826) — Wrong VCS branch name is computed for the versioned settings revision in a pull request branch
* [**TW-105823**](https://youtrack.jetbrains.com/issue/TW-105823) — Wrong upper limit revision is used for a build of a build chain whose checkout rules were changed by the settings freeze
* [**TW-105338**](https://youtrack.jetbrains.com/issue/TW-105338) — Deprecate classic (legacy) queries for Vault parameters
* [**TW-104499**](https://youtrack.jetbrains.com/issue/TW-104499) — A VCS root with too big body causes errors during the changes collection which block processing of other VCS roots
* [**TW-96698**](https://youtrack.jetbrains.com/issue/TW-96698) — Parent project of a pipeline can be deleted without warning
* [**TW-103264**](https://youtrack.jetbrains.com/issue/TW-103264) — Transient artifact dependency resolution failure after build cancellation and restart
* [**TW-104180**](https://youtrack.jetbrains.com/issue/TW-104180) — When an upstream job is reused for a job with parallel tests feature enabled, batches don't receive dependencies to the reused job
* [**TW-100370**](https://youtrack.jetbrains.com/issue/TW-100370) — Pipelines: VCS Features: Auto-run trigger: Missing Branches/Pull Requests toggles when features are available for the pipeline
* [**TW-72472**](https://youtrack.jetbrains.com/issue/TW-72472) — build running within docker not respecting custom JDK home path setting
* [**TW-59898**](https://youtrack.jetbrains.com/issue/TW-59898) — It's possible  to unpause a build even if teamcity.ui.settings.readOnly is set to true
* [**TW-85699**](https://youtrack.jetbrains.com/issue/TW-85699) — Matrix build (and Parallel Tests) does not automatically assign agent to virtual builds.
* [**TW-88529**](https://youtrack.jetbrains.com/issue/TW-88529) — Unnecessary flickering on expand of a commit with multiline comment
* [**TW-98419**](https://youtrack.jetbrains.com/issue/TW-98419) — TeamCity provides artifact file with incorrect Content-disposition header format
* [**TW-98904**](https://youtrack.jetbrains.com/issue/TW-98904) — Check for sufficient clickable area of icon buttons in expandable sections
* [**TW-103336**](https://youtrack.jetbrains.com/issue/TW-103336) —  Ignore a build configuration ID alias when the loaded settings also describe the alias target under its current ID
* [**TW-104175**](https://youtrack.jetbrains.com/issue/TW-104175) — Update link from the help dropdown
* [**TW-104476**](https://youtrack.jetbrains.com/issue/TW-104476) — All agents are reported as compatible with empty runs-on
* [**TW-104602**](https://youtrack.jetbrains.com/issue/TW-104602) — "Show dev panel" button appears when  creating a Kubernetes cloud profile
* [**TW-104902**](https://youtrack.jetbrains.com/issue/TW-104902) — Multi-node: build chain stays queued after change collection with temporarily missing dependencies
* [**TW-104981**](https://youtrack.jetbrains.com/issue/TW-104981) — Unnecessary triggering in unmodified pull request branches after the server restart
* [**TW-104989**](https://youtrack.jetbrains.com/issue/TW-104989) — Server accepts base clean-up rule changes for read-only build configurations and templates
* [**TW-105067**](https://youtrack.jetbrains.com/issue/TW-105067) — Merge runners: Visual editor does not show the defaults of nested runner fields, but the build uses them
* [**TW-104556**](https://youtrack.jetbrains.com/issue/TW-104556) — What's new popup shows outdates information for TeamCity Cloud
* [**TW-83617**](https://youtrack.jetbrains.com/issue/TW-83617) — native 7z archive creation and extraction drop file mode bits (zip does not)
* [**TW-102357**](https://youtrack.jetbrains.com/issue/TW-102357) — Make the branch name clickable on the pipeline view
* [**TW-104029**](https://youtrack.jetbrains.com/issue/TW-104029) — Git commit support may get stuck
* [**TW-104290**](https://youtrack.jetbrains.com/issue/TW-104290) — TeamCity can skip updating the current project from the versioned settings claiming that the task with the same revision is scheduled
* [**TW-100643**](https://youtrack.jetbrains.com/issue/TW-100643) — Elasticsearch Search Mode: cannot retry connection if the server was unavailable at startup
* [**TW-100785**](https://youtrack.jetbrains.com/issue/TW-100785) — Compiling Pipeline YAML schema on UI flattens properties
* [**TW-99580**](https://youtrack.jetbrains.com/issue/TW-99580) — YAML Editor: Folding of YAML might work incorrectly with empty lines
* [**TW-98285**](https://youtrack.jetbrains.com/issue/TW-98285) — "Expand" tooltip blocks the expand sidebar button
* [**TW-103632**](https://youtrack.jetbrains.com/issue/TW-103632) — On branch badge, link / noLink colors are swapped
* [**TW-101675**](https://youtrack.jetbrains.com/issue/TW-101675) — Build-scoped token feature does not override existing secure parameters
* [**TW-103099**](https://youtrack.jetbrains.com/issue/TW-103099) — Build retry is refused when the failed build is also depended on by an already finished chain
* [**TW-102758**](https://youtrack.jetbrains.com/issue/TW-102758) — Param "teamcity.buildQueue.restartBuildAttempts" not respected on virtual builds.
* [**TW-99703**](https://youtrack.jetbrains.com/issue/TW-99703) — A pipeline is open in the Favorites when selected in the Projects section
* [**TW-103766**](https://youtrack.jetbrains.com/issue/TW-103766) — Add DURATION_SECONDS format to Kotlin DSL Charts class
* [**TW-68300**](https://youtrack.jetbrains.com/issue/TW-68300) — Flaky test display shows tests as flaky if they exist in this project and are flaky in another one
* [**TW-99546**](https://youtrack.jetbrains.com/issue/TW-99546) — Pipeline Step name is not preserved after auto-conversion
* [**TW-103713**](https://youtrack.jetbrains.com/issue/TW-103713) — Pipelines: the "rebuild" option for a pipeline in the custom run dialog does not rebuild the pipeline's jobs
* [**TW-103899**](https://youtrack.jetbrains.com/issue/TW-103899) — Free Disk Space cleanup should prioritize agent old temp directories before anything else
* [**TW-102515**](https://youtrack.jetbrains.com/issue/TW-102515) — Configuration changes aren't committed to the central repository after changing the project's external id
* [**TW-101557**](https://youtrack.jetbrains.com/issue/TW-101557) — Wrong "N/A" build number shown for reused job runs
* [**TW-100753**](https://youtrack.jetbrains.com/issue/TW-100753) — Heartbeat thread can't recover after DB communication failure
* [**TW-98041**](https://youtrack.jetbrains.com/issue/TW-98041) — Creation flow suggests "without repository" option, if the user is not logged into any of existing connections
* [**TW-101564**](https://youtrack.jetbrains.com/issue/TW-101564) — Pipelines Existing VCS Root Name Not Displayed When Attaching It To a Pipeline
* [**TW-102527**](https://youtrack.jetbrains.com/issue/TW-102527) — Welcome and What's new popups are shown after upgrade from major release to its bugfix
* [**TW-102461**](https://youtrack.jetbrains.com/issue/TW-102461) — Qodana fails with a generated secure token
* [**TW-101147**](https://youtrack.jetbrains.com/issue/TW-101147) — Updating git repository mirror on the agent fails with  the "fatal: unable to write new packed-refs"
* [**TW-79997**](https://youtrack.jetbrains.com/issue/TW-79997) — Do not report "Failed to publish artifacts" error, if creating artifacts archive was canceled
* [**TW-102539**](https://youtrack.jetbrains.com/issue/TW-102539) — Build cancellation comment displayed as java class name in case of AgentIsUpgradingException
* [**TW-93809**](https://youtrack.jetbrains.com/issue/TW-93809) — Checkout failure on agent if symlinks in the checkout directory point to an non-existing folder
* [**TW-102818**](https://youtrack.jetbrains.com/issue/TW-102818) — Switching between pipeline and its job builds results in empty Changes or Parameters tab being displayed
* [**TW-102161**](https://youtrack.jetbrains.com/issue/TW-102161) — Pipelines: Checkout Dir is set to default folder for SSH URL's added via "Add Any Url" or for http links with trailing slash 
* [**TW-102548**](https://youtrack.jetbrains.com/issue/TW-102548) — "Copy message/link to message" not working in Pipelines

### Performance Problem

* [**TW-105969**](https://youtrack.jetbrains.com/issue/TW-105969) — "Commit current project settings" on a large versioned-settings root blocks the project settings persist queue for hours
* [**TW-39660**](https://youtrack.jetbrains.com/issue/TW-39660) — 7zip artifact compression is very slow
* [**TW-49978**](https://youtrack.jetbrains.com/issue/TW-49978) — Slow agents registration (done under global lock and taking database connection form the pool)
* [**TW-72348**](https://youtrack.jetbrains.com/issue/TW-72348) — Many http threads busy processing agents registration requests
* [**TW-73334**](https://youtrack.jetbrains.com/issue/TW-73334) — Project overview with many builds and branches works slow
* [**TW-104996**](https://youtrack.jetbrains.com/issue/TW-104996) — Speedup VCS changes reporting if merge commit merges a branch which does not have a common parent with the existing commits
* [**TW-105134**](https://youtrack.jetbrains.com/issue/TW-105134) — Calculate queued build estimates on one node and share them through the distributed cache
* [**TW-105171**](https://youtrack.jetbrains.com/issue/TW-105171) — Server restarts triggered by Kubernetes liveness probe: all http-nio worker threads block on BuildTypeOrderedBuildsImpl.getSnapshot or on permission recalculation under load; WebSocket close-frame handling prolongs unresponsiveness
* [**TW-105379**](https://youtrack.jetbrains.com/issue/TW-105379) — Unnecessary trigger activation when build configuration in an archived project is restored from VCS
* [**TW-105593**](https://youtrack.jetbrains.com/issue/TW-105593) — Unnecessary repeated fetches into a shared clone when the repository state changes often
* [**TW-105685**](https://youtrack.jetbrains.com/issue/TW-105685) — VCS roots without repository state slow down triggers processing
* [**TW-105695**](https://youtrack.jetbrains.com/issue/TW-105695) — Build configuration page: "Failed to start" counter in the build filter dropdown scans up to 50,000 builds and holds HTTP threads for minutes
* [**TW-105706**](https://youtrack.jetbrains.com/issue/TW-105706) — Pending Changes tab title consumes CPU on build configurations with many branches: every /app/tabs call merges and sorts the whole build history once per active branch
* [**TW-105779**](https://youtrack.jetbrains.com/issue/TW-105779) — slow cleanup of test name duplicates may slow down the whole cluster
* [**TW-106046**](https://youtrack.jetbrains.com/issue/TW-106046) — Don't filter out fixed tests by default
* [**TW-103230**](https://youtrack.jetbrains.com/issue/TW-103230) — Very long running thread computing number of files in a VCS repository
* [**TW-104295**](https://youtrack.jetbrains.com/issue/TW-104295) — Slow revision calculation for checkout rules affecting rarely changed files
* [**TW-100634**](https://youtrack.jetbrains.com/issue/TW-100634) — Inefficient large files processing when uploading artefacts to TeamCity server
* [**TW-76149**](https://youtrack.jetbrains.com/issue/TW-76149) — Maven dependencies resolution can hang on the server leading to hanging builds
* [**TW-102494**](https://youtrack.jetbrains.com/issue/TW-102494) — Long running cleanup of old node events


### Security

93 security problems have been fixed.
To learn more about fixed vulnerabilities directly related to TeamCity, check out our [Security Bulletin](https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity&version=2026.3).

Security bulletins are typically published few days after the release date.


