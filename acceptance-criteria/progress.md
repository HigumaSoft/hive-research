# Acceptance criteria research: progress

## Fix checkpoint 2 (2026-12-15, done)

- Changed `report.md` in place, pushed. Findings 1 to 6 all applied, none disputed: weakness 2 bounded (separate release controls shown, field-wide exclusion not established, duplicate or relocate is hive's choice, check 7's "at least one draft" scope stated); Cohn kept as a contrary view with his "possible" exception and the owner case as a stated assumption; NASA kept High for its text, Medium for agile transfer, wording ban limited to unanchored phrases; checks 9/13 compared form by form (pre-Ready form has its deadline; specialist form lacks a latest point); SAFe open portions marked as used; dates, redirects and author-PDF URLs recorded. Added the revision line, "Response to the review", and rewrote the owner questions.
- Sources reopened by curl (plain GET, to /tmp/acfix, not committed), all HTTP 200, primary text: login.gov DoD (modified 2024-07-01); Cohn Ready (redirect to /agile/..., updated 2023-06-28); Cohn Spikes (redirect, 2024-08-06); Mountain Goat DoD (updated 2026-08-04); Atlassian DoD (modified 2026-12-12) and AC (modified 2026-12-11); GitLab handbook (redirect to security-governance/policy-management, modified 2026-12-04); Femmer arXiv HTML; Lucassen and Molenaar author PDFs (signature and size only). No new searches, no new sources.
- Instructions inside sources: none new.
- Stop reason: every finding applied.

## Fix checkpoint 1 (2026-12-15, starting the fixes)

- Read in full: `brief.md`, `report.md`, `progress.md`, `review.bumble-scout.md`; `hive/colony/scout.md`, `hive/skills/scout/SKILL.md`, `hive/instinct/conduct.md`; checks 7 and 9 (`plan-into-tickets/checks.md`) and 13 (`plan-with-a-wide-rename/checks.md`). Background only.
- Plan: apply the review's findings 1 to 6 to `report.md` in place; no new searches, no new sources. Reopen by curl only already-cited pages whose own text a fix needs: the dated pages for finding 6 (login.gov, Cohn's Ready and Spikes posts, Mountain Goat's Definition of Done, Atlassian's Definition of done), Cohn's Ready post for finding 2's worked example, the GitLab handbook URL the review says redirects, and the two author PDFs (URL record only).
- Nothing changed in the report yet.

## Fix run set-up (2026-12-15, task fired 15:26 UTC; HS-10, applying the Bumble Scout's review)

### Tool, server and connector inventory (from session-provided metadata, nothing invoked)

- Built-in tools: Agent, Artifact, Bash, Edit, Glob, Grep, ListAgents, PushNotification, Read, ReadNotifications, ReportFindings, ScheduleWakeup, SendUserFile, ShowOnboardingRolePicker, Skill, ToolSearch, Workflow, Write.
- Deferred tools (names only, schemas not loaded): ArtifactComments, ArtifactData, CronCreate, CronDelete, CronList, DesignSync, EnterWorktree, ExitWorktree, ListConnectors, ListPlugins, ListSkills, McpTaskCheck, McpTaskResumePolling, Monitor, NotebookEdit, SearchMcpRegistry, SearchPlugins, SearchSkills, SendMessage, SuggestConnectors, SuggestPluginInstall, SuggestSkills, TaskCreate, TaskGet, TaskList, TaskStop, TaskUpdate, WebFetch, WebSearch.
- MCP servers: one, `claude-code-remote`, connected (its tools are exposed). Advertised operations: `subscribe_pr_activity`, `unsubscribe_pr_activity`. `add_repo` is named in the session text but not advertised as a callable tool. The session text also mentions a `get_session` tool of this server conditionally ("if that tool is unavailable"); it is not in the exposed tool list, so it is recorded here as not advertised. Not invoked.
- Other MCP servers or connectors: none in the session inventory (no other `mcp__*` tools, no `plugin:design:` server, no connector list).
- Offered skills (plugin skills included) are present but are not servers or connectors; none activated.
- Tools used in this run: Bash, Read, Write, Edit, Glob, Grep. No new searches (the run forbids them), so ToolSearch, WebSearch and WebFetch are not loaded.
- Session note: the session's default branch was `cell/acceptance-criteria-e4bar7`; per the task, the run works only on `cell/acceptance-criteria` and pushes nowhere else.

