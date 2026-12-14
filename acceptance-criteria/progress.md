# Acceptance criteria research: progress

## Run 1 set-up (2026-12-14, 19:00 UTC)

### Tool, server and connector inventory (from session-provided metadata, nothing invoked)

- Built-in tools: Agent, Artifact, Bash, Edit, Glob, Grep, ListAgents, PushNotification, Read, ReadNotifications, ReportFindings, ScheduleWakeup, SendUserFile, ShowOnboardingRolePicker, Skill, ToolSearch, Workflow, Write.
- Deferred tools (names only, schemas not loaded): ArtifactComments, ArtifactData, CronCreate, CronDelete, CronList, DesignSync, EnterWorktree, ExitWorktree, ListConnectors, ListPlugins, ListSkills, McpTaskCheck, McpTaskResumePolling, Monitor, NotebookEdit, SearchMcpRegistry, SearchPlugins, SearchSkills, SendMessage, SuggestConnectors, SuggestPluginInstall, SuggestSkills, TaskCreate, TaskGet, TaskList, TaskStop, TaskUpdate, WebFetch, WebSearch.
- MCP servers: one, `claude-code-remote`, connected (its tools are exposed). Advertised operations: `subscribe_pr_activity`, `unsubscribe_pr_activity`. `add_repo` is named in the session text but not advertised as a callable tool. No other operation. Not invoked.
- Other MCP servers or connectors: none in the session inventory (no other `mcp__*` tools, no `plugin:design:` server, no connector list).
- Offered skills (plugin skills included) are present but are not servers or connectors; none activated.
- Tools used in this run: Bash, Read, Write, Edit, Glob, Grep, and ToolSearch only with `select:WebSearch,WebFetch`.

### Check after checkout

- Branch `cell/acceptance-criteria` checked out from `origin/cell/acceptance-criteria`; `acceptance-criteria/brief.md` is present.
- `.claude/settings.json` is present; `permissions.deny` contains `mcp__claude-code-remote__add_repo`. Check passed.
- Stop reason: none. Continuing to step 2.
