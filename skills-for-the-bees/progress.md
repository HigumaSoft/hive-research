# Progress — skills-for-the-bees

## Run 2026-12-02 — set-up step 0 inventory

Inventory taken from session-provided metadata only (no server invoked, probed or reconnected).

Built-in tools: Agent, Artifact, Bash, Edit, Glob, Grep, ListAgents, PushNotification, Read, ReadNotifications, ReportFindings, ScheduleWakeup, SendUserFile, ShowOnboardingRolePicker, Skill, ToolSearch, Workflow, Write.

Deferred tools (schemas not loaded): ArtifactComments, ArtifactData, CronCreate, CronDelete, CronList, DesignSync, EnterWorktree, ExitWorktree, ListConnectors, ListPlugins, ListSkills, Monitor, NotebookEdit, SearchMcpRegistry, SearchPlugins, SearchSkills, SendMessage, SuggestConnectors, SuggestPluginInstall, SuggestSkills, TaskCreate, TaskGet, TaskList, TaskStop, TaskUpdate, WebFetch, WebSearch.

MCP servers:
- claude-code-remote: connected; advertised operations add_repo, subscribe_pr_activity, unsubscribe_pr_activity. Not invoked.
- plugin:design:asana, plugin:design:atlassian, plugin:design:figma, plugin:design:intercom, plugin:design:linear, plugin:design:notion, plugin:design:slack: first reported "still connecting", then reported failed to connect (ERR_PROXY_TUNNEL, proxy 403); no service tools exposed. Not invoked or reconnected.

No other MCP server or connector reported. Inventory matches the permitted exceptions, so the run continues to step 2.

---

## Earlier run (2026-12-01), preserved


Run stopped at set-up step 0: connectors / MCP servers are present in this session. Per the run prompt, only the tool list is recorded; no research was done and the brief was not read.

## Tools and MCP servers available in this run (2026-12-01)

Built-in tools: Agent, Artifact, Bash, Edit, Glob, Grep, ListAgents, PushNotification, Read, ReadNotifications, ReportFindings, ScheduleWakeup, SendUserFile, ShowOnboardingRolePicker, Skill, ToolSearch, Workflow, Write.

Deferred tools: ArtifactComments, ArtifactData, CronCreate, CronDelete, CronList, DesignSync, EnterWorktree, ExitWorktree, ListConnectors, ListPlugins, ListSkills, Monitor, NotebookEdit, SearchMcpRegistry, SearchPlugins, SearchSkills, SendMessage, SuggestConnectors, SuggestPluginInstall, SuggestSkills, TaskCreate, TaskGet, TaskList, TaskStop, TaskUpdate, WebFetch, WebSearch.

MCP servers:
- claude-code-remote (connected): add_repo, subscribe_pr_activity, unsubscribe_pr_activity.
- plugin:design:asana: configured, failed to connect (proxy refused).
- plugin:design:atlassian: configured, failed to connect (proxy refused).
- plugin:design:figma: configured, failed to connect (proxy refused).
- plugin:design:intercom: configured, failed to connect (proxy refused).
- plugin:design:linear: configured, failed to connect (proxy refused).
- plugin:design:notion: configured, failed to connect (proxy refused).
- plugin:design:slack: configured, failed to connect (proxy refused).

Skills offered in the session (from plugins): design:*, cowork-plugin-management:*, unreal-engine-skills-for-claude-code:*, anthropic-skills:*, plus built-in skills.
