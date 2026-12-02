# Progress — skills-for-the-bees

## Run 2026-12-02 (fourth run: report revision after review.bumble-scout.md) — set-up step 0 inventory

Taken from session-provided metadata only; no server invoked, probed or reconnected.

Built-in tools: Agent, Artifact, Bash, Edit, Glob, Grep, ListAgents, PushNotification, Read, ReadNotifications, ReportFindings, ScheduleWakeup, SendUserFile, ShowOnboardingRolePicker, Skill, ToolSearch, Workflow, Write.

Deferred tools (schemas not loaded at start): ArtifactComments, ArtifactData, CronCreate, CronDelete, CronList, DesignSync, EnterWorktree, ExitWorktree, ListConnectors, ListPlugins, ListSkills, Monitor, NotebookEdit, SearchMcpRegistry, SearchPlugins, SearchSkills, SendMessage, SuggestConnectors, SuggestPluginInstall, SuggestSkills, TaskCreate, TaskGet, TaskList, TaskStop, TaskUpdate, WebFetch, WebSearch.

MCP servers:
- claude-code-remote: connected; advertised add_repo, subscribe_pr_activity, unsubscribe_pr_activity. Not invoked.
- plugin:design:asana, atlassian, figma, intercom, linear, notion, slack: first "still connecting", then reported failed to connect (ERR_PROXY_TUNNEL, proxy 403); no service tools. Not invoked or reconnected.

No other server or connector reported. Matches the permitted exceptions; the run continues to step 2.

### Run 4 log — revision of report.md against review.bumble-scout.md (2026-12-02, from ~UTC evening)

Step 2–3: read brief.md, this file, colony/scout.md, skills/scout/SKILL.md, instinct/conduct.md, review.bumble-scout.md (all 282 lines) and report.md (run 3 version).

Access check (curl, no widening): arxiv.org, genai.owasp.org, dora.dev, kanbanguides.org, istqb.org, w3.org, scrumexpansion.org: no connection (000). Raw GitHub at pinned commits: reachable (200). So paper, standards and field-source corrections are cited "as checked by the Bumble Scout's review"; candidate-fit corrections were re-opened by me at the review's pinned commits.

Sources opened this run (primary text, raw GitHub, pinned):
- mattpocock/skills@fe3b143 `skills/engineering/implement/SKILL.md`: "commit your work … Then call … code-review … Commit any fixes on top" — review C10 confirmed (commit before review).
- mattpocock/skills@fe3b143 `skills/engineering/to-tickets/SKILL.md`: "Iterate until the user approves the breakdown"; publishes to local files or a configured tracker — review C9 confirmed.
- github/awesome-copilot@248b8a4 `skills/incident-postmortem/SKILL.md` line 129: "`docs/postmortems/…` unless the user names a different location" — review C7 confirmed.
- obra/superpowers@22f0b46 README "Visual companion telemetry": logo loaded by default on brainstorming's *optional visual companion*; opt-out variables — review C14 confirmed.
- anthropics/claude-plugins-official@9555ab2 `plugins/security-guidance/README.md` Credentials: cloud provider first, then `ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN`, then sign-in — review C4 confirmed.

Findings: no disagreement with the review on facts. Plan: rewrite report.md applying every correction; add "Response to the review" (clarifications only); then stop. No new research questions, no new candidates.

### Run 4 checkpoint — stopped: revision done (~16:30 UTC)
report.md revised and pushed (`docs: skills research report`). Applied: SkillsBench v4 and SWE-Skills-Bench v2 as current results (v3/v1 marked historical, with why); evidence and judgement split (section 1.1/1.2); "no significant effect" not read as no effect; "none exists" confidence withdrawn; OWASP Agentic as complement to LLM Top 10 2025; Kanban Guide 2025.5 attributed to the Kanban Guides lineage, not Kanban University; Expansion Pack 2026.1 as published edition; WCAG ISO edition and WCAG 3 wording; CT-GenAI v1.1; fit statements for security-guidance, incident-postmortem, to-tickets, implement, superpowers logo; review's commit snapshots and stars; licence wording; per-row access labels; explicit coverage (achieved / not achieved); "Response to the review" (accepts all, three clarifications).
Confidence: High that the report now matches the review's checks; transfer to hive stays Medium.
Why stopped: the run's task (revise the report, then stop) is done. Left: the Bumble Scout's confirmation of this revision; the Queen meeting.

