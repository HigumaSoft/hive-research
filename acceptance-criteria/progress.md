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

## Checkpoint 1 (steps 2 and 3, first sources)

- Read: `brief.md`; `hive/colony/scout.md`, `hive/skills/scout/SKILL.md`, `hive/instinct/conduct.md`; the Round Dancer files, both test cases (checks 7, 9; 13), `wax/jira-tickets.md`, `dance/jira.md`, `dance/delivery.md`, `decisions.md` (H-0099, H-0108, H-0110, H-0111, H-0118). Background only.
- ToolSearch `select:WebSearch,WebFetch`: returned exactly those two schemas.
- Searches (WebSearch, leads only): NASA SE handbook TBD/TBR; definition of ready open questions Cohn; feature/release toggles Hodgson; QUS framework Lucassen; empirical study quality of acceptance criteria.
- Opened by curl to /tmp (primary text unless said):
  - NASA SE Handbook Appendix C (nasa.gov, page updated 2023-07-26): TBD minimised; best estimate marked TBR with rationale, action to close, who, by when; listing of TBD/TBR kept; verifiability questions and list of unverifiable terms.
  - Cohn, "Definition of Ready: What It Is and Why Its Dangerous" (2023-05-23): DoR example "conditions of satisfaction fully identified"; warns against 100%-done gates except external dependencies; favour guidelines.
  - Hodgson, "Feature Toggles (aka Feature Flags)", martinfowler.com, 2017-10-09: release toggles separate release from deployment; product managers hold features back; static config; toggle removal task on backlog.
  - Scrum Guide 2020: DoD for the Increment; "ready for selection"; not Done → can't be released.
  - Wake, "INVEST in Good Stories" (2003): Testable.
  - Microsoft Code-With Engineering Playbook, Definition of Ready (updated 2025-09-26): "Can we measure the acceptance criteria?", blocked stories split.
  - Atlassian, acceptance criteria (2026-05-12, mod. 2026-12-11) and definition of done (2026-02-11) articles: AC vs DoD distinction; pass/fail measurability.
  - Lucassen et al. 2016 (REJ) and Molenaar & Dalpiaz 2025 (RE) author PDFs downloaded, not yet read.
  - Agile Alliance glossary (DoR, DoD, spike): HTTP 403, not opened.
- Findings so far (provisional): Q1 TBD-with-owner-and-date is standard practice (NASA, High); Q2 release toggles are a release/product decision (Hodgson); Q3 testability = can a test/pass-fail be stated (NASA, Wake, Atlassian).
- Left: read the two studies; sources on spikes and on where release conditions sit (SAFe, Scrum.org, LaunchDarkly, Atlassian release docs); contrary views; IEEE TBD; write report.
