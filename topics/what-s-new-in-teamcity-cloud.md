[//]: # (title: What's New in TeamCity Cloud)

<show-structure for="chapter" depth="2"/>

## Build 282257, 15 December 2026

### Pipelines visual editor navigation

Large pipelines that do not fit on the screen are now easier to work with in the visual editor. Previously, you could only scroll the editor horizontally. Now you can zoom in and out, drag the canvas to move around it, and focus on a specific job. These controls are available in both view and edit modes.

<img src="pipeline-zoom-pan.png" thumbnail="true" width="706" alt="Zoom controls in the pipeline visual editor"/>

### Full changelog
{id=changelog-2027.1.1}

<deflist collapsible="true">
    <def title="Implemented features" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100833"><b>TW-100833</b></a> — Zoom in/out for Pipeline graph</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105060"><b>TW-105060</b></a> — Merge Runners: UI schemas for runners in pipeline jobs</li>
        </ul>
    </def>
    <def title="Minor improvements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-86800"><b>TW-86800</b></a> — Trigger a scheduled build via rest api</li>
        </ul>
    </def>
    <def title="Fixed bugs" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105230"><b>TW-105230</b></a> — FUS: pipeline.state ouput parameter schema error</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106354"><b>TW-106354</b></a> — Opening a project's Overview page in TeamCity 2026.3 (268273) returns HTTP 400 "Request header is too large"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105256"><b>TW-105256</b></a> — Converting a script step to Maven in the visual editor drops the step's other settings</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105675"><b>TW-105675</b></a> — Secondary nodes stop processing cross-node events for up to 35 minutes after VCS changes cache cleanup</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106080"><b>TW-106080</b></a> — Cleanup UI shows interrupted cleanup run as the last cleanup; duration of last completed cleanup is not shown</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106126"><b>TW-106126</b></a> — Kotlin DSL UI patch addressed by ID can apply to a different entity whose UUID has the same text</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106123"><b>TW-106123</b></a> — Kotlin DSL: `copy()` of a build configuration, project or cleanup drops its keep rules</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106018"><b>TW-106018</b></a> — TeamCity may not be able to load a build from the queue if it has corrupted secure parameter</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-92728"><b>TW-92728</b></a> — Artifacts are not getting downloaded due to which personal builds are failing.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106113"><b>TW-106113</b></a> — CSAT popup: "Ask me later" menu does not open in Safari</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105815"><b>TW-105815</b></a> — Kotlin DSL: retrySettings { maxAttempts = N } runs a failed dependency N + 1 times</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106156"><b>TW-106156</b></a> — CSAT popup: focus outline around "Ask me later" is clipped</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106155"><b>TW-106155</b></a> — CSAT popup: unnecessary tooltip in the "Ask me later" menu</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104971"><b>TW-104971</b></a> — Merge Runners: runner names differ from build configurations, and icons are missing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104973"><b>TW-104973</b></a> — Merge runners: The  script content fields for some runners are too small and don't allow a line break</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106017"><b>TW-106017</b></a> — Agent page keeps showing "Will be enabled automatically …" after the schedule is cancelled</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-89032"><b>TW-89032</b></a> — Build chain dependencies may contain multiple builds from the same build configuration on dependency cancellation and restart</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105987"><b>TW-105987</b></a> — Broken Project Overview page layout while pipelines are loading</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105309"><b>TW-105309</b></a> — DSL offload: Add label for the agent pool selector</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106209"><b>TW-106209</b></a> — Commit Status Publisher: one publisher that fails to initialize stops all other publishers on the build configuration</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103014"><b>TW-103014</b></a> — S3 presigned URL issuing fails with Default Credentials Provider Chain AWS connection</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106237"><b>TW-106237</b></a> — filter in "add roles" dialog doesn't work properly</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106219"><b>TW-106219</b></a> — Merge Runners: path picker ignores a selected directory in NuGet Pack and NuGet Publish steps</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106289"><b>TW-106289</b></a> — K8S connection's service account and server profile auth strategies should not be usable by default</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106210"><b>TW-106210</b></a> — PipelinesStateCollector sets incorrect number_of_custom_job_names</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106179"><b>TW-106179</b></a> — VCS Settings application error: java.lang.NoClassDefFoundError: software/amazon/awssdk/services/ecr/EcrClient</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106242"><b>TW-106242</b></a> — Parallel tests batches not reused in feature branch: same commit gets a new test split</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106197"><b>TW-106197</b></a> — Adding fallback instance types to an EC2 cloud image stops all instances from starting when the launch template defines security groups at the top level</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105822"><b>TW-105822</b></a> — Build log for a pipeline run is highly confusing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105795"><b>TW-105795</b></a> — Merge Runners: multi-line fields lose their line breaks in the Visual editor</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106236"><b>TW-106236</b></a> — "Edit Favorites" dialog: adding or removing a favorite from the tree after a search does not update the dialogue UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105545"><b>TW-105545</b></a> — Agent-side DSL failed generator build is accepted when it produced the generated_settings artifact</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103615"><b>TW-103615</b></a> — Pipeline branch selector stays pinned to the previous branch without a drop-down after switching from a single-branch pipeline</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99967"><b>TW-99967</b></a> — Kubernetes cloud plugin: intermittent HTTP 401 Unauthorized when initializing cloud client for EKS cluster</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106382"><b>TW-106382</b></a> — Rephrase "Automatic server update is enabled" on the Updates page</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105574"><b>TW-105574</b></a> — Agent-side DSL compilation cannot be enabled on a Perforce VCS root without stream support: "Cannot generate settings on agent for revision without branch"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106387"><b>TW-106387</b></a> — Zoom in/out: enable by default</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106139"><b>TW-106139</b></a> — Amazon EC2: spot fleet instance start fails with "Request has expired" instead of refreshing AWS Connection credentials</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106112"><b>TW-106112</b></a> — CSAT popup shows right after a major upgrade if "Ask me later" has a past date</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101181"><b>TW-101181</b></a> — Parameterized VCS roots and checkout rules ignore override.dep.* values</li>
        </ul>
    </def>
    <def title="Resolved performance issues" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106046"><b>TW-106046</b></a> — Don't filter out fixed tests by default</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105424"><b>TW-105424</b></a> — EC2 cloud profile editor loads slowly when the account has many launch templates</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106320"><b>TW-106320</b></a> — REST API: default build fields calculate changes for the whole snapshot dependency chain</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105720"><b>TW-105720</b></a> — Force-pushed branch during git changes collection might stall other operations if many chains are queued</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106324"><b>TW-106324</b></a> — Every server node reads the whole node_events table several times a minute to find new nodes</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98483"><b>TW-98483</b></a> — Slow native git changes collection with a large number of refs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-106399"><b>TW-106399</b></a> — VCS changes cleaner overflows PostgreSQL subtransactions and stalls the database after Clean-up</li>
        </ul>
    </def>
    <def title="Security" default-state="collapsed">
        22 security problems have been fixed. To learn more about fixed vulnerabilities directly related to TeamCity, check out our <a href="https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity+Cloud">Security Bulletin</a>.
        <note>Security bulletins are typically published a few days after the release date.</note>
    </def>
</deflist>



## Build 278205, 2 December 2026

### Pipeline enhancements
{id="pipeline-enhancements-dec2026"}

#### New build steps

Earlier releases added .NET build steps and several [build features](job-settings.md#Build+Features) that used to be available only in build configurations. This update makes the following build steps available by default:

* [](docker.md)
* [](docker-compose.md)
* [](powershell.md)
* [](python.md)

We make build steps and features public only after they pass manual testing and verification. However, the mechanism for bringing classic build configuration elements to pipelines is already in place. If you need a build step that pipelines do not officially support yet (such as [](qodana.md) or [](nant.md)), contact our support to request them on your TeamCity Cloud instance.

Learn more: [](job-settings.md#Steps)

#### Execution timeouts

You can now cap how long a pipeline run or an individual job may take: use the new **Execution timeout** setting in the **Optimizations** group of pipeline and job settings. In addition, pipelines now respect the [default build execution timeout](teamcity-configuration-and-maintenance.md#Build+Settings) configured in the server's global settings.

Learn more: [](job-settings.md#Execution+timeout)


#### Maven user settings

You can now configure [custom user settings](maven.md#MavenUserSettings) for Maven build steps. Similarly to build configurations, you can choose a file uploaded to a parent project's [**Maven settings** section](maven-server-side-settings.md) or specify a custom path to the required file.

<img src="pipelines-maven-user-settings.png" width="706" alt="User settings in pipeline job" thumbnail="true"/>

Learn more: [](maven.md#MavenUserSettings)


### AI in builds

The new [AI Agents](https://plugins.jetbrains.com/plugin/34639-ai-agents) plugin, available on JetBrains Marketplace, lets your build steps run Codex and Claude Code prompts. It adds the **AI Provider** connection, which stores the credentials for OpenAI, Anthropic, LiteLLM, or JetBrains Air, and the **Codex** and **Claude Code** build features that pass these credentials to the agent. TeamCity also reports how many tokens each build consumes.

Learn more: [](ai-in-builds.md).


### Unity support

JetBrains-hosted Linux agents are now bundled with Unity.

* Linux 22.04 and 24.04 AMD64 agents: bundle [Unity 2022.3.62f3](https://unity.com/releases/editor/whats-new/2022.3.62f3) (default) and [Unity 6000.3.22f1](https://unity.com/releases/editor/whats-new/6000.3.22f1).
* Linux 26.04 AMD64 agents: bundle [Unity 6000.3.22f1](https://unity.com/releases/editor/whats-new/6000.3.22f1).

### Maven 4 support

Starting with this version, TeamCity supports Maven 4, which introduces features like [subprojects](https://maven.apache.org/guides/mini/guide-multiple-subprojects-4.html), declaration of multiple source directories in POM files, and more.

Learn more: [](maven.md).

### Automatic pull request branch propagation

Previously, to run a [build chain](build-chain.md) on a pull request branch, you had to add this branch to the branch specifications of every configuration in the chain. Otherwise, when an upstream build ran on a `pull/N` branch, downstream builds that did not track this branch fell back to the `<default>` branch.

Starting with this version, TeamCity automatically propagates the pull request branch from upstream builds to downstream ones, so you no longer need to extend the branch specification of each configuration.

This improvement currently applies only to GitHub VCS roots. We plan to support other VCS hosting providers in future releases.

Learn more: [](configuring-dependencies.md#Building+pull+%28merge%29+requests).

### UI changes

Recent releases gave you plenty of ways to use TeamCity without opening it at all — the [MCP server](ai-agent-integration.md#TeamCity+MCP), the [TeamCity CLI](teamcity-cli.md), and [browser-based PKCE authentication](teamcity-cli-authentication.md#pkce). An agent working on your behalf can now drive most CI/CD tasks end to end.

That makes TeamCity AI-ready, not AI-first. Much of the work still starts with a person opening a build page to read a failure, compare a diff, or decide what to rerun, and newcomers meet the product through its UI long before they script against it. The UI remains just as relevant, so we keep refining it with every release. Here is what changed this time.

#### Reworked build Overview tab

The [Overview tab](build-results-page.md#Overview+Tab) of finished pipeline and build configuration runs has been reworked to improve navigation and readability.

* All contextual sections (**Changes**, **Deployment**, **Code coverage**, and so on) now appear as dedicated collapsible panes with unique icons, for a cleaner look and better distinction between them.

    <img src="build-overview-collapsible-panes.png" width="706" alt="Collapsible panes of the Overview tab"/>

* The **Tests** pane now has toggles that switch between a flat list and a tree view.

* Each test row has a **View test history** icon that opens the full run history of this test.

    <img src="build-overview-tests.png" width="706" alt="Tests pane"/>

    <img src="view-test-history2.png" width="706" thumbnail="true" alt="Test history page"/>

* By default, tests are now sorted by failure order: the tests that failed first appear on top. Tests that have failed across multiple builds also display an "in N builds" label that highlights a recurring issue.

#### Improved diff viewer

The [**Changes** tab diff viewer](build-results-page.md#Changes+Tab) was updated.

* Side navigation bar, difference counter, and keyboard shortcuts make it easier to traverse and inspect changes.
* A compact header and collapsible change details maximize the main client area.
* Ticking the **Ignore whitespace** option no longer reloads the page.

<img src="diff-viewer-update.png" width="706" alt="Updated diff viewer" thumbnail="true"/>

Learn more: [](build-results-page.md)

### Full changelog
{id=changelog-2026.3.3}

<deflist collapsible="true">
    <def title="Breaking changes" default-state="expanded">
    <p>Breaking changes are intentional updates to existing behavior. If your projects rely on the old behavior, you may need to update them.</p>
    <ul>
        <li>If an upstream build of a <a href="build-chain.md">build chain</a> processes changes from a GitHub pull request, downstream builds now run on the same pull request branch, even if their VCS roots do not track it. Previously, such downstream builds fell back to the <code>&lt;default&gt;</code> branch. <a href="configuring-dependencies.md#Building+pull+%28merge%29+requests">Learn more</a>.</li>
        <li>The <a href="kotlin-dsl.md#Restore+Build+History+After+ID+Change">Attach build history</a> action now correctly requires the <code>EDIT_PROJECT</code> <a href="managing-roles-and-permissions.md">permission</a>. Previously, this action was available to users with the read-only <code>VIEW_PROJECT</code> permission.</li>
        <li>Previously, Maven steps running inside Docker containers ignored the <b>JDK</b> setting and always used the container's default Java. Starting with this version, these steps use the JDK specified in step settings. As a result, Maven steps that reference an invalid JDK path now fail. Earlier versions silently ignored these paths, so builds that worked before the upgrade can start failing after it. To fix such a build, specify the correct JDK path or switch the <b>JDK</b> setting to <code>&lt;Default&gt;</code>.</li>
        <li>In previous versions, we removed the potentially unsafe "Service account" option from the <b>Authentication strategy</b> setting of <a href="configuring-connections.md#Kubernetes">Kubernetes connections</a> and <a href="setting-up-teamcity-for-kubernetes.md#Kubernetes+Cloud+Profile+Configuration">Kubernetes cloud profiles</a>. However, it was still possible to use this strategy when using Kotlin DSL instead of TeamCity UI. Starting with this version, this option is completely disabled. Existing Kubernetes profiles that use this auth strategy will no longer work; make sure to choose a different <a href="https://teamcity.jetbrains.com/app/dsl-documentation/root/kubernetes-cloud-profile/auth-strategy/index.html">AuthStrategy option</a> for these existing connections.</li>
    </ul>
    </def>
    <def title="Known issues" default-state="expanded">
    <p>Unlike breaking changes, known issues are unintended side effects that we are already working to resolve in upcoming updates.</p>
    <ul>
        <li>If a project's versioned settings contain both pipelines and build configurations, the TeamCity UI shows only the first pipeline declared in these settings. See <a href="https://youtrack.jetbrains.com/issue/TW-105982">TW-105982</a> for details.</li>
        <li>Certain cloud intances may face the <code>Java.lang.NoClassDefFoundError: software/amazon/awssdk/services/ecr/EcrClient</code> error when loading project kDSL versioned settings. This issue is caused by the updated version of Maven: version 3.9.16 does not copy JVM properties into new resolver sessions, and thus cannot evaluate AWS SDK POM’s JDK profiles. We are updating affected TeamCity Cloud instances to address the problem. If you need an urgent workaround, declare the missing libraries directly in <code>.teamcity/pom.xml</code> and reload versioned settings.</li>
    </ul>
    </def>
    <def title="Implemented features" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96812"><b>TW-96812</b></a> — Support Maven 4</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104826"><b>TW-104826</b></a> — Show all YAML editor problems in one list</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105200"><b>TW-105200</b></a> — Distributed Caching, phase 1: the base support for a shared store and the first caches</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96574"><b>TW-96574</b></a> — Build Overview Tab UX improvements</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100301"><b>TW-100301</b></a> — Support any runners (classic) in Pipeline Jobs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-84312"><b>TW-84312</b></a> — Matrix builds: Allow to exclude parameter combinations/ run subset of matrix parameters</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100636"><b>TW-100636</b></a> — Support execution timeouts for Pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102418"><b>TW-102418</b></a> — Automatic security patch installation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98463"><b>TW-98463</b></a> — Support Gradle isolated projects feature</li>
        </ul>
    </def>
    <def title="Minor improvements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105814"><b>TW-105814</b></a> — Address CVE-2026-114938 in TeamCity Java runtimes</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95092"><b>TW-95092</b></a> — Merge runners: support Python runner in pipeline jobs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102167"><b>TW-102167</b></a> — Cache Artifacts Metadata with Redis (for a multi-node setup)</li>
        </ul>
    </def>
    <def title="Pipeline enhancements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101163"><b>TW-101163</b></a> — TeamCity Pipelines Maven step cannot use project-level Maven Server-Side Settings</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98059"><b>TW-98059</b></a> — Show Pending Changes for Pipelines</li>
        </ul>
    </def>
    <def title="Fixed bugs" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105349"><b>TW-105349</b></a> — Merge Runners: Python: visual editor form lets required fields stay empty</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104869"><b>TW-104869</b></a> — Wrong permissions are checked to show a link to maven settings</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105932"><b>TW-105932</b></a> — Clean-up never starts again after a secondary node takes over the main role while a clean-up is unfinished</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99370"><b>TW-99370</b></a> — Builds stuck in queue with "settings have not been finalized"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105912"><b>TW-105912</b></a> — Kotlin DSL is executed each time during the build settings freeze if build attaches the VCS root with versioned settings w/o checkout rules</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102746"><b>TW-102746</b></a> — Propagate extended Pull Requests branch spec to the whole build chain</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105898"><b>TW-105898</b></a> — A non-numeric or missing agent_pool_id on a cloud image silently moves its agent type to the Default pool</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105669"><b>TW-105669</b></a> — configuration changes in .dist files aren't committed to the central repository</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105875"><b>TW-105875</b></a> — Audit page fails to load after a downgrade if the newer version logged an action type with additional objects</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105518"><b>TW-105518</b></a> — After creating a demo pipeline, its VCS root is selected as existing for the second pipeline</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-84402"><b>TW-84402</b></a> — Impossible to understand if queued build was assigned to specific pool/agent</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105826"><b>TW-105826</b></a> — Wrong VCS branch name is computed for the versioned settings revision in a pull request branch</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105823"><b>TW-105823</b></a> — Wrong upper limit revision is used for a build of a build chain whose checkout rules were changed by the settings freeze</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105784"><b>TW-105784</b></a> — Non-trivial test names ending with empty squared brackets [] result in a new test ID each time when reported</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105668"><b>TW-105668</b></a> — Secondary nodes may skip configuration changes on startup</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105770"><b>TW-105770</b></a> — Artifact download intermittently returns 404 after the artifacts list expires from the distributed cache</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105781"><b>TW-105781</b></a> — Add params dialog is with primary action in the wrong position</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105274"><b>TW-105274</b></a> — Cannot import backup without build configurations: "ProjectsImportException: File with path 'database_dump/build_type' doesn't exist"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103754"><b>TW-103754</b></a> — AI Assistant generates broken TeamCity Cloud documentation links on On-Premises</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103755"><b>TW-103755</b></a> — AI Assistant returns latest documentation links instead of versioned links on On-Premises</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105658"><b>TW-105658</b></a> — Pipelines: validation errors on Save use internal parameter names (scriptFile) instead of YAML keys (filename)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105646"><b>TW-105646</b></a> — Disallow creating a pipeline in the root project</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105679"><b>TW-105679</b></a> — initial checkout fails if key has other that 600 permission</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105621"><b>TW-105621</b></a> — Error can occur on security patches update check</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105316"><b>TW-105316</b></a> — Pipelines: Merge Runners: the step card shows "null" or an empty value when a runner parameter is not set</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105070"><b>TW-105070</b></a> — Pipelines: some values in nested compound options are lost (Docker build: "Path to file must be specified")</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103930"><b>TW-103930</b></a> — Build-scoped tokens are not injected into dynamically generated builds</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105472"><b>TW-105472</b></a> — Empty/corrupted jar on the DSL compile classpath aborts the whole Kotlin DSL generation with ZipException: zip file is empty</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-92927"><b>TW-92927</b></a> — Read only node does not give up CAN_PROCESS_BUILD_MESSAGES responsibility when main node requires an exclusive lock</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105305"><b>TW-105305</b></a> — Agent-side DSL generation starts on an agent running with java 25, but doesn't work on it</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103509"><b>TW-103509</b></a> — Dry-run before settings being applied fails as pom.xml doesn't exist if it is called on the settings creation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104817"><b>TW-104817</b></a> — Add detailed trigger information to "Triggered" field of DSL generator build</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103927"><b>TW-103927</b></a> — DSL Offloading: Agent-Based Compilation Does Not Work If the Server URL in pom.xml Does Not Match</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-72472"><b>TW-72472</b></a> — build running within docker not respecting custom JDK home path setting</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104408"><b>TW-104408</b></a> — PerfMon States Wrong Agent Memory Value</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103626"><b>TW-103626</b></a> — Downloaded artifacts hover popup opens off-screen on the Dependencies tab</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105457"><b>TW-105457</b></a> — Compatible Agents tab hides cloud images with identical names in the same agent pool</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-83617"><b>TW-83617</b></a> — native 7z archive creation and extraction drop file mode bits (zip does not)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103622"><b>TW-103622</b></a> — AI Assistant in TCC returns links to on-prem documentations</li>
        </ul>
    </def>
    <def title="Resolved performance issues" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104996"><b>TW-104996</b></a> — Speedup VCS changes reporting if merge commit merges a branch which does not have a common parent with the existing commits</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-72348"><b>TW-72348</b></a> — Many http threads busy processing agents registration requests</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-49978"><b>TW-49978</b></a> — Slow agents registration (done under global lock and taking database connection form the pool)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-73334"><b>TW-73334</b></a> — Project overview with many builds and branches works slow</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105695"><b>TW-105695</b></a> — Build configuration page: "Failed to start" counter in the build filter dropdown scans up to 50,000 builds and holds HTTP threads for minutes</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105134"><b>TW-105134</b></a> — Calculate queued build estimates on one node and share them through the distributed cache</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105706"><b>TW-105706</b></a> — Pending Changes tab title consumes CPU on build configurations with many branches: every /app/tabs call merges and sorts the whole build history once per active branch</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105779"><b>TW-105779</b></a> — slow cleanup of test name duplicates may slow down the whole cluster</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105685"><b>TW-105685</b></a> — VCS roots without repository state slow down triggers processing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105171"><b>TW-105171</b></a> — Server restarts triggered by Kubernetes liveness probe: all http-nio worker threads block on BuildTypeOrderedBuildsImpl.getSnapshot or on permission recalculation under load; WebSocket close-frame handling prolongs unresponsiveness</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105593"><b>TW-105593</b></a> — Unnecessary repeated fetches into a shared clone when the repository state changes often</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103847"><b>TW-103847</b></a> — Agent-side ls-remote is not scoped to the needed refs, unlike the server side</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-39660"><b>TW-39660</b></a> — 7zip artifact compression is very slow</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105379"><b>TW-105379</b></a> — Unnecessary trigger activation when build configuration in an archived project is restored from VCS</li>
        </ul>
    </def>
    <def title="Security" default-state="collapsed">
        48 security problems have been fixed. To learn more about fixed vulnerabilities directly related to TeamCity, check out our <a href="https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity+Cloud">Security Bulletin</a>.
        <note>Security bulletins are typically published a few days after the release date.</note>
    </def>
</deflist>

## Build 266911, 28 October 2026

### MCP brave mode

Previous updates introduced several [MCP tools](ai-agent-integration.md#TeamCity+MCP) that AI agents can use to interact with TeamCity. Because the `teamcity_pipeline_post`, `teamcity_pipeline_delete`, and `teamcity_rest_post` tools can edit and remove existing entities, they stayed disabled unless [brave mode](ai-agent-integration.md#Safety+Concerns) was explicitly enabled for your instance. In this update, brave mode becomes the default, so your AI agents can use every available MCP tool.

To limit what your agents can do, switch back to safe mode or, as we recommend, issue fine-grained access tokens that control which operations are available to them. See the [](ai-agent-integration.md#Safety+Concerns) section for more information.

### On-agent Kotlin DSL compilation

For projects that run their Kotlin DSL compilation [on build agents](kotlin-dsl.md#DSL+Compilation), you can now select whether TeamCity should use any free build agent or specify an [agent pool](configuring-agent-pools.md) or [k8s executor](kubernetes-executor.md) that should run these tasks.

### Full changelog
{id=changelog-2026.3.2}

<deflist collapsible="true">
    <def title="Implemented features" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102444"><b>TW-102444</b></a> — Allow selecting agent pool or executor for DSL compilation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100277"><b>TW-100277</b></a> — Brave Mode for TeamCity MCP</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101941"><b>TW-101941</b></a> — Further tune CSAT popup appearance conditions</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100318"><b>TW-100318</b></a> — Ask for the pull request owner in TeamCity if we can't match pull request author to any TeamCity user</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97076"><b>TW-97076</b></a> — Revise "Share Feedback" button to use CSAT flow for feedback</li>
        </ul>
    </def>
    <def title="Minor improvements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-79866"><b>TW-79866</b></a> — REST for Compatibles agents page</li>
        </ul>
    </def>
    <def title="Fixed bugs" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103608"><b>TW-103608</b></a> — AI Assistant: OpenAI-compatible provider drops the last URL path segment when the URL has no trailing slash</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105338"><b>TW-105338</b></a> — Deprecate classic (legacy) queries for Vault parameters</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104816"><b>TW-104816</b></a> — Artifact publishing from Windows share fails</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104876"><b>TW-104876</b></a> — On change Security patch installation mode, add a user feedback whether the changes were saved</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104556"><b>TW-104556</b></a> — What's new popup shows outdates information for TeamCity Cloud</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104459"><b>TW-104459</b></a> — Remote run fails with error: "You do not have enough permissions to access VCS modification"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100871"><b>TW-100871</b></a> — Builds fail due to irrelevant git warnings</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-105067"><b>TW-105067</b></a> — Merge runners: Visual editor does not show the defaults of nested runner fields, but the build uses them</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104989"><b>TW-104989</b></a> — Server accepts base clean-up rule changes for read-only build configurations and templates</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104981"><b>TW-104981</b></a> — Unnecessary triggering in unmodified pull request branches after the server restart</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104902"><b>TW-104902</b></a> — Multi-node: build chain stays queued after change collection with temporarily missing dependencies</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104813"><b>TW-104813</b></a> — After server restart, connected cloud agents are not matched back to their instances, so instances with running builds are terminated as idle</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104767"><b>TW-104767</b></a> — Click "Check for updates" on a secondary node doesn't load new security patches</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104602"><b>TW-104602</b></a> — "Show dev panel" button appears when creating a Kubernetes cloud profile</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104595"><b>TW-104595</b></a> — error during commit configuration changes into configuration repository should be consider like failure of executing persist task</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104594"><b>TW-104594</b></a> — Failure during executing persist task created by secondary-node bypasses the settings persist health report</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104529"><b>TW-104529</b></a> — Load settings from VCS and auto-sync do nothing for a project created by its parent's versioned settings</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104499"><b>TW-104499</b></a> — A VCS root with too big body causes errors during the changes collection which block processing of other VCS roots</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104476"><b>TW-104476</b></a> — All agents are reported as compatible with empty runs-on</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104180"><b>TW-104180</b></a> — When an upstream job is reused for a job with parallel tests feature enabled, batches don't receive dependencies to the reused job</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104175"><b>TW-104175</b></a> — Update link from the help dropdown</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103595"><b>TW-103595</b></a> — Dynamic Build Chains: revisions are not synchronised between the Final and the Generator builds</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103336"><b>TW-103336</b></a> — Ignore a build configuration ID alias when the loaded settings also describe the alias target under its current ID</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98904"><b>TW-98904</b></a> — Check for sufficient clickable area of icon buttons in expandable sections</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98419"><b>TW-98419</b></a> — TeamCity provides artifact file with incorrect Content-disposition header format</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-88529"><b>TW-88529</b></a> — Unnecessary flickering on expand of a commit with multiline comment</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-85699"><b>TW-85699</b></a> — Matrix build (and Parallel Tests) does not automatically assign agent to virtual builds.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-59898"><b>TW-59898</b></a> — It's possible to unpause a build even if teamcity.ui.settings.readOnly is set to true</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103264"><b>TW-103264</b></a> — Transient artifact dependency resolution failure after build cancellation and restart</li>
        </ul>
    </def>
    <def title="Resolved performance issues" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104785"><b>TW-104785</b></a> — Loading notification rules might exhaust database connection pool leading to TeamCity outage</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104295"><b>TW-104295</b></a> — Slow revision calculation for checkout rules affecting rarely changed files</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100634"><b>TW-100634</b></a> — Inefficient large files processing when uploading artefacts to TeamCity server</li>
        </ul>
    </def>
    <def title="Security" default-state="collapsed">
        46 security problems have been fixed. To learn more about fixed vulnerabilities directly related to TeamCity, check out our <a href="https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity+Cloud">Security Bulletin</a>.
        <note>Security bulletins are typically published a few days after the release date.</note>
    </def>
</deflist>


## Build 261911, 1 October 2026

### Additional tabs for jobs

The [pipelines](create-and-edit-pipelines.md) run results page now shows additional tabs for a selected job:

* Performance monitor
* [Qodana](qodana.md)
* Custom report tabs
* Allure report
* [Maven](maven.md) build info
* Container info

<img src="pipelines-fullscreen-tabs.png" thumbnail="true" width="706" alt="Pipeline job build result tabs"/>

All tabs except for **Performance monitor** are contextual: they only appear if the selected job performs corresponding actions. For example, the **Container info** tab is shown only for jobs whose steps [run in Docker or Podman containers](job-settings.md#Integrations).

### On-agent DSL compilation

In the [previous update](#DSL+compilation+mode), we have introduced the option to choose whether it's your TeamCity server or individual agents who compile DSL code. Starting from this version, **On a build agent** becomes a default option.

> This change only affects which of the two options is initially selected when you enable project versioned settings, and does not affect any of the existing projects.
>
{style="note"}

### Full changelog
{id=changelog-2026.3.1}

<deflist collapsible="true">
    <def title="Implemented features" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93094"><b>TW-93094</b></a> — Offload Kotlin DSL execution to TeamCity agents</li>
        </ul>
    </def>
    <def title="Pipeline enhancements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100509"><b>TW-100509</b></a> — Support more tabs in Pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103231"><b>TW-103231</b></a> — Build triggers processing is slowed down by the pipeline dependencies parsing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94612"><b>TW-94612</b></a> — Log in to GitHub button not shown during creation a new pipeline after revoking OAuth token without typing the repository name</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99703"><b>TW-99703</b></a> — A pipeline is open in the Favorites when selected in the Projects section</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100140"><b>TW-100140</b></a> — Pipeline dependencies states are not refreshed automatically on pipeline overview chart, while the chain is running</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99580"><b>TW-99580</b></a> — YAML Editor: Folding of YAML might work incorrectly with empty lines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100370"><b>TW-100370</b></a> — Pipelines: VCS Features: Auto-run trigger: Missing Branches/Pull Requests toggles when features are available for the pipeline</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104098"><b>TW-104098</b></a> — Mercurial in pipelines cannot compute revision properly because there are no changes attached to the job</li>
        </ul>
    </def>
    <def title="Fixed bugs" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103778"><b>TW-103778</b></a> — Avatar upload fails with HTTP 400 after servlet multipart migration</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102515"><b>TW-102515</b></a> — Configuration changes aren't committed to the central repository after changing the project's external id</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103899"><b>TW-103899</b></a> — Free Disk Space cleanup should prioritize agent old temp directories before anything else</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103713"><b>TW-103713</b></a> — Pipelines: the "rebuild" option for a pipeline in the custom run dialog does not rebuild the pipeline's jobs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103700"><b>TW-103700</b></a> — Support request doesn't have pre-filled fields if it comes from the Cloud instance</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103737"><b>TW-103737</b></a> — Execution timeout should cause retry of a dependency</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99546"><b>TW-99546</b></a> — Pipeline Step name is not preserved after auto-conversion</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-68300"><b>TW-68300</b></a> — Flaky test display shows tests as flaky if they exist in this project and are flaky in another one</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103766"><b>TW-103766</b></a> — Add DURATION_SECONDS format to Kotlin DSL Charts class</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103813"><b>TW-103813</b></a> — "Investigations Auto-Assigner" plugin may assign flaky test for investigation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102758"><b>TW-102758</b></a> — Param "teamcity.buildQueue.restartBuildAttempts" not respected on virtual builds.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102759"><b>TW-102759</b></a> — "test.item.opened" event is sent just after opening the build Overview with the failed tests (without opening the Tests tab and choosing the test)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102809"><b>TW-102809</b></a> — Unclear "(count=2)" can be sent with the "test.item.opened" and "build.item.opened" events in FUS</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103099"><b>TW-103099</b></a> — Build retry is refused when the failed build is also depended on by an already finished chain</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101675"><b>TW-101675</b></a> — Build-scoped token feature does not override existing secure parameters</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103946"><b>TW-103946</b></a> — Not all Log4j appenders are started prior to adding them to the logging setups</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-88934"><b>TW-88934</b></a> — Build Cache is broken on GCS</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102948"><b>TW-102948</b></a> — Pipeline delete button is unavailable if pipeline versioned settings are stored in yaml</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103632"><b>TW-103632</b></a> — On branch badge, link / noLink colors are swapped</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103602"><b>TW-103602</b></a> — Improve contrast for Versioned Settings page when it's in read-only mode</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103446"><b>TW-103446</b></a> — YAML in branches: can't import yaml from the main branch</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100772"><b>TW-100772</b></a> — DiffView in teamcity UI stopped working on 2026.1 for TFS</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103853"><b>TW-103853</b></a> — Make sure on agent DSL execution uses Maven 3.9 and not just a default one</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103024"><b>TW-103024</b></a> — True-Up license ignores standalone agent licenses when calculating the licensed agent count</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98285"><b>TW-98285</b></a> — "Expand" tooltip blocks the expand sidebar button</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100785"><b>TW-100785</b></a> — Compiling Pipeline YAML schema on UI flattens properties</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104025"><b>TW-104025</b></a> — Visual Studio Build Tools 2026 September update : MSBuildTools not detected</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100643"><b>TW-100643</b></a> — Elasticsearch Search Mode: cannot retry connection if the server was unavailable at startup</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104290"><b>TW-104290</b></a> — TeamCity can skip updating the current project from the versioned settings claiming that the task with the same revision is scheduled</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104024"><b>TW-104024</b></a> — New builds are triggered by +pr:* VCS trigger on closed PRs if PRs on source branches are used and covered by the branchspec</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104029"><b>TW-104029</b></a> — Git commit support may get stuck</li>
        </ul>
    </def>
    <def title="Resolved performance issues" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-104021"><b>TW-104021</b></a> — Limit the number of changes processed by a VCS trigger for a newly detected branch</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103895"><b>TW-103895</b></a> — FakeHttpSession objects leak in case of continuous authentication with help of Basic auth and auth token as a password</li>
        </ul>
    </def>
    <def title="Security" default-state="collapsed">
        56 security problems have been fixed. To learn more about fixed vulnerabilities directly related to TeamCity, check out our <a href="https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity+Cloud">Security Bulletin</a>.
        <note>Security bulletins are typically published a few days after the release date.</note>
    </def>
</deflist>


## Build 256393, 2 September 2026

### Pipeline enhancements
{id="pipeline-enhancements-2026-2-3-overview"}

#### General availability

With this release, pipelines leave the EAP: they are now generally available on both TeamCity Cloud and On-Premises, for projects of any size and complexity.

Pipeline development does not stop here — see our [roadmap](pipelines-roadmap.md) for what's next.

#### Debug jobs

You can now [test a single pipeline job](create-and-edit-pipelines.md#Debug+Jobs) without triggering the whole pipeline. Open a job's ellipsis menu and choose **Debug** — TeamCity runs just that job (and anything it depends on) with its current settings, complete with a live build log and terminal access to the agent that picked it up.

<img src="debug-jobs.png" width="706" alt="Debug jobs"/>

#### Improved branch handling

Pipelines are now better equipped to [work with feature branches](pipeline-settings.md#Feature+Branches): in edit mode, you can switch between different repository branches and design unique workflows for each of them.

<img src="pipelines-edit-mode-branch-selector.png" width="706" alt="Branch selector in edit mode"/>

In addition, TeamCity now handles protected branches correctly. An attempt to commit edits made in the UI to a protected branch now results in a clear warning, and a suggestion to save the updated .yml file to another branch.


#### Run through failures

When setting up [job dependencies](job-settings.md#Dependencies), you can now enable **Run job even if upstream fails** so a job keeps running even when the upstream job it depends on fails, instead of being automatically canceled.



#### Promote pipeline runs

**Promote** — the button that triggers the downstream part of a [build chain](build-chain.md) from an older, already-finished build — now works for pipelines, not just build configurations.

<img src="promote-pipeline-run.png" width="706" alt="Promote pipeline run"/>


#### Unbound pipelines

You can now [create pipelines](create-and-edit-pipelines.md) without VCS roots attached. Previously, this option was only available for build configurations. Choose the “Without repository” option when creating a pipeline to create a custom workflow that does not check out any remote sources.

#### Amazon ECR support

Pipelines and jobs now show parent project [Amazon ECR connections](pipeline-settings.md#Integrations) under their **Integrations** sections.

<img src="pipelines-ecr.png" width="706" alt="ECR connections in pipelines" thumbnail="true"/>

#### Project parameter inheritance

Pipelines can now access all parameters owned by their parent projects.


### TeamCity AI

#### AI Assistant

You're no longer limited to the built-in JetBrains AI: AI Assistant now supports [bring your own key (BYOK)](ai-assistant.md#Providers), letting you connect it to a third-party AI provider your organization already has access to. 

<img src="aia-anthropic.png" width="706" thumbnail="true" alt="AI Assistant using Anthropic models"/>

In addition, AI Assistant now ships with local documentation sources, which makes it more accurate and less prone to hallucinations. You can also use it for questions related to pipelines.

#### MCP improvements

[TeamCity's MCP server](ai-agent-integration.md#TeamCity+MCP) now exposes three new tools for managing [pipelines](create-and-edit-pipelines.md) — retrieve, edit, or delete them straight from your AI agent. You can also connect using OAuth instead of pre-configuring a personal access token.

<img src="air-mcp-oauth.png" width="706" alt="OAuth authentication for TeamCity MCP"/>


### GitHub pull requests

The [Pull Requests](pull-requests.md#GitHub+Pull+Requests) build feature can now match pull requests by their source branch instead of their branch reference. This lets TeamCity recognize separate pull requests in different repositories as related changes and build them together in the same build chain, even when GitHub assigns them different pull request numbers.


### DSL compilation mode

You can now choose where TeamCity compiles versioned DSL settings: [on the server or build agents](kotlin-dsl.md#DSL+Compilation).

<img src="dsl-compilation-modes.png" width="706" thumbnail="true" alt="DSL compilation mode settings"/>


### Full changelog
{id=changelog-2026.2.3}

<deflist collapsible="true">
    <def title="Implemented features" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101074"><b>TW-101074</b></a> — Introduce BYOK option for AI Assistant</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-41074"><b>TW-41074</b></a> — Build time estimation should account for difference in parameters</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-89540"><b>TW-89540</b></a> — UX improvements to the Build overview filters</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100910"><b>TW-100910</b></a> — Stop relying on the pull request specific branches in GitHub pull requests support</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101737"><b>TW-101737</b></a> — Support Amazon ECR in Pipelines (YAML-only)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100323"><b>TW-100323</b></a> — Branch-based pipeline editing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-88505"><b>TW-88505</b></a> — Make search on the Dependencies tab search for dependencies by build configuration id</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100703"><b>TW-100703</b></a> — "Run job even if upstream fails” option for a job</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-80371"><b>TW-80371</b></a> — Plugin for reporting issues from TeamCity directly</li>
        </ul>
    </def>
    <def title="Minor improvements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-60136"><b>TW-60136</b></a> — Projects import: import access tokens when users are imported</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100065"><b>TW-100065</b></a> — Extended permission handling in the OAuth PKCE server flow</li>
        </ul>
    </def>
    <def title="Pipeline enhancements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101557"><b>TW-101557</b></a> — Wrong "N/A" build number shown for reused job runs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100173"><b>TW-100173</b></a> — Numeric parameters from pipeline DSL cannot be parsed in YAML, visual editor blocked</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102358"><b>TW-102358</b></a> — Pipeline artifacts are not published after rerun</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96698"><b>TW-96698</b></a> — Parent project of a pipeline can be deleted without warning</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98041"><b>TW-98041</b></a> — Creation flow suggests "without repository" option, if the user is not logged into any of existing connections</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102161"><b>TW-102161</b></a> — Pipelines: Checkout Dir is set to default folder for SSH URL's added via "Add Any Url" or for http links with trailing slash</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102025"><b>TW-102025</b></a> — Pipelines: YAML: No autocomplete inside repository object in YAML editor</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102548"><b>TW-102548</b></a> — "Copy message/link to message" not working in Pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98117"><b>TW-98117</b></a> — Add "Analyze it" button for the pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95025"><b>TW-95025</b></a> — Do not apply hard wrapping for long commands in YAML</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100279"><b>TW-100279</b></a> — Support of Pipelines in TeamCity MCP</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98182"><b>TW-98182</b></a> — AI Assistant: features for TeamCity Pipelines General Availability</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99591"><b>TW-99591</b></a> — Open Pipeline settings in UI may take long time</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100237"><b>TW-100237</b></a> — Successful job is shown for "Failed to start" pipelines with dependencies</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96749"><b>TW-96749</b></a> — AI Assistant doesn't answer correctly questions about pipelines setup</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96859"><b>TW-96859</b></a> — Provide a way to pass the context about the pipelines</li>
        </ul>
    </def>
    <def title="Fixed bugs" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102461"><b>TW-102461</b></a> — Qodana fails with a generated secure token</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95135"><b>TW-95135</b></a> — Delay "The first build error occurs" notification, if Test retry support is enabled</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-88948"><b>TW-88948</b></a> — Color Contrast for Warning and Error Rows in Build Logs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101147"><b>TW-101147</b></a> — Updating git repository mirror on the agent fails with  the "fatal: unable to write new packed-refs"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102266"><b>TW-102266</b></a> — YAML in branches: UI tries to read settings from the initial commit</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-79997"><b>TW-79997</b></a> — Do not report "Failed to publish artifacts" error, if creating artifacts archive was canceled</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102539"><b>TW-102539</b></a> — Build cancellation comment displayed as java class name in case of AgentIsUpgradingException</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102260"><b>TW-102260</b></a> — After committing to the new branch we should select that branch in the editor</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93809"><b>TW-93809</b></a> — Checkout failure on agent if symlinks in the checkout directory point to an non-existing folder</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-20071"><b>TW-20071</b></a> — A user without "View user profile" permission can get user's roles</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-72903"><b>TW-72903</b></a> — sbt: cannot run sbt quoted commands/tasks with spaces</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98036"><b>TW-98036</b></a> — Commit status publisher reports failure for a composite build, when its dependency with "support test retry" is still running</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102213"><b>TW-102213</b></a> — Slack notifier breadcrumbs point to auto-generated virtual build configurations</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102160"><b>TW-102160</b></a> — Use `x-token-auth` as default username for BitBucket Cloud OAuth tokens</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102349"><b>TW-102349</b></a> — Copy Build Step dialog lists only the first directly-assigned role project as a copy target (2026.1.1 regression)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102867"><b>TW-102867</b></a> — Personal Access Tokens: handle state when no projects are yet available to the user</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102774"><b>TW-102774</b></a> — Build may not stop while preprocessing/packing artifacts</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100955"><b>TW-100955</b></a> — Favorite Projects page: archived sub-projects of favorited parent appear in extra "N Archived Projects" section</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-92085"><b>TW-92085</b></a> — Overview header: "Open terminal" is suggested for local agents</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102598"><b>TW-102598</b></a> — Builds in old branches are triggered after changing the branch filter of the build configuration</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102818"><b>TW-102818</b></a> — Switching between pipeline and its job builds results in empty Changes or Parameters tab being displayed</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102527"><b>TW-102527</b></a> — Welcome and What's new popups are shown after upgrade from major release to its bugfix</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103348"><b>TW-103348</b></a> — Sandbox is not disabled properly in DSL on agent execution mode</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103113"><b>TW-103113</b></a> — Pipeline editor initializes branch-scoped redux state before resolving settings storage</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101578"><b>TW-101578</b></a> — Flickering of "Showing..." on Pipeline overview</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101662"><b>TW-101662</b></a> — Configuration below gets into the loader area from the top one on "Expand all"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101678"><b>TW-101678</b></a> — Two "Search" icons are displayed in Dependencies tab, one of them disappear with flickering</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103131"><b>TW-103131</b></a> — Fix the illustration for the YAML empty state</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103318"><b>TW-103318</b></a> — DslGeneratorContextController should generate security options w/o enabled sandbox</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103395"><b>TW-103395</b></a> — When the pre-existing branch was removed respond with empty yaml</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103405"><b>TW-103405</b></a> — teamcity.search.history_age property breaks build indexing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101564"><b>TW-101564</b></a> — Pipelines Existing VCS Root Name Not Displayed When Attaching It To a Pipeline</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96489"><b>TW-96489</b></a> — Failed to publish artifacts: java.lang.OutOfMemoryError: Java heap space</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103187"><b>TW-103187</b></a> — Composite finishes SUCCESS when a running dependency is canceled after its retries run out</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100753"><b>TW-100753</b></a> — Heartbeat thread can't recover after DB communication failure</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102580"><b>TW-102580</b></a> — Running icons are visible above the panel on the pipeline page</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102357"><b>TW-102357</b></a> — Make the branch name clickable on the pipeline view</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101975"><b>TW-101975</b></a> — Pipelines: numeric runner fields fail to render — "No applicable renderer found" (e.g. SSH Upload: Port, Timeout)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100466"><b>TW-100466</b></a> — Unexpected skipping of dependency builds in TeamCity build chains (skipQueuedBuild service message)</li>
        </ul>
    </def>
    <def title="Resolved performance issues" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102476"><b>TW-102476</b></a> — Memory Leak and Tab Crashes on TeamCity Agent Pages in Firefox and Chromium</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102494"><b>TW-102494</b></a> — Long running cleanup of old node events</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-76149"><b>TW-76149</b></a> — Maven dependencies resolution can hang on the server leading to hanging builds</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-103119"><b>TW-103119</b></a> — S3 artifact storage sends a Lens availability OPTIONS probe on every artifact upload, even when Lens events are disabled</li>
        </ul>
    </def>
    <def title="Security" default-state="collapsed">
        134 security problems have been fixed. To learn more about fixed vulnerabilities directly related to TeamCity, check out our <a href="https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity+Cloud">Security Bulletin</a>.
        <note>Security bulletins are typically published a few days after the release date.</note>
    </def>
</deflist>

<!--UNCATEGORIZED

Meta Issue

* TW-100716 -- [Bugfix] Pipelines GA in TeamCity On-Premises

Already listed in an earlier release entry of this article (not repeated)

* TW-77267 -- BuildPTRIndexer$BuildTask.beforeExecute consumes CPU in case of a large queue (Performance Problem; already in "## Build 236396, 1 July 2026")
* TW-100645 -- It's not clear TFS is not supported for pipelines (Bug; already in "## Build 245298, 23 July 2026")
* TW-102024 -- Pipelines: Checkout Rules: Checkout rules not respected for pipelines with only main repo (Bug; already in "## Build 245298, 23 July 2026")
* TW-76755 -- Add support for zstd extension in artifact paths (.tar.zst) (Feature; already in "## Build 245298, 23 July 2026")
* TW-96371 -- Add ability to retry a build in place if it is a part of a build chain (Feature; already in "## Build 245298, 23 July 2026")
* TW-96901 -- PR and CPS features are assigned to the old VCS root in case if while VCS root editing a copy was created (Bug; already in "## Build 245298, 23 July 2026")

-->


## Build 245298, 23 July 2026

### Rerun failed chain builds

The **Dependencies** tab of build configuration settings now includes a **Retry settings** group. Enable it to delay a downstream build and automatically retry a failing dependency in place, no need to re-run the entire chain.

<img src="retry-dependency-settings.png" width="706" alt="Rerun failed dependencies"/>

Learn more: [](run-build-chains.md#Re-run+failed+chain+builds)

### PKCE authorization

We’ve added [PKCE OAuth](ai-agent-integration.md#OAuth+Access) authorization for the TeamCity MCP server. You no longer need to manually issue a static user token and pass it to your AI solution. Instead, complete the OAuth flow to authorize access and generate the token automatically.


### Full changelog
{id=changelog-2026.2.2}

<deflist collapsible="true">
    <def title="Implemented features" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96371"><b>TW-96371</b></a> — Add ability to retry a build in place if it is a part of a build chain</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-76755"><b>TW-76755</b></a> — Add support for zstd extension in artifact paths (.tar.zst)</li>
        </ul>
    </def>
    <def title="Minor improvements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101018"><b>TW-101018</b></a> — Add option to suppress Bazel test.log output in TeamCity build log</li>
        </ul>
    </def>
    <def title="Pipeline enhancements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99101"><b>TW-99101</b></a> — Error about the empty required fields are shown even if user doesn't try to save anything</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99143"><b>TW-99143</b></a> — Jumping from Build Log to Problems after finishing a Job can be annoying for users</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96901"><b>TW-96901</b></a> — PR and CPS features are assigned to the old VCS root in case if while VCS root editing a copy was created</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102024"><b>TW-102024</b></a> — Pipelines: Checkout Rules: Checkout rules not respected for pipelines with only main repo</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101545"><b>TW-101545</b></a> — Pipelines without main vcs root do not have branch selector widget</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101426"><b>TW-101426</b></a> — Notifications from Pipelines use a different prefix than regular notifications</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101425"><b>TW-101425</b></a> — Wrong Changes link in Pipeline Email notifications</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101179"><b>TW-101179</b></a> — Branch name is cut to agressively in branch selector on Pipeline overview</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101177"><b>TW-101177</b></a> — Pipelines: The additional repository checkout directory path is not autofilled anymore</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102147"><b>TW-102147</b></a> — Pipelines: TFS repo is in the list for secondary repos in pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100146"><b>TW-100146</b></a> — pipelinesCount FUS metric reports 3x more pipelines than are present on the server</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98856"><b>TW-98856</b></a> — Pipeline defined in DSL without the main VCS root is not able to run</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100714"><b>TW-100714</b></a> — Cloud: "No compatible agent" is shown while waiting for start of JetBrains-hosted agent</li>
        </ul>
    </def>
    <def title="Fixed bugs" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100644"><b>TW-100644</b></a> — GitLab EE webhooks: Error java.lang.IllegalArgumentException: Argument for @NotNull parameter 's' in logs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101049"><b>TW-101049</b></a> — Create Subproject Button in old UI is Broken.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101046"><b>TW-101046</b></a> — Links Not Rendered Properly When Searching For Job Steps in Pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101158"><b>TW-101158</b></a> — Caching proxies might cache stale buildAgent.zip after server upgrade</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98011"><b>TW-98011</b></a> — UI bug that keeps expanding/collapsing tree views</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101234"><b>TW-101234</b></a> — Cannot select log range in new Performance Monitor UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100853"><b>TW-100853</b></a> — Perforce stream branches: child stream changes not collected, commit hook matches 0 VCS root instances for child stream CLs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-102051"><b>TW-102051</b></a> — Upgrade bundled tomcat to 9.0.119</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100758"><b>TW-100758</b></a> — Credentials provided via provideAwsCredentials appear to expire sooner than sessionDuration after upgrade to 2026.1</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101157"><b>TW-101157</b></a> — Cloud: Add script for Self-hosted agent installation to the Agents page</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100479"><b>TW-100479</b></a> — TeamCity builds sporadically fail to perform checkout with Git 2.54.0: unable to find all commit-graph files</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100860"><b>TW-100860</b></a> — Personal builds fail during agent-side checkout when unshelving a Perforce changelist that contains files opened exclusively</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101362"><b>TW-101362</b></a> — Artifact uploads to our S3 storage fail: @NotNull method jetbrains/buildServer/artifacts/s3/S3Util.getBucketRegion must not return null</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101394"><b>TW-101394</b></a> — Connection to uploads is prohibited by node restrictions from not-readonly secondary node</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101336"><b>TW-101336</b></a> — If pop-up is closed during the "Collecting diagnostic data" stage, it doesn't appear again</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95420"><b>TW-95420</b></a> — Wrong test results are reported and test count varies from build to build without any changes when running test assemblies in parallel</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99933"><b>TW-99933</b></a> — Installation of bundled Maven in TeamCity server in docker fails with "java.nio.file.ReadOnlyFileSystemException"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97226"><b>TW-97226</b></a> — Builds skipped using partial chain execution are reported as failed to GitHub by commit status publisher build feature</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101333"><b>TW-101333</b></a> — Comparison method violates its general contract! in BuildPromotionProblems.getBuildProblemsFromDB</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100645"><b>TW-100645</b></a> — It's not clear TFS is not supported for pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101613"><b>TW-101613</b></a> — Oauth tokens are broken in imported VCS roots</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101661"><b>TW-101661</b></a> — "Select" build configuration/pipeline on Git History tab doesn't work</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101354"><b>TW-101354</b></a> — Build cache build feature doesn't work with Artifact lazy processing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101256"><b>TW-101256</b></a> — Remove duplicated react-ui assembly logic</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99497"><b>TW-99497</b></a> — Committing settings into the global repository may get stuck</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101516"><b>TW-101516</b></a> — Cannot login to GitHub from GitHub App connection after project import</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95820"><b>TW-95820</b></a> — Incorrect redirect to Built-in Server after PKCE Auth flow if non-default port is used</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101772"><b>TW-101772</b></a> — On opening, the Investigation dialog should show existing investigation info based on the current context project</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101733"><b>TW-101733</b></a> — Complete YAML schema flattens all runners properties</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101607"><b>TW-101607</b></a> — Podman support for the Docker build step</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101285"><b>TW-101285</b></a> — Add ai-assistant-plugin and mcp plugin to the TeamCity external-repos</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101340"><b>TW-101340</b></a> — "Connect AI Assistant to TeamCity?" popup shown on every start of IDEA</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101373"><b>TW-101373</b></a> — Slash ("/") in S3 path prefix leads to signature mismatch</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-79701"><b>TW-79701</b></a> — Build hangs without any message ("InvalidRunningBuildException: Unauthorized access to build with id" in the agent log)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101551"><b>TW-101551</b></a> — MessagesController (/app/messages): return 404 instead of 500 when build is not found</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101585"><b>TW-101585</b></a> — Pipeline YAML editor: non-existing job dependency in object (files:) form is not flagged as invalid</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-92799"><b>TW-92799</b></a> — Limited access tokens: Not all permissions can be assigned</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-76904"><b>TW-76904</b></a> — Limited access tokens: add "Change build source code with a custom patch" permission so that users can run personal builds</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101460"><b>TW-101460</b></a> — build isn't retrying if it's assigned to the secondary node</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100762"><b>TW-100762</b></a> — TeamCity Build Pipeline No longer working in 2026.1</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100525"><b>TW-100525</b></a> — Exception during the start of the TeamCity server secondary node</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-90348"><b>TW-90348</b></a> — Builds that require approval are hidden by default</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101044"><b>TW-101044</b></a> — teamcity_rest_get: nested locator dimensions incorrectly detected as outer pagination</li>
        </ul>
    </def>
    <def title="Resolved performance issues" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100746"><b>TW-100746</b></a> — "Artifacts storage" page loading is slow</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99694"><b>TW-99694</b></a> — Avoid running Git prune before each fetch operation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101463"><b>TW-101463</b></a> — Audit REST requests always scan the entire audit history potentially occupying too much memory if there is no selective filtering</li>
        </ul>
    </def>
    <def title="Security" default-state="collapsed">
        33 security problems have been fixed. To learn more about fixed vulnerabilities directly related to TeamCity, check out our <a href="https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity+Cloud">Security Bulletin</a>.
        <note>Security bulletins are typically published a few days after the release date.</note>
    </def>
</deflist>

<!--UNCATEGORIZED

Meta Issue

* TW-100686 -- [Bugfix] Pipelines GA in TeamCity Cloud

Question

* TW-91554 -- Is this expected behavior when using Elasticsearch: "Error while deleting build ..., deleted 0/97 docs."

Internal (bracketed prefix, not disclosed)

* TW-100223 -- [devenv] implement up-to-date checks in teamcity-maven-plugin

-->







## Build 236396, 1 July 2026

TeamCity Cloud is entering a new phase with smaller, more frequent updates. Rather than following the TeamCity On-Premises release schedule, it will now ship improvements on a faster cadence. This means you will get fixes, performance enhancements, and requested changes sooner.

While this release does not introduce major new features, it delivers more than 70 fixes and minor improvements. See the Full changelog section for the complete list of changes.


### Full changelog
{id=changelog-2026.2.1}

<deflist collapsible="true">
    <def title="Minor improvements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100964"><b>TW-100964</b></a> — Update Performance Monitor plugin UI to match Ring UI design system</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-55009"><b>TW-55009</b></a> — Projects import: preserve ids on importing to empty server, make a clear warn that ids are changed when they do</li>
        </ul>
    </def>
    <def title="Pipeline enhancements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100299"><b>TW-100299</b></a> — Show the Performance Monitor tab for jobs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94605"><b>TW-94605</b></a> — "Unmet requirements: exists:" for incompatible agents instead of clear description</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99890"><b>TW-99890</b></a> — Horizontal sidebar behaviour is unclear and unstable</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98233"><b>TW-98233</b></a> — NPM integration has unnesasary text and jumps</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99808"><b>TW-99808</b></a> — Build features UI: placeholder in the search field refers to non-existing items</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99369"><b>TW-99369</b></a> — Pipeline YAML Editor: incorrect error count + misaligned error view</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100427"><b>TW-100427</b></a> — Edit Repository: CSP and PR toggles are available for Any Git Repo with auth type - Anonymous</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96418"><b>TW-96418</b></a> — Pipeline integrations: bring the "Test connection" back</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95617"><b>TW-95617</b></a> — Pipeline yaml parse error should contain location in the yaml</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97441"><b>TW-97441</b></a> — Agent Requirement: RAM Amount condition doesn't work</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100917"><b>TW-100917</b></a> — Adding tags to a pipeline leads to "Error while loading data", the pipeline is inaccessible</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100374"><b>TW-100374</b></a> — Edit Repository: Missing CSP status in the repository component description</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94668"><b>TW-94668</b></a> — Pipeline is broken after project copying</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99711"><b>TW-99711</b></a> — An empty Repository entity is created if the user switches from the pipeline setting to the Admin area</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93400"><b>TW-93400</b></a> — Highlight repository names by exact match, not by symbols</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99898"><b>TW-99898</b></a> — Pipeline steps description isn't aligned with steps if docker file is used in some of the steps</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100226"><b>TW-100226</b></a> — Do not show the text about DSL inconsistency from the DSL tab of pipelines stored in YAML</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99293"><b>TW-99293</b></a> — POM location is in the Advanced Maven settings for pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96700"><b>TW-96700</b></a> — Cannot create Pipeline, if there is a Build configuration with the same name on the same project level</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99693"><b>TW-99693</b></a> — Broken build if reusing a pipeline with failed jobs in a build chain</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100160"><b>TW-100160</b></a> — Show all inherited pipeline parameters by default</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99861"><b>TW-99861</b></a> — Limit Job Id and Job name length</li>
        </ul>
    </def>
    <def title="Fixed bugs" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100761"><b>TW-100761</b></a> — Perforce failing on newlines in changelist description</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100545"><b>TW-100545</b></a> — Do not shutdown docker compose right on build interruption, as it prevents 'always running' steps from proper execution</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97638"><b>TW-97638</b></a> — Stop build command from the server may cancel the step set to be always executed</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-43738"><b>TW-43738</b></a> — Allow Run Custom Build dialog to be resized (to show long values in drop-downs)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100713"><b>TW-100713</b></a> — Build cannot resolve dep. parameters, if it has optional artifact dependency on another skipped conditional dependency</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96778"><b>TW-96778</b></a> — No "Log in" next to the newly created connection in the dropdown</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96205"><b>TW-96205</b></a> — AWS SDK2: remove "(SDK Attempt Count: 1)" from the errors, return back the error code and service name</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100707"><b>TW-100707</b></a> — CONNECT: 401 on access to K8s via proxy with login and password</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94724"><b>TW-94724</b></a> — Creation flow: repository description is always absent for the connections</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-87045"><b>TW-87045</b></a> — No reaction after activation of the security patch (it is unclear whether the installation has actually started)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-92752"><b>TW-92752</b></a> — “Store password and API tokens outside of VCS” gets hidden when you disable UI-managed project settings.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99648"><b>TW-99648</b></a> — Using the Filter button on Change Log tab of Versioned Settings leads to 403 CRSF error</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99122"><b>TW-99122</b></a> — Perforce shelve trigger starts a build on excluded stream if feature branches support is disabled</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100650"><b>TW-100650</b></a> — VCS trigger doesn't trigger build on empty branch</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-92837"><b>TW-92837</b></a> — Free Disk Space should be able to delete volumes of docker builder</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98678"><b>TW-98678</b></a> — Failed DSL compilation due to invalid cache after moving a Perforce label</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100234"><b>TW-100234</b></a> — Failed to resolve artifact dependency in multinode setup with external artifact storage</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100476"><b>TW-100476</b></a> — All compatible agents are outdated and cannot be upgraded” is shown even though some agents are currently undergoing the upgrade process</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95156"><b>TW-95156</b></a> — Deadlock on attempt to save data to test_metadata table</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100169"><b>TW-100169</b></a> — Artifact is missing from the TeamCity web UI while existing in the external storage</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95958"><b>TW-95958</b></a> — TCP Run in Docker: Docker Image autocomplete prioritizes loose substring matches over prefix</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100305"><b>TW-100305</b></a> — The Add Step dialog is not switched automatically to "All" when searching</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100620"><b>TW-100620</b></a> — "Force virtual host addressing" checkbox doesn't work</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100745"><b>TW-100745</b></a> — Cloud Image can't be moved to a pool not containing the project that contains this image.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100891"><b>TW-100891</b></a> — Dorm: Canceled build without agent cannot be displayed: "You do not have enough permissions to view requested agent pool"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100946"><b>TW-100946</b></a> — .NET builds with qualifier agent requirements starting with "Exists=&gt;" cannot find compatible agents if there are incompatible agents in the same pool</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101089"><b>TW-101089</b></a> — Lots of duplicate entry errors on attempt to store a metric id to the dictionary table</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100761"><b>TW-100761</b></a> — Perforce failing on newlines in changelist description</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-78597"><b>TW-78597</b></a> — Agent alternate IP address ignored by TeamCity</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99613"><b>TW-99613</b></a> — Working better with non-default branches using MCP</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101033"><b>TW-101033</b></a> — Cleanup of build type groups can fail with an unknown error</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100760"><b>TW-100760</b></a> — Rake build steps are broken (plugin is damaged)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100744"><b>TW-100744</b></a> — Authorize virtual agents action should validate agent pool for cloud agents</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100212"><b>TW-100212</b></a> — [S3] Uploads fail with 403 status code</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100985"><b>TW-100985</b></a> — Build-scoped tokens UX: add descriptions and docs link</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100573"><b>TW-100573</b></a> — Properties for key preserving on rotation (time.min and time.days) are not working</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100962"><b>TW-100962</b></a> — TeamCity cleanup does not remove cancelled multi-node tasks</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97236"><b>TW-97236</b></a> — Creation flow: handle Unauthorized exception in the UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100377"><b>TW-100377</b></a> — Excessive `/user` calls during repository listing in BitBucket Cloud connection</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96422"><b>TW-96422</b></a> — Provide more information about the origin of the TeamCity server workspaces</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99396"><b>TW-99396</b></a> — IndexOutOfBoundsException in org.jetbrains.teamcity.fus.client.events.TeamCityListener</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99974"><b>TW-99974</b></a> — Mark test ignored if it was interrupted and parent block gets closed</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99340"><b>TW-99340</b></a> — Messages "Agent will upgrade" and "Agent can't be upgraded automatically" can be shown at the same time</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101176"><b>TW-101176</b></a> — Incorrect "mcpClientToolName" sent to FUS during connection to MCP with Gemini, Copilot and some other tools</li>
        </ul>
    </def>
    <def title="Resolved performance issues" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100646"><b>TW-100646</b></a> — Project import loads the whole custom_data_body table</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100629"><b>TW-100629</b></a> — Saving settings on Windows can be slow</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100864"><b>TW-100864</b></a> — Repeating changes collection operations holds a reference to a previous operation via '$0'</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97758"><b>TW-97758</b></a> — Add a primary key to the ignored_tests table to help improve performance of DB replication</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-77267"><b>TW-77267</b></a> — BuildPTRIndexer$BuildTask.beforeExecute consumes CPU in case of a large queue</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98141"><b>TW-98141</b></a> — PageExtensionsInterceptor is called for non-WEB POST requests</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100723"><b>TW-100723</b></a> — Calculation of unprocessed node events takes a lot of time</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100562"><b>TW-100562</b></a> — Processing of the events blocks on VCS commits cache initialization</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100626"><b>TW-100626</b></a> — Slow loading of VCS leads to UI slowness</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100647"><b>TW-100647</b></a> — Server cleanup duration ~3x regression on SQL Server after 2025.11.3 upgrade</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100970"><b>TW-100970</b></a> — Too big thread name with lots of "commit" strings</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97583"><b>TW-97583</b></a> — Duplicated IDs in the where clause of the SQL query can cause the PostgreSQL planner to switch to a full table scan</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-101005"><b>TW-101005</b></a> — Avoid loading the entire VCS root DAG of commits in memory</li>
        </ul>
    </def>
    <def title="Security" default-state="collapsed">
        Ten security problems have been fixed. To learn more about fixed vulnerabilities directly related to TeamCity, check out our <a href="https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity+Cloud">Security Bulletin</a>.
        <note>Security bulletins are typically published a few days after the release date.</note>
    </def>
</deflist>




## Build 222577, 5 June 2026


### Java 21 migration

TeamCity server and build agents no longer support Java versions older than Java 21. See this article for upgrade instructions: [](java-21.md).

> This requirement only defines the Java version needed for the server and agents to start successfully; it does not restrict the Java versions your TeamCity projects can build, test, or deploy against.

### TeamCity CLI

This update adds a new way to work with your TeamCity instances: TeamCity CLI. Alongside the browser-based UI and the extensive [REST API](https://www.jetbrains.com/help/teamcity/rest/teamcity-rest-api-documentation.html), you can now use a command-line tool to interact with TeamCity directly from the terminal.

Install the CLI on any machine to check build statuses, start new builds, investigate failures, and handle many other routine tasks without leaving the command line.

<img src="showcase.gif" alt="TeamCity CLI in action" border-effect="rounded"/>

[Learn more...](teamcity-cli.md)


### Integration with AI agents

This update makes it easier to connect AI tools such as chatbots and agentic IDEs to TeamCity. You can choose between two integration options:

* The TeamCity `<server-url>/app/mcp` endpoint provides [MCP tools](ai-agent-integration.md#TeamCity+MCP) that let AI agents interact with TeamCity.
* The TeamCity CLI includes an [agent skill](ai-agent-integration.md#TeamCity+CLI) that helps agents work with TeamCity through terminal commands.

[Learn more...](ai-agent-integration.md)


### Pipeline enhancements

* This version introduces a major enhancement for fully integrating pipelines into your CI/CD workflows: you can now [include them in build chains](pipeline-settings.md#Pipeline+Dependencies). This lets you create fine-grained setups with pipeline-to-pipeline, pipeline-to-configuration, and configuration-to-pipeline dependencies.

    <img src="dk-pipeline-dependency.png" width="706" alt="Pipeline dependency"/>

* We redesigned the build details side panel to include all familiar [Build Results](build-results-page.md) tabs (such as Overview, Build Log, Parameters, and more), giving you a complete view of each build. It now also includes a pipeline/job switch, so you can quickly filter these tabs by job, making pipelines easier to inspect, debug, and troubleshoot.

    <img src="pipelines-job-switch.png" width="706" alt="Pipeline-Job switch in the side panel"/>

* You can now use the [Custom build dialog](running-custom-build.md) that allows you to run pipelines with one-time custom settings.

    <img src="pipelines-run-custom-build.png" width="706" alt="Run build buttons in TeamCity"/>

* Jobs can now use the following build features, previously available only for [build configurations](adding-build-features.md):

    <img src="pipelines-build-features.png" width="706" alt="Build features in pipelines"/>

    * [](build-files-cleaner-swabra.md)
    * [](free-disk-space.md)
    * [](build-cache.md)
    * [](xml-report-processing.md)

* When editing pipeline [**Repositories**](pipeline-settings.md#Repository) settings, you can now add repositories from existing VCS roots owned by this parent project. Previously, the option to reuse a root was only available when you create a new pipeline.

* All pipelines that connect to Git repositories using HTTP credentials support repository options that [allow these pipelines to track pull requests and publish run statuses](pipeline-settings.md#Repository). Previously, these options were available only to pipelines created via a configured TeamCity OAuth connection.

    <img src="pipelines-csp-and-pr.png" width="706" alt="CSP and PR in pipelines"/>

* Pipeline parameters were redesigned to better support pipeline dependencies and provide a more consistent, intuitive model.

    * Jobs no longer define separate input and output parameters. Instead, all job parameters are automatically available to downstream jobs in the same pipeline.
    * Pipeline parameters can now be explicitly marked as input or output, giving you finer control over which values are exposed to downstream configurations and pipelines.
    * Parameters from parent projects no longer need to be imported as they are now automatically available to child pipelines and jobs.

* If a parent project enables its [versioned settings](storing-project-settings-in-version-control.md), pipeline YAML is automatically converted to DSL. Currently, the DSL support in pipelines is limited: changes made via TeamCity UI are displayed on a new **Kotlin DSL** tab, but are not committed automatically and prevent you from running the pipeline. Commit these changes manually to a remote `.kts` file to restore the pipeline's ability to run.

    <img src="pipelines-dsl.png" width="706" alt="DSL in pipelines"/>


### Dynamic build step credentials

The new [](build-scoped-token.md) feature lets your builds securely generate short-lived GitHub access tokens (up to 60 minutes) on the fly. Pass them to build steps as parameters to enable seamless access to repositories.

<img src="dk-build-scoped-token-settings.png" width="706" alt="Main settings"/>

[Learn more...](build-scoped-token.md)


### SSH known hosts

The [SSH Keys](ssh-keys-management.md) page now includes additional options that allow TeamCity to verify VCS providers it connects to, and abort any additional operations if the host's public key does not match any of the known entries.

<img src="ssh-known-hosts.png" width="706" alt="SSH Known hosts"/>

[Learn more...](ssh-keys-management.md#Known+SSH+Hosts)

### Third-party integration enhancements

#### Git

* For security reasons, Git VCS roots no longer support [local and UNC file URLs](git.md#Supported+Git+Protocols) by default.

* When choosing the **Shallow clone** [Git checkout policy](git.md#git-checkout-policy), you can now add the `teamcity.git.agent.shallowCloneDepth` and `teamcity.git.agent.submodules.shallowCloneDepth` parameters to set the [`--depth`](https://git-scm.com/docs/git-clone) attribute.

* The [GitLab CE/EE connection](configuring-connections.md#GitLab) now allows you to configure integration with system webhooks. This enhancement allows TeamCity to receive near-instant notifications about new repository changes, as opposed to periodically [polling the repository](project-administrator-guide.md#Collecting+Changes).

* The [](commit-status-publisher.md) build feature now includes the option to set up a custom build configuration name when posting statuses to Git VCS providers (GitHub, GitLab, Bitbucket, and more).

    <img src="csp-custom-build-name.png" width="706" alt="CSP statuses in GitHub"/>

#### Perforce

* When building [Perforce shelved changelists](integrating-teamcity-with-perforce.md#Running+Builds+on+Perforce+Shelved+Files), earlier versions of TeamCity replaced checked-out files with corresponding shelved ones. Starting with this update, TeamCity uses a more sophisticated approach by running `p4 resolve` after unshelving, allowing it to detect and resolve conflicting changes.

  > Due to exclusive UAsset file checkout, this change can negatively affect Unreal Engine projects built in parallel. You can restore the previous behavior by adding the `teamcity.internal.perforce.useUnshelve=false` property to your project or server internal properties.

* You can now specify multiple [shelved changelist IDs](integrating-teamcity-with-perforce.md#Running+Builds+on+Perforce+Shelved+Files) when triggering a custom build for Perforce build configurations.

#### Kubernetes

* Kubernetes [cloud profiles](setting-up-teamcity-for-kubernetes.md#Kubernetes+Cloud+Profile+Configuration) and [connections](configuring-connections.md#Kubernetes) now include settings that allow you to configure outgoing connections behind a proxy.

#### HashiCorp Vault

* The [HashiCorp Vault Connection](hashicorp-vault.md#Set+Up+a+Vault+Connection) now supports authentication via [Google Cloud Platform authentication](https://developer.hashicorp.com/vault/docs/auth/gcp).

#### Jira

* When configuring [connections to on-premises Jira instances](jira.md), you can now choose between authentication via regular username/password credentials or a personal access tokens issued on the issue tracker side.

### Miscellaneous enhancements

* All TeamCity build configurations now automatically record agent hardware usage during builds. This change introduces the following updates:

    * The **PerfMon** build feature is no longer required and has been renamed to **Performance Monitor (Legacy)**.
    * The corresponding tab on the **Build Results** page is now called [Performance Monitor](build-results-page.md#Performance+Monitor+Tab), reflecting that the data is no longer tied to the deprecated feature.
    * A new `teamcity.perfmon.feature.enabled` parameter allows you to disable CPU, disk, and memory usage collection for specific build configurations or projects.


* Users with trial TeamCity Enterprise licenses can now use [](ai-assistant.md).

* The list of available [Get artifacts from...](artifact-dependencies.md#artifact-dep-get-from) options now includes **Build from the same chain** that fails the build if both target and source configuration/pipeline do not belong to the same build chain. Previously, only the **Build from the same chain or last finished** option was available.

* In addition to the existing **Maximum concurrent builds for this build configuration** setting in [general build configuration settings](configuring-general-settings.md#Limit+Number+of+Simultaneously+Running+Builds), the new **If the limit is reached** option lets you choose whether TeamCity should queue excess builds or cancel the oldest running ones to free up capacity.

* We have implemented the [`override.dep.`](use-parameters-in-build-chains.md#Override+parameters+of+upstream+objects) parameter prefix that may completely replace the older `reverse.dep.` syntax in future TeamCity versions. New parameters can resolve parameter references and do not forcibly push edits to configurations/pipelines that do not have matching parameters.

*  The [SAML Authentication](configuring-authentication-settings.md#HTTP+SAML+2.0) plugin is now bundled with TeamCity, so you no longer need to install it separately to enable authentication through external SSO providers.

* We have [improved](https://youtrack.jetbrains.com/issue/TW-98507/) the Gradle version selection logic in our Gradle plugin. This change only adds a few info-level entries to the build logs and introduces no visible behavior changes, but it should improve the plugin’s overall stability.

### Full changelog
{id=changelog-2026.1}

<deflist collapsible="true">
    <def title="Implemented features" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-92756"><b>TW-92756</b></a> — Support of MCP protocol to enable 3rd party integrations</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-82657"><b>TW-82657</b></a> — GitHub App connection: provide dynamic credentials to build steps.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96595"><b>TW-96595</b></a> — Allow to configure system webhooks for self-managed GitLab</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-42994"><b>TW-42994</b></a> — It should be possible to resolve value of reverse.dep.*** parameter in context of the head build</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99633"><b>TW-99633</b></a> — Add preset to create read-only token</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-87288"><b>TW-87288</b></a> — Make the 'Build Name' value in the Parameters description of the Commit Status Publisher configurable</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-77495"><b>TW-77495</b></a> — Perforce Shelve Trigger / Personal Build should run "p4 resolve"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-79126"><b>TW-79126</b></a> — TeamCity Hashicorp Vault Google Cloud auth method</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-77514"><b>TW-77514</b></a> — support unshelving multiple perforce shelves with rest API</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-34709"><b>TW-34709</b></a> — Support for SAML Authentication</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-1858"><b>TW-1858</b></a> — Cancel an obsolete running build if there are more recent changes/queued builds</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-43295"><b>TW-43295</b></a> — Ability to pause build queue via REST api call</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97730"><b>TW-97730</b></a> — Implement "same-chain" artifact dependency option</li>
        </ul>
    </def>
    <def title="Minor improvements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93722"><b>TW-93722</b></a> — Discontinue support for Java versions earlier than 21 on both the server and agent</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93287"><b>TW-93287</b></a> — SLNX Solution support</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-65203"><b>TW-65203</b></a> — Enable virtual host addressing in S3 by default</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93979"><b>TW-93979</b></a> — Migrate bundled AWS-related plugins to SDK v2</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-86630"><b>TW-86630</b></a> — Log the Token Name of the User Access Token when used in requests</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96506"><b>TW-96506</b></a> — Update bundled version of the dotCover Command Line Tools to 2025.1.7 version</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96509"><b>TW-96509</b></a> — Update ReSharper Command Line Tool to 2025.2.3 version</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97421"><b>TW-97421</b></a> — Support AI Assistant in trial Enterprise license</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98507"><b>TW-98507</b></a> — Gradle integration: use the --version command to detect the Gradle version</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98704"><b>TW-98704</b></a> — Gradle integration: get rid of the GradleConnector usage</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98869"><b>TW-98869</b></a> — Gradle integration: use MultiCommandBuildSessionFactory to allow execution of multiple sequential commands in a container</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95056"><b>TW-95056</b></a> — Add a max limit to the disk size of a build configuration parameter</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-79999"><b>TW-79999</b></a> — SakuraUI: Impossible to send a link to the failed test</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94330"><b>TW-94330</b></a> — Add commit date in addition to authored date to Change entity in rest</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98203"><b>TW-98203</b></a> — Add progress to copy/delete operations in artifacts-migration-tool</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96441"><b>TW-96441</b></a> — Add retries for PowerShell detection command</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97738"><b>TW-97738</b></a> — Comments to builds are hardly searchable</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96827"><b>TW-96827</b></a> — Implement batching for the ignored tests</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97332"><b>TW-97332</b></a> — Update default JaCoCo tool version</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97955"><b>TW-97955</b></a> — Add the ability to copy code snippets in the AI Assistant</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96267"><b>TW-96267</b></a> — Make TeamCity agent scripts compatible with Java 24 &amp; 25</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97446"><b>TW-97446</b></a> — Switch to git log command for the build revisions calculation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96384"><b>TW-96384</b></a> — Support configurable Git shallow clone depth (e.g. --depth=2)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96513"><b>TW-96513</b></a> — Update Maven tool to 3.9.11 version</li>
        </ul>
    </def>
    <def title="Pipeline enhancements" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-92582"><b>TW-92582</b></a> — Multi-repo support for pipelines using VCS roots from parent project</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96208"><b>TW-96208</b></a> — Pipeline overview</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98715"><b>TW-98715</b></a> — Add Swabra, free disk space, build cache, xml report processing features to pipeline jobs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99230"><b>TW-99230</b></a> — Support VCS hosting build features configuration in Pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95286"><b>TW-95286</b></a> — Snapshot dependencies for Pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94763"><b>TW-94763</b></a> — Support Pipelines as Kotlin object in DSL</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100134"><b>TW-100134</b></a> — Run custom build for pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95544"><b>TW-95544</b></a> — Merge Pipeline runners: group dotnet commands in UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99770"><b>TW-99770</b></a> — Provide better instructions for MCP for finding build configurations/pipelines related to repository</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99308"><b>TW-99308</b></a> — Pipeline fails to start with "Cannot locate Maven" if bundled maven version was chosen in pipeline (version that exists on server)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97361"><b>TW-97361</b></a> — It's unclear from the UI and docs, where job artifacts will be published</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98149"><b>TW-98149</b></a> — Running a personal pipeline with a broken yaml results in 500 error and a broken pipeline run page</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97481"><b>TW-97481</b></a> — The tooltip on the 'Save' button is hard to read (Pipeline Editing page)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98480"><b>TW-98480</b></a> — Pipeline build runners auto-generate YAML with quotes in boolean values</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97647"><b>TW-97647</b></a> — The popup with actions is not shown for pipeline dependencies</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97010"><b>TW-97010</b></a> — Parameters: Show UI error when trying to override imported parameter on the pipeline level</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96907"><b>TW-96907</b></a> — Import Parameters: Expand name and value text fields in case of multiline input</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96436"><b>TW-96436</b></a> — No confirmation for the 'Cancel run' action</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96280"><b>TW-96280</b></a> — Pipelines investigations: Show in build log opens Problem tab instead</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96162"><b>TW-96162</b></a> — Misplaced VCS root name on Edit repository page for existing VCS root</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95598"><b>TW-95598</b></a> — Order of pipelines steps resets in Editing Job page in UI after saving the changes (the pipeline runs steps in the changed order)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95437"><b>TW-95437</b></a> — TCP Merge: modification of a job output breaks the pipeline with dependencies</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97524"><b>TW-97524</b></a> — Muting test in the selected pipeline doesn't work</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97389"><b>TW-97389</b></a> — No errors about incompatible agents in pipeline settings, if parameter references can't be resolved on the Pipeline level</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98826"><b>TW-98826</b></a> — Problems tree on should correctly display problems from pipeline run</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99146"><b>TW-99146</b></a> — Pipeline editing is broken with no clear reason if there are problems with inherited connections</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99104"><b>TW-99104</b></a> — Pipeline status badge shows "Failed" status and icon instead of "Failed to start"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99105"><b>TW-99105</b></a> — Pipeline cancelation reason is not shown in Pipeline run status badge</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99008"><b>TW-99008</b></a> — Secondary node REST API returns finished build with status FAILURE but empty build problems</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99466"><b>TW-99466</b></a> — "Provide missing secure values" from pipeline-related server health errors should lead to parent project "Tokens"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99249"><b>TW-99249</b></a> — The 'Agent Terminal' button is not displayed on the pipeline run page when parallel tests are used</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98922"><b>TW-98922</b></a> — Click at banner closes the settings panel in Pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99096"><b>TW-99096</b></a> — "Changes since last successful build" is available in pipelines but returns error 400</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98935"><b>TW-98935</b></a> — Edit pipeline indicator is hidden behind the pipeline name</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99383"><b>TW-99383</b></a> — Steps are not disabled in Pipeline Jobs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94636"><b>TW-94636</b></a> — YAML/Visual view is not preserved between pipelines</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98827"><b>TW-98827</b></a> — Tests tree on should correctly display problems from pipeline run</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98974"><b>TW-98974</b></a> — Update the colour of the selected pipeline error state</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97704"><b>TW-97704</b></a> — Jump to the pipeline name in the create pipeline form</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98864"><b>TW-98864</b></a> — Misaligned parameter names in Pipeline settings in Safari</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98769"><b>TW-98769</b></a> — Display dependencies for pipeline runs in the build details</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97367"><b>TW-97367</b></a> — Pipelines use html url for creating new VCS roots from connections</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98237"><b>TW-98237</b></a> — Disabled and disconnected agents are shown as compatible for queued Pipeline Jobs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95622"><b>TW-95622</b></a> — Better handling of cases of incorrect pipelines url openings</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97146"><b>TW-97146</b></a> — Show the dotnet devenv action in the pipeline Editor</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97424"><b>TW-97424</b></a> — 'VCS root not accessible from configuration' error message should be adjusted to take pipelines into account</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97292"><b>TW-97292</b></a> — Collapsed "Outputs" sections for Pipeline jobs shows "Shared files: object Object"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96674"><b>TW-96674</b></a> — Docker/NPM Integration allows saving with empty URL, causing error during job execution</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100111"><b>TW-100111</b></a> — Constant high CPU usage when trying to save pipeline with cyclic dependency in it</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95431"><b>TW-95431</b></a> — Job-level artifacts: impossible to download via the button</li>
        </ul>
    </def>
    <def title="Fixed bugs" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97326"><b>TW-97326</b></a> — Perforce virtual streams: only latest change is detected from two separate submissions</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93185"><b>TW-93185</b></a> — Could not create the main application servlet: ReadOnlyException: Writing to file "/storage/system/pluginData/cloudProfileIdx" is prohibited by TeamCity node restrictions</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94700"><b>TW-94700</b></a> — Improve versioned settings errors health report</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99684"><b>TW-99684</b></a> — It's unclear how to overcome error about inaccessible dependencies in Build configurations</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99821"><b>TW-99821</b></a> — p4 unshelve: running p4 clean may remove undesired files</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100013"><b>TW-100013</b></a> — 'Cannot find a node' error in build VCS changes calculation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99243"><b>TW-99243</b></a> — A failing bootstrap step does not prevent subsequent steps from running</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96398"><b>TW-96398</b></a> — Swabra build feature creates checkout directory snapshot before sources checkout when used with a Bootstrap build step</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95293"><b>TW-95293</b></a> — Dependency build fails to load build settings when the dependency relationship is defined only in a DSL feature branch</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-80432"><b>TW-80432</b></a> — Kubernetes Plugin does not allow to configure proxy to cluster</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-85749"><b>TW-85749</b></a> — Personal patch is not applied for Parallel Tests and Matrix builds virtual dependencies</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99775"><b>TW-99775</b></a> — Adding build type to favorites fails</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95112"><b>TW-95112</b></a> — Rename Docker Repository to Docker Registry</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94020"><b>TW-94020</b></a> — TCP Merge: cloud images are not listed in incompatible agents when the agent is starting</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99275"><b>TW-99275</b></a> — Parameter name disappears when configuring custom agent requirement in Firefox</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99022"><b>TW-99022</b></a> — The bars on the optimization chart are stuck to the top edge</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94106"><b>TW-94106</b></a> — "Save on TeamCity server" button has no feedback</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95358"><b>TW-95358</b></a> — TCP Merge: text area for multi-line script step is too narrow</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97451"><b>TW-97451</b></a> — Change of the value type key case can lead to missing statistic values in the database</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96950"><b>TW-96950</b></a> — VCS root uses SSH keys specified in .ssh/config on the server machine, if "Uploaded key" is selected, but the key is not valid</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98038"><b>TW-98038</b></a> — Inherited S3 storage is inaccessible in subprojects when “Limit build access permissions” is enabled and AWS connection uses IAM Role</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96881"><b>TW-96881</b></a> — Last run deletion leads to empty table with non-functioning links</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-77853"><b>TW-77853</b></a> — Versioned Settings Change Log tab is empty for a user with "View build configuration settings" and without "Edit project" permission</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97745"><b>TW-97745</b></a> — Old artifacts Cleaner cache files remain in data directory, if keepArtifactsNewCache is enabled</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97791"><b>TW-97791</b></a> — Do not show parameter as unresolved when it's used only in step which requires existence of that parameter</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98071"><b>TW-98071</b></a> — Patch for select is added when the parameter is edited via UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96738"><b>TW-96738</b></a> — AWS Connection: old access key is not removed from AWS when using the Rotate Keys button.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95821"><b>TW-95821</b></a> — OAuth authentication doesn't work with default port of Idea Built-in server</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96429"><b>TW-96429</b></a> — Optimize PowerShell detection on Windows by avoiding launching the PowerShell executable when possible</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96434"><b>TW-96434</b></a> — Fix PowerShell detection on Windows for PowerShell Core edition</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97531"><b>TW-97531</b></a> — Cloud instances synchronization thread fails to save some of the cloud instances to the database</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100496"><b>TW-100496</b></a> — Incorrect generated Pre-signed S3 URLs for HEAD method</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-82851"><b>TW-82851</b></a> — Error: No enum constant javax.lang.model.element.Modifier.SEALED while compiling a build</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-77295"><b>TW-77295</b></a> — IntelliJ IDEA projects runner doesn't work if run under java 16 and later: No signature of method: org.codehaus.groovy.tools.RootLoader.getPackage() is applicable for argument types: (java.lang.String)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99919"><b>TW-99919</b></a> — Azure Pat connection: TFS root isn't recognized during build configuration creation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94482"><b>TW-94482</b></a> — "Could not start new instances. Quota exceeded" warning message on cloud image - K8S</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-87567"><b>TW-87567</b></a> — AWS Connections with IAM Roles can't access connections from parent projects</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99407"><b>TW-99407</b></a> — Exception on attempt to finish a build if there are many unresolved output parameters</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100380"><b>TW-100380</b></a> — Test status is shown incorrectly if test runs are sorted by status on the test history page</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100102"><b>TW-100102</b></a> — Build fails with "The build was triggered in the branch ... which does not correspond to any branch monitored by the build VCS roots..." erroneously if it has VCS root attached which is also a settings VCS root in some other project</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-92128"><b>TW-92128</b></a> — Simplify locating thread dumps reported on execution timeout</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98160"><b>TW-98160</b></a> — K8S executor: executor requires a template image to have java installed in /opt/java</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97967"><b>TW-97967</b></a> — K8s executor: requirements via env. variables are incorrectly resolved</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99639"><b>TW-99639</b></a> — Update AI disable feedback</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99267"><b>TW-99267</b></a> — Incorrect parameter resolution for a not yet started build</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99137"><b>TW-99137</b></a> — It's unclear why server was not started, if teamcity-server.sh couldn't find minimal Java</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99604"><b>TW-99604</b></a> — Sakura Agent Page: Miscellaneous section is missing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95473"><b>TW-95473</b></a> — Unrelated projects in the projects popup of the test history page</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-19752"><b>TW-19752</b></a> — VCS root 'Test connection' only shows one failed mapping at a time in Perforce</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99922"><b>TW-99922</b></a> — Azure TFS VCS Root can't connect to repository</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100061"><b>TW-100061</b></a> — Windows Docker images: the dotCover { … } step fails due to non-canonical ACLs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-82689"><b>TW-82689</b></a> — Personal Access Tokens for Jira Server in Jira Integration are not supported</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97024"><b>TW-97024</b></a> — Automatically interrupt long running HTTP requests</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-67712"><b>TW-67712</b></a> — Changing AMI in Amazon Cloud Profile terminates the instances running from old AMI even if they are running the builds</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98671"><b>TW-98671</b></a> — Commit status publisher Build Feature description doesn't show the correct and sufficient information</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93456"><b>TW-93456</b></a> — Matrix builds: Reverse dependencies not resolved in matrix builds</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99640"><b>TW-99640</b></a> — Feedback form is not shown after admin chose the "Keep AI Assistant disabled"</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95465"><b>TW-95465</b></a> — Incorrect link in snapshot dependency in Sakura UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96694"><b>TW-96694</b></a> — Pause Build Queue/Resume Build Queue is missing from classic UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99757"><b>TW-99757</b></a> — Remove the vertical scrollbar</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93396"><b>TW-93396</b></a> — K8S Cloud Profile Windows Pod Template can break</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99478"><b>TW-99478</b></a> — Constant warnings "Failed to find telegraf executable in PATH" in teamcity-agent.log</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95283"><b>TW-95283</b></a> — Perforce: `forceTrust` option from build parameters is ignored in some cases</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97821"><b>TW-97821</b></a> — S3 retry mechanism for error code 0: check all possible scenarios are covered</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96602"><b>TW-96602</b></a> — "Stop build" button partially obscured in classic UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98442"><b>TW-98442</b></a> — Prompt password parameter is provided in encrypted form if a custom value is specified</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95561"><b>TW-95561</b></a> — TCP Steps: "(and 0 more line)" can be shown in the step settings if all the script is visible</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99128"><b>TW-99128</b></a> — Virtual configuration can inherit triggers from the default template</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97951"><b>TW-97951</b></a> — Review the empty states of the main navigation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98197"><b>TW-98197</b></a> — Don’t show CSAT after major update for users who rarely visit the server</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99203"><b>TW-99203</b></a> — Free disk space UI: prefill the default 3gb value for the feature</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-91601"><b>TW-91601</b></a> — Node.js Runner: Build Step Auto-detection suggest a deprecated package for eslint which ends up as a build problem</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98865"><b>TW-98865</b></a> — Remove "Copy link to test" from dropdown for HTTP servers</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-52584"><b>TW-52584</b></a> — Order of SBuild.getFailureReasons() (add timestamp to build problem to allow their sorting)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99023"><b>TW-99023</b></a> — The Log In button is stuck to the left edge</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93063"><b>TW-93063</b></a> — Versioned Settings ignore "custom path" when TeamCity automatically adds ID to requirements set without ID in XML-files.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99075"><b>TW-99075</b></a> — NullPointerException inside assignRolesDialogContent_jsp</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99021"><b>TW-99021</b></a> — Long branch names extend beyond the block</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98176"><b>TW-98176</b></a> — Delete the hardcode of specific version of Node in Node.js runner</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98967"><b>TW-98967</b></a> — Dependency preview state remains when user navigates away</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97394"><b>TW-97394</b></a> — "Copy answer" button is hidden if CSAT is disabled</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97351"><b>TW-97351</b></a> — FUS events can be lost if users click too fast</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96093"><b>TW-96093</b></a> — Benchmark plugin: the benchmark is stuck because the connectivity between created agents and the server cannot be verified</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98092"><b>TW-98092</b></a> — "Repository not found" errors during token refresh</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95159"><b>TW-95159</b></a> — Slack notifier should raise a system problem if it failed to send a message</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98101"><b>TW-98101</b></a> — Show the reaction on copying the code snippets from AI Assistant</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93646"><b>TW-93646</b></a> — "Invalid target pool for image" must not fail whole cloud profile</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98746"><b>TW-98746</b></a> — Create the Kotlin DSL setting for the 'Build Name' value in the Parameters description of the Commit Status Publisher</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97668"><b>TW-97668</b></a> — Some EC2 Launch Templates are missing from the Cloud Image settings</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-91965"><b>TW-91965</b></a> — Reintroduce the Project Pool option on EC2 UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97753"><b>TW-97753</b></a> — Project Change Log shows only 2 pages in Sakura</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95537"><b>TW-95537</b></a> — Broken documentation link for GitHub Enterprise API in GitHub Release build step and commit status publisher settings</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98123"><b>TW-98123</b></a> — Agent temp directories may not be correctly set when running an agent on Java 21</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98622"><b>TW-98622</b></a> — Compare Builds shows the same test in different rows</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94858"><b>TW-94858</b></a> — Kubernetes Cloud Profile image settings are sometimes not available in the web UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-89324"><b>TW-89324</b></a> — KeepArtifactsCleanerCache consumes a lot of disk space</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97344"><b>TW-97344</b></a> — Kubernetes Cloud images: Cannot view image settings for read-only projects</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97337"><b>TW-97337</b></a> — Delete image dialog is empty in K8s cloud profile</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97343"><b>TW-97343</b></a> — Kubernetes cloud images: Do not show "Delete image" link for read-only projects</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97630"><b>TW-97630</b></a> — 400 Status with connection reset</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98113"><b>TW-98113</b></a> — Incorrect link to the queued build page</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97729"><b>TW-97729</b></a> — Builds suitable for reuse are only checked when a shared resource is available</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97259"><b>TW-97259</b></a> — A lot of "Error occurred while parsing frontend analytics events" warning on secondary node logs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98251"><b>TW-98251</b></a> — Don't show the re-encryption health report for after the update</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97318"><b>TW-97318</b></a> — Cryptic error at attempt to create project/configuration from git URL with wrong token</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98252"><b>TW-98252</b></a> — Allow to run re-encryption with the same key, if previous reencryption is marked as successful</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97854"><b>TW-97854</b></a> — Sporadic build-scoped tokens related message in logs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96844"><b>TW-96844</b></a> — Read-only secondary node cannot generate new encryption key</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-78885"><b>TW-78885</b></a> — "Expand all" tests button on Build Overview does not expand them all</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97731"><b>TW-97731</b></a> — Acquire VCS auth token: Unclear error 'Parameter "state" is missing', if browser URL doesn't match server URL</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97874"><b>TW-97874</b></a> — Clicking the link to issues in changes popup does nothing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94894"><b>TW-94894</b></a> — The executor in the StatisticsPublisher class doesn't have a queue limit</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98055"><b>TW-98055</b></a> — Indefinitely running build after Normal Executor RejectedExecutionException</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97896"><b>TW-97896</b></a> — Use git fetch with --no-show-forced-updates option</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94397"><b>TW-94397</b></a> — Jira Integration throws No Content to Map Exception</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98048"><b>TW-98048</b></a> — Fix width for "New Project" button in Firefox</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98073"><b>TW-98073</b></a> — Broken TestName comparator</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97739"><b>TW-97739</b></a> — Jira Cloud status publishing logs messages into the teamcity-server.log</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97345"><b>TW-97345</b></a> — New build creation flow: Create duplicate VCS root from other Repository Url lands the user on the connection creation page</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94572"><b>TW-94572</b></a> — Error "Failed to read "usage-statistics" plugin state" in teamcity-server.log after update to 2025.07</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97094"><b>TW-97094</b></a> — S3 storage: introduction of converters for acl</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-80951"><b>TW-80951</b></a> — Incorrect order of build problems in the new UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-66822"><b>TW-66822</b></a> — Create cloud profile. Unable to set Kubernetes namespace using Magic Wand.</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97582"><b>TW-97582</b></a> — Build Statistics are published in build_data_storage with a delay</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97612"><b>TW-97612</b></a> — Wait time reason displayed as "Other" instead of showing detailed resource/agent info</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-90524"><b>TW-90524</b></a> — Protocol.ResponseProcessCookies - Invalid cookie header</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96021"><b>TW-96021</b></a> — Auto-completion and resolving by hover doesn't work for branch specifications</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95973"><b>TW-95973</b></a> — TCP Run in Docker: Autocomplete hangs on search</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-86142"><b>TW-86142</b></a> — Sakura UI: cannot select text on the Change Log tab on records with merge requests</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96057"><b>TW-96057</b></a> — Run in Docker (Dockerfile): after switching to Path, execution still uses Command-line content</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-95188"><b>TW-95188</b></a> — Do not skip update to revision from VCS if project settings can't be changed via UI</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96954"><b>TW-96954</b></a> — Failed to load build settings from VCS for perforce sparse streams</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96402"><b>TW-96402</b></a> — Blocked output due to artifact preprocessing</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-2209"><b>TW-2209</b></a> — Agent can be outdated with "Some plugins are out of date" message</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97449"><b>TW-97449</b></a> — Wait reasons values with long description value can be lost because of description truncation</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-79391"><b>TW-79391</b></a> — Versioned Settings status is updated on secondary nodes with delay</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96916"><b>TW-96916</b></a> — Plugin build failed with java.lang.ClassNotFoundException</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96926"><b>TW-96926</b></a> — Do not auto-assign mutes/investigations on timed out builds</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94936"><b>TW-94936</b></a> — Changes in settings are not detached from a build configuration without builds in default branch</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97274"><b>TW-97274</b></a> — Slow opening of a custom build dialog in case of a re-run of a build chain with auto-generated builds</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94903"><b>TW-94903</b></a> — Cancelling a build during a checkout may cause 'Cannot read file C:\Users\builduser\.config\jgit\config' failures and corrupted Git mirrors</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96994"><b>TW-96994</b></a> — Start build log blocks for Matrix Builds and Parallel tests with capital letter</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96453"><b>TW-96453</b></a> — Do not allow to add a build chain to the queue if it references an already deleted build promotion</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96899"><b>TW-96899</b></a> — Matrix build feature doesn't respect the max running builds setting</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96781"><b>TW-96781</b></a> — Webhook + Pull Request: strange warning in VCS logs</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96065"><b>TW-96065</b></a> — Hide field "Gradle wrapper path" if "Use gradle wrapper" is disabled</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96833"><b>TW-96833</b></a> — Trigger may trigger builds in branches coming from DSL repository</li>
        </ul>
    </def>
    <def title="Resolved performance issues" default-state="collapsed">
        <ul>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96974"><b>TW-96974</b></a> — Removal of an agent is too slow and holds multiple locks</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98373"><b>TW-98373</b></a> — Copy build step action is hanging (no slow requests on the backend)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-100420"><b>TW-100420</b></a> — VCS modifications cleaner produces slow running queries while removing unreachable commits</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99549"><b>TW-99549</b></a> — Too much memory is consumed by overview controller if VCS problem is reported</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99557"><b>TW-99557</b></a> — Allow controlling the amount of text which we put to VcsException in case of an error</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-99747"><b>TW-99747</b></a> — Potentially unnecessary Git ls-remote operation is performed for every checking for changes</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-88121"><b>TW-88121</b></a> — swagger.json request processing occupies too much memory</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-73554"><b>TW-73554</b></a> — Consider disabling fetching of all of the fields in REST API requests</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98259"><b>TW-98259</b></a> — Unnecessary computations are performed in the CommonBranchSpec probably because of the different order of the pull requests returned by the PullRequests build feature</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98287"><b>TW-98287</b></a> — TeamCity performs fetch with ^refs/tags/*,+refs/*:refs/* refspec as soon as the number of branches in repository reaches 200</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97164"><b>TW-97164</b></a> — The process of versioned settings applying (after a change in repository) produces many status updates for the projects hierarchy</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98341"><b>TW-98341</b></a> — Severe performance issues on agent pages</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98185"><b>TW-98185</b></a> — Should preload build promotions from DB in the SecuredBuildHistory::findEntries method</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-98083"><b>TW-98083</b></a> — Slow removal of a large project tree (slow ProblemMutingServiceImpl.projectRemoved listener)</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97495"><b>TW-97495</b></a> — Open terminal link slows down displaying of the parts of the agent details page because of isLocal agent check</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-94867"><b>TW-94867</b></a> — S3 storage using AWS connection is significanly less performant comparing to static credentials</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97990"><b>TW-97990</b></a> — Forbid direct imports from 'lodash'</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-90056"><b>TW-90056</b></a> — Slow opening of the "Promote build" dialog</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97168"><b>TW-97168</b></a> — High CPU usage due to heavy computations inside PullRequestsBranchSpecsConflict health report</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-97300"><b>TW-97300</b></a> — Big traffic from custom_data table produced by performUptodateCheck method</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-96958"><b>TW-96958</b></a> — Slow app/metrics request (takes minutes) on the secondary nodes because of VirtualAgentsManagerImpl.getStartingAgentsNum</li>
            <li><a href="https://youtrack.jetbrains.com/issue/TW-93850"><b>TW-93850</b></a> — Remove read lock on Git mirror directory in getCurrentState API</li>
        </ul>
    </def>
    <def title="Security" default-state="collapsed">
        21 security problems have been fixed. To learn more about fixed vulnerabilities directly related to TeamCity, check out our <a href="https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity+Cloud">Security Bulletin</a>.
        <note>Security bulletins are typically published a few days after the release date.</note>
    </def>
</deflist>



## Roadmap

See the [TeamCity Roadmap](https://www.jetbrains.com/teamcity/roadmap/#teamcity-roadmap) and [](pipelines-roadmap.md) articles to learn about future updates.


## Update TeamCity Cloud
{instance="tcc"}

JetBrains maintains TeamCity Cloud servers, so no action is needed on your part. During an update, your instance is briefly unavailable. We will notify you beforehand via email.

If you do not see the latest features described here, your instance may not be upgraded yet. [Contact our support team](troubleshooting.md) for assistance.


## Your Feedback Matters

We place a high value on your feedback and encourage you to share your thoughts and suggestions. See this link for more information: [](troubleshooting.md).