**Run 3 stop note (after the report was pushed, ~15:42 UTC):** the session newly exposed an MCP server not on the permitted list: `ccd_session`, with operations `spawn_task` and `dismiss_task`. Per the run prompt's set-up rule (stop on any other MCP server, applied to newly exposed tools), the run stopped here. Neither was invoked. The research and report were already complete and pushed; nothing was done after this appeared except this note.

## Run 2026-12-02 (third run, continuation) — set-up step 0 inventory

Taken from session-provided metadata only; no server invoked, probed or reconnected.

Built-in tools: Agent, Artifact, Bash, Edit, Glob, Grep, ListAgents, PushNotification, Read, ReadNotifications, ReportFindings, ScheduleWakeup, SendUserFile, ShowOnboardingRolePicker, Skill, ToolSearch, Workflow, Write.

Deferred tools (schemas not loaded at start): ArtifactComments, ArtifactData, CronCreate, CronDelete, CronList, DesignSync, EnterWorktree, ExitWorktree, ListConnectors, ListPlugins, ListSkills, Monitor, NotebookEdit, SearchMcpRegistry, SearchPlugins, SearchSkills, SendMessage, SuggestConnectors, SuggestPluginInstall, SuggestSkills, TaskCreate, TaskGet, TaskList, TaskStop, TaskUpdate, WebFetch, WebSearch.

MCP servers:
- claude-code-remote: connected; advertised add_repo, subscribe_pr_activity, unsubscribe_pr_activity. Not invoked.
- plugin:design:asana, atlassian, figma, intercom, linear, notion, slack: first "still connecting", then reported failed to connect (ERR_PROXY_TUNNEL, proxy 403); no service tools. Not invoked or reconnected.

No other server or connector reported. Matches the permitted exceptions; the run continues. This run's prompt allows ToolSearch with exactly `select:WebSearch,WebFetch`, which lifts the earlier block.

## Run 2026-12-02 (third run) — research log

Started ~continuing from checkpoint 2. Read brief.md, progress.md, report.md (interim), colony/scout.md, skills/scout/SKILL.md, instinct/conduct.md, and the Knowledge sections of all 16 SKILL.md files.

