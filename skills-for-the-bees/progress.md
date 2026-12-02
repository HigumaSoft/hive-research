# Progress — skills-for-the-bees

## Run 2026-12-02 — set-up step 0 inventory

Inventory taken from session-provided metadata only (no server invoked, probed or reconnected).

Built-in tools: Agent, Artifact, Bash, Edit, Glob, Grep, ListAgents, PushNotification, Read, ReadNotifications, ReportFindings, ScheduleWakeup, SendUserFile, ShowOnboardingRolePicker, Skill, ToolSearch, Workflow, Write.

Deferred tools (schemas not loaded): ArtifactComments, ArtifactData, CronCreate, CronDelete, CronList, DesignSync, EnterWorktree, ExitWorktree, ListConnectors, ListPlugins, ListSkills, Monitor, NotebookEdit, SearchMcpRegistry, SearchPlugins, SearchSkills, SendMessage, SuggestConnectors, SuggestPluginInstall, SuggestSkills, TaskCreate, TaskGet, TaskList, TaskStop, TaskUpdate, WebFetch, WebSearch.

MCP servers:
- claude-code-remote: connected; advertised operations add_repo, subscribe_pr_activity, unsubscribe_pr_activity. Not invoked.
- plugin:design:asana, plugin:design:atlassian, plugin:design:figma, plugin:design:intercom, plugin:design:linear, plugin:design:notion, plugin:design:slack: first reported "still connecting", then reported failed to connect (ERR_PROXY_TUNNEL, proxy 403); no service tools exposed. Not invoked or reconnected.

No other MCP server or connector reported. Inventory matches the permitted exceptions, so the run continues to step 2.

## Run 2026-12-02 — research log

Status: in progress (checkpoint 1).

Done:
- Read brief.md, colony/scout.md, skills/scout/SKILL.md, instinct/conduct.md, dance/skills.md, colony/README.md; all 16 SKILL.md files (full for the 9 full-depth bees, header and knowledge for the other 7); the skill-related decisions (H-0054, H-0055, H-0082, H-0083, H-0106–H-0109).
- Access check (curl through Bash; WebSearch/WebFetch are deferred tools whose schemas load only through ToolSearch, which this run may not invoke, so they were not used):
  - reachable: docs.claude.com / platform docs as .md, code.claude.com docs as .md, www.anthropic.com, raw.githubusercontent.com;
  - not reachable (proxy, no response): agentskills.io, developers.openai.com, openai.com, arxiv.org and export.arxiv.org, api.crossref.org, semanticscholar, any web search engine; github.com and api.github.com return 403 (repository not enabled for this session); `gh api search/repositories` returned HTTP 502 twice.
- Sources opened (primary text):
  - Anthropic, "Skill authoring best practices" (platform docs .md): concise; degrees of freedom; name ≤64 chars lowercase-hyphen, gerund naming suggested; description third person, says what and when, specific key terms; body under 500 lines; progressive disclosure, references one level deep; no time-sensitive information; consistent terminology; checklists and feedback loops; evaluations first, at least three; test with each model used; checklist at the end.
  - Anthropic, Agent Skills overview (.md): security section, use skills only from trusted sources, audit every bundled file.
  - Claude Code docs "Extend Claude with skills" (.md): skills follow the Agent Skills open standard; spec has six portable frontmatter fields (name, description, license, compatibility, metadata, allowed-tools); Claude Code extras (disable-model-invocation, user-invocable, context: fork, hooks, paths…); description+when_to_use truncated at 1,536 chars in the listing; evals via agentskills.io and skill-creator.
  - Claude Code docs "Plugins" (.md): downloaded, not yet read.
  - agentskills/agentskills README (raw): the format is Anthropic's, released as an open standard; Apache-2.0 code, CC-BY-4.0 docs.

Findings so far:
- Q3 (writing guidance): hive's SKILL.md files are short (25–49 lines), lowercase-hyphen names, third-person descriptions — fit. Gaps: descriptions say only "Load when working as the X" (no "what" detail or triggers); no evaluations kept with the skills (tests live in colony/*.md, three per bee, not run as evals); several time-sensitive items in the body ("2026 Expansion Pack", dated studies) with no "old patterns" handling; no checklists or feedback loops in some methods. Confidence: High for the facts read; Medium on how much it matters, since hive loads skills by role rather than by description matching.

Left of the plan: candidate repositories through raw files (anthropics/skills, openai/skills, obra/superpowers, mattpocock/skills, others as leads from READMEs); OpenAI's skills guidance (not reachable); studies measuring skills (arXiv not reachable); field sources per bee for Q2.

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
