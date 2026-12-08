[//]: # (title: Diagnose the Server with an AI Agent)

<show-structure for="chapter" depth="2"/>

The `teamcity-diagnostics` skill teaches an AI coding agent (for example, Claude Code, Cursor, or Junie) how to investigate performance and stability problems of a self-hosted TeamCity server. The agent works the way a TeamCity support engineer would: it reads the server's logs, thread dumps, metrics, and REST API through [TeamCity CLI](teamcity-cli.md), cross-checks what it finds, and reports the cause with the evidence behind it.

Use the skill when the server is slow or unresponsive, runs out of memory, has a growing build queue, hanging builds or disconnecting agents, or misbehaves after an upgrade or a configuration change. It is also useful for a routine health check of a server that looks fine.

> The skill works only with TeamCity On-Premises servers. TeamCity Cloud does not give users access to server logs, thread dumps, and debug endpoints. To report a problem with a TeamCity Cloud instance, contact [JetBrains support](https://www.jetbrains.com/support/teamcity/).
>
{style="note"}

The skill is open source. You can browse everything the agent reads in the [teamcity-skills](https://github.com/JetBrains/teamcity-skills/tree/main/skills/teamcity-diagnostics) repository.

## What the skill can investigate

The skill covers the following areas. You do not need to pick one: describe the symptom, and the agent chooses where to look.

<table>
<tr>
<td>

Problem

</td>
<td>

What the agent checks

</td>
</tr>
<tr>
<td>

The server or UI is slow, hangs, or uses too much CPU

</td>
<td>

Server metrics, the thread dumps the server saved automatically, slow web requests logged in `teamcity-diagnostics.log`, the HTTP thread pool, and the database connection pool.

</td>
</tr>
<tr>
<td>

Scripts or integrations overload the server

</td>
<td>

Which clients, user agents, users, and access tokens occupy the HTTP threads, and which REST API requests they send.

</td>
</tr>
<tr>
<td>

High memory usage, `OutOfMemoryError`, long garbage collection pauses

</td>
<td>

Heap usage against the `-Xmx` limit, full garbage collections, the JVM code cache, and a class histogram (TeamCity 2026.2 and later, taken only with your approval).

</td>
</tr>
<tr>
<td>

Builds wait in the queue for too long

</td>
<td>

Wait reasons of queued builds, agent compatibility and unmet requirements, agent pools, license limits, cloud profile errors, and the speed of the build queue processing.

</td>
</tr>
<tr>
<td>

One build or build configuration is slow

</td>
<td>

Build stage durations and the build log, to separate the time spent in your build steps from the time TeamCity spends before, between, and after them.

</td>
</tr>
<tr>
<td>

Builds hang, agents lose their connection

</td>
<td>

Hanging builds, agent connection status, agent logs, and agent thread dumps.

</td>
</tr>
<tr>
<td>

Changes are detected late

</td>
<td>

VCS root statuses, server-side Git garbage collection, native Git versus JGit, and the storage the Git caches are on.

</td>
</tr>
<tr>
<td>

The problem started after an upgrade

</td>
<td>

The server's upgrade history from the startup log, the upgrade notes and known issues of the versions involved, and regressions in the [TeamCity issue tracker](https://youtrack.jetbrains.com/issues/TW).

</td>
</tr>
<tr>
<td>

Multi-node setups

</td>
<td>

Each node separately: its logs, metrics, responsibilities, unprocessed events, and settings that do not reach other nodes.

</td>
</tr>
<tr>
<td>

Third-party plugins

</td>
<td>

Plugins that are not bundled with TeamCity, plugins that failed to load, and plugin code in thread dumps and logs.

</td>
</tr>
<tr>
<td>

Corrupted build logs

</td>
<td>

Abnormal server stops and, in multi-node setups, network client caches on the shared data directory.

</td>
</tr>
</table>

Whatever the problem, the agent also runs a short security check in every session:

* whether a newer release fixes security issues in your version;
* whether a [security patch](https://www.jetbrains.com/privacy-security/issues-fixed/?product=TeamCity) for your build is missing;
* whether secure values are protected with a [custom encryption key](teamcity-configuration-and-maintenance.md#encryption-settings).

## How the skill keeps your server safe

The skill is written for production servers that already have a problem, so it avoids anything that could make the situation worse.

* **Read-only by default.** The agent runs every CLI call with `TEAMCITY_RO=1`, so the CLI rejects any request that is not a `GET`, even if the agent makes a mistake.
* **A few diagnostic actions, each only after you agree.** The agent can propose the actions below, and it asks you before each one:
  * switching a [debug logging preset](teamcity-server-logs.md) for one area, and restoring the previous preset afterwards;
  * saving a thread dump series;
  * saving a class histogram;
  * taking a thread dump of a build agent;
  * running read-only commands on a build agent, such as `df` or `grep`, through `teamcity agent exec`;
  * interrupting one long-running HTTP request.
* **No configuration changes.** The agent never changes settings, restarts the server, or triggers, cancels, or re-queues builds. When a fix needs a change, the agent recommends it and leaves it to you. It does not suggest changing internal properties or thread pool sizes on its own, and tells you to confirm such changes with JetBrains support first.
* **No secrets in the output.** The agent redacts values that look like passwords or tokens, and does not download `database.properties` or other configuration files that contain secure values.
* **Nothing leaves your machine without you.** The agent does not upload files or post to the issue tracker. Its tracker searches contain only generic terms such as error messages and class names, never your server names, URLs, or project names.

> Like any context an AI agent works with, the logs and dumps the agent reads are sent to the model provider of your agent. Check that this complies with your organization's policies before you run the skill on a production server.
>
{style="warning"}

## Before you start

You need:

* A self-hosted TeamCity server.
* [TeamCity CLI](teamcity-cli-get-started.md#install), up to date. Run `teamcity --version` to check the installed version.
* An AI coding agent that supports [Agent Skills](https://agentskills.io).
* A TeamCity user with the **System administrator** role. With narrower roles, the agent sees only part of the picture and tells you what it could not check.
* Optionally, the [YouTrack CLI](https://github.com/JetBrains/youtrack-cli). The agent uses it to search the TeamCity issue tracker for known issues and fixes.

### Log in with the required permissions

Most of the data the skill needs requires server-level permissions. The access token the CLI uses must have them, even if your user is a system administrator: a token only has the permissions selected when it was created.

| Permission | Needed for |
|---|---|
| *Manage server installation* | Server logs, thread dumps, debug endpoints, logging presets |
| *View server settings* | Plugins, data directory files, license limits, encryption settings |
| *View usage statistics* | Server metrics |
| *View audit log* | Recent configuration changes |

These permissions are not selected by default when you log in through the browser. Choose one of the following ways to get a token that includes them.

<tabs>
<tab title="Browser login">

1. Run the login command:

   ```Shell
   teamcity auth login --server https://teamcity.example.com
   ```

   Do not add the `--web` flag: it skips the permission list and requests the default permissions only.

2. On the authorization page that opens in your browser, select the four permissions from the table above in addition to the preselected ones.
3. Approve the request.

Browser login tokens expire, so you need to repeat these steps for later sessions.

</tab>
<tab title="Access token">

1. In TeamCity, open your profile, go to **Access Tokens**, and [create a token](configuring-your-user-profile.md#Managing+Access+Tokens) that includes the four permissions from the table above. Set an expiration date that fits your security policy.
2. Log in with this token:

   ```Shell
   teamcity auth login --server https://teamcity.example.com --no-browser
   ```

3. Paste the token when the CLI asks for it.

The CLI stores the token in the system keyring and uses it until it expires.

</tab>
</tabs>

The *Manage server installation* permission also allows restarting the server and changing its settings. The skill never uses it for that, but consider revoking the token when the investigation is over.

You do not need to verify the token yourself: at the start of every session, the agent checks which permissions the token has and tells you which ones are missing.

## Install the skill

<tabs>
<tab title="Claude Code plugin">

The `teamcity-skills` repository is also a Claude Code plugin. Install it to get the diagnostics skill together with the other TeamCity skills:

```Shell
/plugin marketplace add JetBrains/teamcity-skills
/plugin install teamcity@teamcity
```

To update the skills later, update the `teamcity` plugin from the `/plugin` menu.

</tab>
<tab title="Manual">

Copy the `skills/teamcity-diagnostics` folder from the [teamcity-skills](https://github.com/JetBrains/teamcity-skills) repository to the folder where your agent looks for skills. For example, for Claude Code:

```Shell
git clone --depth 1 https://github.com/JetBrains/teamcity-skills.git
cp -r teamcity-skills/skills/teamcity-diagnostics ~/.claude/skills/
```

To make the skill available in one project only, copy it to the `.claude/skills/` folder of that project instead.

To update the skill later, copy the folder again.

</tab>
</tabs>

The skill checks for a newer version of itself at the start of every session and tells you if one is available. It never updates itself.

## Run a diagnosis

Ask your agent to investigate the problem. The agent loads the skill when your request is about the health or performance of a TeamCity server. To load it explicitly in Claude Code, run `/teamcity-diagnostics`.

Describe the problem as you would to a colleague. The more of the following your request includes, the faster the agent gets to the cause:

* the server URL;
* what is wrong, as users see it;
* when it started or happened, with the time zone;
* what changed around that time, such as an upgrade, a new plugin, or a new integration;
* in a multi-node setup, which node is affected, if you know it.

Every session starts with the same checks:

1. The agent confirms which server it talks to, its version, and that it is not a TeamCity Cloud instance.
2. The agent checks the permissions of the CLI token and asks you to log in again if any are missing.
3. The agent runs the security checks.
4. The agent investigates the problem: it downloads the relevant logs and dumps to a local folder, searches them, and compares them with metrics and REST API data.

The agent then reports its findings, with the evidence for each one. It marks which conclusions are measured and which are inferred, and names the data it could not get, such as a log that has already rotated.

### Example requests

```Text
Run a health check of our TeamCity server at https://teamcity.example.com.
```

```Text
Since about 14:00 UTC today, the TeamCity UI takes 20–30 seconds to open
any page. Find out what keeps the server busy.
```

```Text
Builds in the Backend project have been waiting in the queue for up to
30 minutes since this morning, although we have idle agents. Why?
```

```Text
We upgraded TeamCity last Thursday, and since then, the server has been
noticeably slower. Is it a known regression, and is it fixed in a newer
release?
```

```Text
TeamCity picks up new commits in our monorepo with a delay of up to an hour.
Find out why checking for changes is slow.
```

```Text
Running builds keep becoming hanging, and agents disconnect several times
a day. Find the common cause.
```

```Text
The server crashed with OutOfMemoryError last night around 03:00 CET.
What filled the memory?
```

```Text
We changed a build configuration through node-2 an hour ago, but the
main node still shows the old settings. Investigate.
```

## Example: a routine health check

The following example shows what a health check of a small single-node server can find. The user asked the agent to check the server, without describing any problem.

The agent read the server metrics twice, a minute apart, and found the server itself healthy: no queued or hanging builds, low CPU usage, the heap at about a third of its limit, and no busy thread pools. There were no security patches missing, and secure values were encrypted with a custom key. Then it downloaded the server logs and found two things worth acting on.

* **Cloud profiles with invalid credentials.** The server had logged several thousand warnings a day about three AWS cloud profiles whose credentials AWS no longer accepted. Because they were warnings, the server's error count looked clean. The agent also found that TeamCity was repeatedly failing to stop an expired cloud instance as a consequence. It recommended updating or removing the credentials in those profiles.
* **Plugins that failed to load.** The plugin list showed four plugins as not loaded. Instead of reporting them as broken, the agent checked the startup log and found that each was an old copy in the data directory, overridden by a newer version bundled with TeamCity. It reported them as harmless and suggested deleting the old copies to tidy up.

The agent also noted that one connected build agent was not authorized and could not run builds, and listed the data it could not explain without more information.

## Send the findings to JetBrains support

When the agent finds a problem that needs JetBrains support, it offers to collect the evidence into a single archive. The archive contains:

* the server information, nodes, plugins, health items, and license limits;
* the internal properties and JVM parameters each node started with;
* the logs, thread dumps, and metrics the findings rest on;
* a `conclusions.md` file with the findings, the evidence for each, the alternatives the agent ruled out, and the data it could not collect.

The agent redacts the secrets it finds and shows you the list of files before packing them. Review the archive yourself: logs and dumps can still contain repository URLs, user names, and IP addresses.

The agent does not send the archive. To share it, upload it to [uploads.jetbrains.com](https://uploads.jetbrains.com/) and mention the file name in your [support request](reporting-issues.md) or tracker issue.

## Limitations

* The skill only uses the data TeamCity itself provides: its logs folder, metrics endpoint, thread dumps, REST API, and startup information. If your installation sends logs or metrics to an external system, or stores them outside the default locations, tell the agent where they are. Otherwise, it can wrongly conclude that a log is empty or an event never happened.
* Logs rotate. On a busy server, the main log can cover only a few hours, so investigate soon after the problem happens.
* The agent cannot see how the server's disks are mounted, what the database server is doing, or how a proxy in front of TeamCity is configured. When a diagnosis depends on these, it asks you to check them.
* The quality of the analysis depends on the model your agent uses. Treat the findings as a well-documented starting point, and check the evidence before you act on them.

<seealso>
    <category ref="concepts">
        <a href="ai-agent-integration.md">AI agent integration</a>
        <a href="teamcity-cli-ai-agent-integration.md">TeamCity CLI skill</a>
    </category>
    <category ref="admin-guide">
        <a href="teamcity-monitoring-and-diagnostics.md">Server health and diagnostics</a>
        <a href="teamcity-server-logs.md">Server logs</a>
        <a href="reporting-issues.md">Reporting issues</a>
    </category>
</seealso>