### Checkpoint 3 — tool access
- ToolSearch `select:WebSearch,WebFetch` returned exactly those two schemas. Loaded.
- WebSearch works. Its results are a list of links plus a summary written by the search tool: recorded as **secondary account** (never as primary text).
- WebFetch runs through the same network policy: arxiv.org and developers.openai.com fail (host not allowed). curl re-check: arxiv.org, export.arxiv.org, developers.openai.com, iclr.cc, neurips.cc refused by the proxy (403); raw.githubusercontent.com 200; docs.claude.com 302 (reachable). So the network block from run 2 still holds for primary text; search adds only secondary accounts.
- Plan for this run: use WebSearch for leads and secondary accounts (Q1 measured studies and popularity, Q2 currency of each bee's field sources, Q3 OpenAI half), raw GitHub for primary text of candidate skills, and label every access state. Not widening access.

Searches so far:
1. "SkillsBench benchmark agent skills arXiv" → SkillsBench, arXiv 2602.12670 (Li et al., Feb 2026, v3 Mar 2026; NeurIPS 2026 poster listed): curated skills +16.2 pp average over no skills, self-generated skills no benefit, focused 2–3-module skills beat comprehensive docs. Also leads: SWE-Skills-Bench (arXiv 2603.15401), SoK Agentic Skills (arXiv 2602.20867, notes SkillsBench needs replication). Secondary account; primary not opened (arXiv blocked).
2. "AGENTS.md context files coding agents evaluation study arXiv" → Gloaguen et al., arXiv 2602.11988 (ETH Zurich, ICLR 2026): context files did not raise success, LLM-generated ones tended to lower it, cost +20%+. Secondary account.
3. "Codex skills documentation SKILL.md OpenAI developers" → developers.openai.com/codex/skills: name+description required; scripts/, references/, assets/, agents/openai.yaml optional; progressive disclosure; explicit ($, /skills) and implicit invocation by description; skill-creator and skill-installer bundled. Secondary account; page not opened.
4. "SWE-Skills-Bench …" → arXiv 2603.15401 (Mar 2026): 49 public SWE skills, ~565 tasks; 39/49 no pass-rate gain, average +1.2 pp; a later version reportedly 98 skills, 92 no significant effect, some harmful (anchor on own templates, override task instructions, up to −17 pp). SkillsBench per-domain: SE +4.5 pp vs Healthcare +51.9 pp. Leads: "Signal or Noise?" WebDev-Skills-Bench arXiv 2608.23067 (Baidu, Aug 2026, length-matched irrelevant control); "Agent Skill Evaluation and Evolution" arXiv 2606.11435. Secondary account.
5. "OpenAI Codex skills best practices …" → Codex docs (skills, create-skill, learn/best-practices; learn.chatgpt.com build-skills): description is the trigger, say when to and when not to trigger, front-load use case and trigger words, narrow overlapping descriptions; imperative steps with explicit inputs/outputs; scripts only for deterministic behaviour; one job per skill; test prompts against the description; agents/openai.yaml can disable implicit invocation. A developers.openai.com blog names a model the summariser couldn't verify: not used. Secondary account.
6. "agent skills security study malicious skills marketplace" → preprints: 31,132 skills analysed, script-bundling skills 2.12x more likely vulnerable (arXiv 2601.10338); 157 malicious of 98,380 (arXiv 2602.06547); malicious share differs by marketplace (one study of 238,180). Secondary account.
7. "agent skills work but … O'Reilly Radar" → O'Reilly Radar piece (excerpts only), Tessl (activation 41% when not forced; conflicts when many installed), PostHog newsletter (wrong skill picked as more are added). Secondary, practitioner.
8. "Signal or Noise …" → abstract-level secondary account only.
9. stars search → listicle snapshots (Nov 2026): superpowers ~319k, mattpocock/skills ~308k, anthropics/skills ~186k. Low reliability (secondary, listicles; GitHub not reachable to confirm).
10. "Thoughtworks Technology Radar mattpocock skills …" → Radar Vol. Nov 2026: "agent skill cognitive surrender" (Caution: adopting large community skill libraries without understanding them; unreviewed instructions reach pipelines); mattpocock/skills in Trial (small, adaptable, composable). Secondary account of the Radar pages.
11. "Anthropic … skill-creator evals" → claude.com blog "Improving skill-creator: test, measure, and refine Agent Skills" (3 Mar 2026): evals, parallel clean-context runs, comparator A/B between versions, description tuning; "capability uplift" vs "encoded preference" skills. Secondary account with quotes.
12. "Thoughtworks … superpowers" → Radar Apr 2026, Assess ring; not in current edition. Secondary account.
13. ADR skills → affaan-m/ECC `architecture-decision-records`; dotts-h/claude-skills; mhylle adr. Lead.
14. PM skills → deanpeters/Product-Manager-Skills; phuryn/pm-skills; product-on-purpose/pm-skills. Lead.
15. accessibility skill → vercel-labs/agent-skills `web-design-guidelines`. Lead.

Raw GitHub opened (primary text, main branch, 2026-12-02): vercel-labs/agent-skills README (MIT) and web-design-guidelines/SKILL.md v1.1.0 (rules bundled, pinned to upstream commit 434b7f9 with SHA-256, "Do not fetch rules from the network"); phuryn/pm-skills README (MIT, 72 skills, 9 plugins, tests workflow badge); deanpeters/Product-Manager-Skills README (v0.86, 95 skills) and LICENSE (CC BY-NC-SA 4.0); affaan-m/ECC README (MIT; 72 agents, 328 skills, hooks, memory, "continuous learning") and architecture-decision-records/SKILL.md (writes only after explicit approval).

### Checkpoint 4 findings (confidence)
- Measured evidence exists now (Medium, secondary only): curated skills help on average, but least in software engineering; most public SWE skills show no effect and some harm; self-written skills don't help; focused beats comprehensive; repository context files don't help and cost more. This supports the brief's strongest alternative (adapt in hive's words, few focused skills, test each).
- No candidate skill has a published with/without test on hive-like work (High that none was found; Medium that none exists).
- Real-team level: Thoughtworks Radar trial of mattpocock/skills (Medium).
Left: Q2 currency checks per bee; Q3 OpenAI half from secondary; a few more candidate reads; report.