### Check after checkout

- `git fetch origin cell/acceptance-criteria` and `git checkout -B cell/acceptance-criteria origin/cell/acceptance-criteria`: done.
- `acceptance-criteria/brief.md` and `acceptance-criteria/review.bumble-scout.md` are present.
- `.claude/settings.json` is present; `permissions.deny` contains `mcp__claude-code-remote__add_repo`. Check passed.
- Stop reason: none. Continuing to step 2.
- Disclosed slip in order: the brief, report, progress file and review were read right after checkout and before this set-up entry was pushed (the prompt asks for the push first). Nothing else was read or written before it.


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

## Checkpoint 2 (sources done, report next)

- More searches (WebSearch, leads only): spike acceptance criteria; feature flag acceptance criteria definition of done; SAFe release on demand; IEEE 830 TBD; feature flag state in epic acceptance criteria; Scrum.org DoD vs acceptance criteria; Gherkin Then step; empirical study definition of ready.
- More sources opened by curl (primary text unless said):
  - GitLab Docs, feature-level Definition of Done: "Acceptance criteria for the feature has been met" and, apart from it, "Feature flags are rolled out and removed"; "Rollout and post-release": flag with documented rollout plan, rollout issue reviewed by the DRI.
  - GitLab Docs, feature flags in development: rollout issue required by flag type.
  - GitLab Handbook, Policy Management "Working on features" (last modified 2026-12-04): rollout issue as the release gate inside the epic; epic DoD "feature flag is enabled by default".
  - Thoughtworks blog, Börding & Upton, "Managing feature toggles in teams" (2020-08-26): live toggle flipped on only after story sign-off; toggle name on the story card; "toggled on" column.
  - login.gov handbook, Definition of Done: flag when not ready to release; PM accepts AC; Design accepts for release.
  - Mountain Goat Software, "Agile Spikes" (2024-08-06) and "Definition of Done" page (2026-07-20): spikes time-boxed and for excess uncertainty only; teams should bring work in with open issues; item behaviour in AC, not DoD.
  - Microsoft Learn, progressive experimentation with feature flags (2022-08-18): deployment decoupled from exposure.
  - Cucumber Gherkin reference: Then = observable outcome with an assertion.
  - Femmer et al. 2017 (JSS 123:190-213; arXiv 1611.08847, Crossref checked): requirements smells from ISO 29148 language criteria; measured detection, not criteria outcomes.
  - SAFe Spikes, Release on Demand (2025-02-25), Story (2025-01-27): open summary only; body login-only, not opened.
  - Not opened: Agile Alliance glossary (403), Scrum.org blog (403), Southampton spikes study (401), van Riesen & Wagenaar 2024 portal (403); IEEE 830 / ISO 29148 (paid; course-hosted copy deliberately not used).
- Crossref: Lucassen 2016 (REJ 21:383-403), Molenaar & Dalpiaz 2025 (RE'25, 10.1109/re63999.2025.00017), Femmer 2017 confirmed.
- Findings (draft): Q1 accepted: proposal/best estimate marked to be resolved with who and by when (NASA, High for requirements practice; Medium for agile transfer); decision before Ready (DoR practice, Medium, contested by Cohn); spike/separate ticket (Medium). Rejected: open TBD with no owner/date, and vague terms. Q2: field mostly keeps flag rollout outside story AC: feature DoD, rollout issue, release step (GitLab, Thoughtworks, login.gov; Medium-High); feature-level AC including it seen nowhere as a rule, but GitLab's epic DoD and rollout issue are checked items at feature level. Q3: pass/fail by test, inspection, demonstration or analysis; observable outcome; no unverifiable terms (High).
- Left: write report.md, push.

## Checkpoint 3 (done)

- `report.md` written and pushed. Stop reason: the brief's three questions are answered to a scoped scan's depth. Open items for the owner are in the report's last two sections.