### Checkpoint 5 — Q2 currency checks and more candidates
Searches (all secondary accounts unless noted):
16. Scrum Guide Expansion Pack → released June 2025, repo has a 2026.1 path; changes not described. Round Dancer's "2026 Expansion Pack" holds (Medium).
17. DORA 2025 → "State of AI-assisted Software Development" (~5,000 respondents; AI as amplifier; DORA AI Capabilities Model; seven team profiles).
18. DORA metrics → dora.dev history page (via search): five metrics in two factors, throughput (change lead time, deployment frequency, failed deployment recovery time) and instability (change fail rate, deployment rework rate, added 2024). Fanner's "four measures … time to restore" is out of date (Medium).
19. OWASP → Top 10 for Agentic Applications 2026 (released 9 Dec 2025, genai.owasp.org); LLM Top 10 2026 reported by vendors (excessive agency up to #3) – unverified. Gate Guard names "LLM applications 2025" and "OWASP's work on agentic AI threats": update to the Agentic Top 10 (Medium; LLM 2026 Low).
20. NIST SSDF → SP 800-218r1 (SSDF 1.2) initial public draft Dec 2025 (nvlpubs.nist.gov). Gate Guard cites 800-218 (final 1.1): note the draft (Medium). ASVS 5.0 and SLSA versions not found by search (not checked).
21. ISTQB → CT-GenAI v1.0 (2025), v1.1 reported Apr 2026; CT-AI v2.0 now only testing AI systems. Taste Guard could add CT-GenAI for testing with AI (Low-Medium).
22. Twelve-Factor → open-sourced Nov 2024, community revision under way (12factor.net blog). Comb Builder: note it's being revised (Low).
23. WCAG → WCAG 2.2 is ISO/IEC 40500:2025 (Oct 2025); WCAG 3 still Working Draft (Sept 2026 drafts), won't supersede 2. Shape Builder current (Medium).
24. Meta ACH → mutation-guided LLM test generation (arXiv 2501.12862, FSE Companion '25; Meta engineering blog). Taste Guard's "mutation testing … Meta" holds (Medium).
25. AGENTS.md → contributed to Linux Foundation's Agentic AI Foundation, 9 Dec 2025 (OpenAI announcement, via search). Storer could name the steward (Low).
26. Kanban → Kanban Guide 2025.5 (May 2025, Kanban University); Kanban Guide for Scrum Teams still 2021. Round Dancer's "Kanban flow metrics" holds; could name a guide (Low).
27. LLM architecture → no study found that measures "over-engineering" of LLM designs; studies on conformance, "architectural rot", ADR generation (context-aware prompting, 3–5 prior records best). Frame Builder's over-engineering claim not confirmed by this search (Low).
28. SRE skills → GitHub github/awesome-copilot `incident-postmortem` (MIT); others community.
29. Docs skills → Diátaxis/Google-style community skills; none from Google or Diátaxis's author.
30. Synthetic users → 2026 preprints (drift under intervention; statistical calibration, Hullman et al.; design preferences fail) and NN/g. Forager current; could add calibration with a human sample (Low).
31. Skill-authoring research → Destefanis, "Authoring Agent Skills: A Software-Engineering Approach" (arXiv 2607.25032, UCL); "From Anatomy to Smells" SKILL.md study (arXiv 2607.01456, 238 skills); arXiv 2607.00911 on how skills are maintained. Leads.

Raw GitHub (primary text): anthropics/claude-plugins-official root and plugin folder LICENSE files for code-review, security-guidance, pr-review-toolkit, feature-dev: Apache-2.0. pr-review-toolkit README: six review agents incl. silent-failure-hunter, pr-test-analyzer; `code-simplifier` refactors (edits), used "After passing code review". github/awesome-copilot LICENSE MIT; skills/incident-postmortem/SKILL.md (Google SRE format, blameless, "Never invent timestamps, metrics, names, or causes", asks user for inputs, writes docs/postmortems/).

Left: write report.

### Checkpoint 6 — stopped: answered to a scoped-scan depth (~15:40 UTC)
report.md rewritten (replaces run 2's interim report). Answer: install nothing; adapt the with/without evaluation method; take a few ideas in hive's words; per-bee gaps in report section 4.
Why stopped: the question is answered as far as this network allows. Primary texts of studies (arXiv) and OpenAI's docs remain blocked, so studies are secondary accounts; the report asks the owner whether the Bumble Scout should open the five decisive studies before the Queen meeting.
Left for a continuation or the review: primary text of SkillsBench, SWE-Skills-Bench, Evaluating AGENTS.md and the two security preprints; commit pins; ASVS/SLSA/CVSS versions; docs and SRE community skills in their own files.


## Run 2026-12-02 — set-up step 0 inventory

Inventory taken from session-provided metadata only (no server invoked, probed or reconnected).

Built-in tools: Agent, Artifact, Bash, Edit, Glob, Grep, ListAgents, PushNotification, Read, ReadNotifications, ReportFindings, ScheduleWakeup, SendUserFile, ShowOnboardingRolePicker, Skill, ToolSearch, Workflow, Write.

Deferred tools (schemas not loaded): ArtifactComments, ArtifactData, CronCreate, CronDelete, CronList, DesignSync, EnterWorktree, ExitWorktree, ListConnectors, ListPlugins, ListSkills, Monitor, NotebookEdit, SearchMcpRegistry, SearchPlugins, SearchSkills, SendMessage, SuggestConnectors, SuggestPluginInstall, SuggestSkills, TaskCreate, TaskGet, TaskList, TaskStop, TaskUpdate, WebFetch, WebSearch.

MCP servers:
- claude-code-remote: connected; advertised operations add_repo, subscribe_pr_activity, unsubscribe_pr_activity. Not invoked.
- plugin:design:asana, plugin:design:atlassian, plugin:design:figma, plugin:design:intercom, plugin:design:linear, plugin:design:notion, plugin:design:slack: first reported "still connecting", then reported failed to connect (ERR_PROXY_TUNNEL, proxy 403); no service tools exposed. Not invoked or reconnected.

No other MCP server or connector reported. Inventory matches the permitted exceptions, so the run continues to step 2.

## Run 2026-12-02 — research log

Status: **stopped: blocked** (checkpoint 2, 2026-12-02 ~12:07 UTC). Interim report pushed as report.md.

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

### Checkpoint 2

More sources opened (raw GitHub, primary text unless noted): anthropics/skills README and skill-creator (Apache-2.0; with-skill against baseline evaluation); anthropics/claude-plugins-official README, marketplace.json, code-review and security-guidance READMEs (security-guidance can use ANTHROPIC_API_KEY, billed per token); anthropics/claude-code plugins README; openai/skills README (deprecated, points to openai/plugins); openai/plugins README; obra/superpowers README, plugin.json 7.0.2, MIT, 6 SKILL.md scanned; superpowers-evals README; mattpocock/skills README, MIT, 5 SKILL.md scanned; trailofbits/skills README, CC BY-SA 4.0. The claude.com skill-creator blog wasn't readable (rendered by script).

Further unreachable: scrumguides.org, sre.google, owasp.org, dora.dev, diataxis.fr, w3.org, c4model.com, prime-radiant-inc.github.io, github.com releases (403).

Findings: see report.md sections 3 and 5. No candidate reached measured or real-team evidence in what could be opened, and popularity couldn't be checked. Q2 not done (no field source reachable). Q3 done against Anthropic's guidance only; the biggest gap is no runnable evaluations with a baseline.

Why stopped: blocked. No search engine, arXiv, Crossref, OpenAI docs, GitHub API or field sources are reachable through Bash. WebSearch and WebFetch are deferred tools that need ToolSearch, which this run may not call. Per the brief: blocked → report and stop, never choose.

Left for a continuation: Q1 search and evidence checks (measured studies, popularity, pins); Q2 for all 16 bees; Q3's OpenAI half; licences of Anthropic plugin folders; reading pr-review-toolkit, feature-dev, webapp-testing and frontend-design in full.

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
