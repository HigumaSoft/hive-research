# Skills for the bees: research report

Scout · Researcher · claude · runs of 2026-12-02 (scheduled, H-0109): run 2 (11:55–12:07 UTC, blocked) and run 3 (continuation, about 15:15–15:40 UTC). This report replaces run 2's interim report.

## 1. The answer first

**Install nothing now. Improve hive's own skills, and measure each change with a with-skill / without-skill test. Take a small number of ideas from outside skills, in hive's own words, with credit.** The brief's strongest alternative holds, and the evidence found in run 3 is now on its side, not just the reading of the packs. This is a recommendation to the Queen meeting, not a decision.

Why (each point is a **secondary account** found through web search; arXiv and OpenAI's docs couldn't be opened, see section 6):
- **Curated skills help on average, least in software engineering.** SkillsBench (arXiv 2602.12670, Feb 2026, 7 agent–model set-ups, about 7,300 runs) reports curated skills +16.2 points on average, but about +4.5 for software engineering against +51.9 for healthcare. Self-written skills gave no benefit. Focused skills with 2–3 modules beat comprehensive documentation. A later SoK paper (arXiv 2602.20867) says this needs independent replication. *Medium.*
- **Most public software-engineering skills show no measurable effect, and some do harm.** SWE-Skills-Bench (arXiv 2603.15401, Mar 2026): 39 of 49 public SWE skills gave no pass-rate gain, average +1.2 points. A later version reportedly tests 98 skills and finds 92 with no significant effect. Some skills hurt, by anchoring the agent on their own templates and overriding the task's instructions (up to −17 points). *Medium.* This is the brief's weakest assumption, measured: a skill can take over from hive's own rules.
- **Repository instruction files didn't help coding agents either.** Gloaguen et al., "Evaluating AGENTS.md" (arXiv 2602.11988, ETH Zurich, ICLR 2026): no gain in task success, cost up by more than 20%, and LLM-written files tended to lower success. *Medium.*
- **Practitioners warn against taking whole libraries.** Thoughtworks Technology Radar (Nov 2026) puts "agent skill cognitive surrender" (adopting large community skill libraries without understanding them) in Caution, and `mattpocock/skills` in Trial, because it is small and easy to adapt. *Medium* (Radar pages read through a search summary).
- **Skill marketplaces carry real supply-chain risk.** Preprints report malicious skills in community registries (for example 157 confirmed in 98,380, arXiv 2602.06547), and skills that bundle scripts are about twice as likely to carry vulnerabilities (arXiv 2601.10338). *Medium.* This supports `dance/skills.md` and H-0054 as written.

What would change this: a skill with a published with/without test on work like hive's (planning, review, building with an owner in the loop) and no conflict with hive's rules. None was found. *High* that none was found in what I searched; *Medium* that none exists.

**Question by question:**
- **Q1 (outside skills):** answered to a scoped-scan depth. 14 candidates, in section 3. None reaches evidence level 1 for itself. The best-evidenced are official (Anthropic, Vercel, GitHub), and one has practitioner evidence (`mattpocock/skills`, Thoughtworks Trial).
- **Q2 (our skills against the field):** answered for the field's *current versions*, from secondary accounts. 9 bees have at least one dated or unconfirmed item. The largest are the Fanner's DORA measures (out of date) and the Gate Guard's OWASP list (superseded by the Agentic Top 10). Primary texts of the field sources weren't reachable, so nothing here is above Medium.
- **Q3 (writing guidance):** done for both vendors. OpenAI's half rests on a secondary account. The biggest gap is unchanged: no runnable evaluations with a baseline.
- **Q4 (how each comes in):** per candidate in section 3. No "install".

## 2. The short list (December's skill search, H-0055)

**Shared (all bees):**
1. **Anthropic `skill-creator`'s evaluation method**: adapt. Run each bee's three tests with the new skill and with the old one as the baseline, graded by named checks. This turns H-0107's "a test per fix" into a measured one. Official (anthropics/skills, Apache-2.0). Anthropic's post of 3 Mar 2026 ("Improving skill-creator") adds a comparator for A/B between skill versions and description tuning.
2. **The writing guidance** (section 5): keep skills short and focused, which SkillsBench supports, and add evals.

**Per bee, top candidates (all "idea only" or "adapt"; details in section 3):**
- **Taste Guard:** Anthropic `pr-review-toolkit` (`silent-failure-hunter`, `pr-test-analyzer`) and the `code-review` plugin (independent parallel reviewers, confidence noted); `mattpocock/skills` `code-review` (separate Standards and Spec passes).
- **Gate Guard:** Trail of Bits `supply-chain-risk-auditor` and `differential-review` (idea only, CC BY-SA); the skill-security preprints as evidence for `dance/skills.md`.
- **Comb Builder:** `obra/superpowers` `systematic-debugging`; `mattpocock/skills` `diagnosing-bugs` and `tdd`.
- **Frame Builder:** ECC `architecture-decision-records` (asks before it writes each ADR; Nygard format).
- **Shape Builder** (and Cap Builder when hired): Vercel `web-design-guidelines` (rules bundled and pinned to a commit with a hash).
- **Fanner:** GitHub `awesome-copilot` `incident-postmortem` (Google SRE format, blameless, "Never invent timestamps, metrics, names, or causes").
- **Forager:** `phuryn/pm-skills` discovery chain (assumptions → prioritise → experiments). Idea only.
- **Round Dancer:** `mattpocock/skills` `to-tickets` (vertical slices with blocking links).
- **Storer and Queen:** `mattpocock/skills` `writing-for-agents`.
- **Cap Builder (not hired):** Anthropic `frontend-design`, `webapp-testing`; Vercel `web-design-guidelines`. Listed only.

## 3. Candidates

Every file was read from the `main` branch on 2026-12-02 through raw GitHub. GitHub's own pages and API were blocked, so no commit hash, release date, star count or upkeep could be read first-hand. That falls short of H-0054's exact pin: any adapt or install must record the commit first. Star counts below come from listicles (*Low*).

| Candidate | Bees; shared? | Evidence level | Source | Fit with hive (conflicts quoted) | Engines | Licence | Recommendation | Confidence |
|---|---|---|---|---|---|---|---|---|
| `skill-creator` | Queen; method shared by all | 3 Official | anthropics/skills `skills/skill-creator`; Anthropic post 3 Mar 2026 | Its loop has the agent rewrite the skill: "Rewrite the skill based on feedback from the user's evaluation". In hive only Queen changes bees, with the owner's OK (H-0107). Eval runs spawn subagents, which costs usage. | Claude Code; Codex ships its own `skill-creator` (secondary) | Apache-2.0 | **Adapt** the evaluation method (with/without, named checks, version A/B) | Medium: official and read; its benefit unmeasured |
| `code-review` plugin | Taste Guard | 3 Official | anthropics/claude-plugins-official `plugins/code-review` | Reports only; `--comment` posts on the PR. "Filters out issues below 80 confidence" could hide findings the Taste Guard must report. | Claude Code | Apache-2.0 (folder LICENSE) | **Idea only**: independent reviewers, confidence noted, not used as a filter | Medium |
| `pr-review-toolkit` plugin | Taste Guard; Comb Builder (self-check) | 3 Official | same repo `plugins/pr-review-toolkit` (README) | Six review agents. `code-simplifier` refactors code, "After passing code review", so it edits: never for a reviewer bee. | Claude Code | Apache-2.0 | **Idea only**: add silent-failure and test-gap checks to the Taste Guard's method | Medium |
| `security-guidance` plugin | Gate Guard, builders | 3 Official | same repo `plugins/security-guidance` | Uses "`ANTHROPIC_API_KEY` … in the environment" first if set, which is billed per token; hooks send diffs automatically. | Claude Code | Apache-2.0 | **Idea only**; any install needs the Gate Guard and a credential check | Medium |
| `web-design-guidelines` | Shape Builder; Cap Builder | 3 Official (Vercel's own guidelines) | vercel-labs/agent-skills `skills/web-design-guidelines` v1.1.0 | Fits: reports `file:line`, no edits. Rules bundled, pinned to upstream commit `434b7f9` with a SHA-256, "Do not fetch rules from the network". It is Vercel's house rules, not WCAG. | Agent Skills format (both) | MIT (README) | **Idea only** now; the best install candidate if the Cap Builder is hired, after Gate Guard review | Medium |
| `incident-postmortem` | Fanner; Scent Guard (blameless reviews) | 3 Official org (GitHub), community-curated content | github/awesome-copilot `skills/incident-postmortem` | Asks the user for every input and says "Never invent timestamps, metrics, names, or causes" — fits. Writes to `docs/postmortems/`; hive keeps docs in the project's docs repo. | Agent Skills format (both) | MIT | **Adapt** the template steps (Detect / Mitigate / Prevent action items, "where we got lucky") into the Fanner's postmortem method | Medium |
| `mattpocock/skills` | Taste Guard, Round Dancer, Comb Builder, Queen, Storer, Frame Builder | 2 Used by real teams (Thoughtworks Radar, Trial, Nov 2026; secondary account) | github.com/mattpocock/skills | `to-spec` and `to-tickets` publish to an issue tracker; `implement` commits after review. The Round Dancer keeps Jira and Codex doers never commit. | Claude Code, Codex | MIT | **Idea only / adapt**, as hive did with `grilling` (H-0108) | Medium |
| `superpowers` 7.0.2 | Comb Builder, Taste Guard, Round Dancer | 4 Popular (~319k stars, Nov 2026 listicle); Radar Assess, Apr 2026, not in current edition | github.com/obra/superpowers | Written for an agent working on its own: "Mandatory workflows, not suggestions"; TDD: "Write code before the test? Delete it." Brainstorming loads a logo from the maker's site by default. | Claude Code, Codex, others | MIT | **Idea only**: `systematic-debugging`, `verification-before-completion` | Medium for fit; Low for value. Popular, not proven. |
| Trail of Bits skills | Gate Guard; Taste Guard (`mutation-testing`, `property-based-testing`) | not established (a security firm, not "official" under the brief) | github.com/trailofbits/skills | `github-triage`: "merge ready bot/approved PRs … close resolved issues", against never merging without the owner. | Claude Code, Codex | CC BY-SA 4.0 (share-alike) | **Idea only**; adapt only if the owner accepts share-alike | Low |
| ECC `architecture-decision-records` | Frame Builder | 4 Popular (large pack) | github.com/affaan-m/ECC `skills/architecture-decision-records` | The skill asks first: "Only write … after explicit approval". The pack as a whole ships "72 agents, 328 skills", hooks, memory and "continuous learning": the pattern Thoughtworks cautions against. | Claude Code, Codex | MIT | **Idea only** for the one skill; **skip** the pack | Low: popular, not proven |
| `phuryn/pm-skills` | Forager; Round Dancer | 4 Popular (~17.6k stars, listing) | github.com/phuryn/pm-skills | Commands chain skills and "suggest relevant next commands"; skills "loaded automatically". Built on Torres, Cagan and Savoia, which the Forager already uses. | Claude Code, Cowork; Codex via marketplace | MIT | **Idea only** | Low: popular, not proven |
| `deanpeters/Product-Manager-Skills` v0.86 | Forager, Round Dancer | 4 Popular | github.com/deanpeters/Product-Manager-Skills | "95 battle-tested skills" is the author's claim; no test seen. | Claude, Codex | CC BY-NC-SA 4.0: non-commercial and share-alike; adapting it into a company's public repo needs the owner's ruling | **Skip** adapt; idea only | Low |
| `openai/skills` → `openai/plugins` | — | 3 Official, deprecated | github.com/openai/skills | Current Codex examples are product-specific. | Codex | per skill | **Skip** | Medium |
| Docs and SRE community skills (Diátaxis, Google style, `sre-runbooks`, etc.) | Storer, Fanner | leads only (directory listings) | skills.sh, tessl.io listings | Not opened in their own files. | — | various | **Not assessed** (leads only) | — |

## 4. Gaps in each bee's own skill (question 2)

Access state for every row: **secondary account** (web search summary; the primary page couldn't be opened). So no row is above Medium. "Holds" means the search confirmed the bee's source is current.

**Full depth**

| Bee | Gap | Source (secondary) | Confidence |
|---|---|---|---|
| Fanner | **Out of date:** "DORA's delivery measures (deployment frequency, lead time, change failure rate, time to restore)". DORA now uses five measures in two factors: throughput (change lead time, deployment frequency, failed deployment recovery time) and instability (change fail rate, deployment rework rate, added 2024). | dora.dev "DORA's software delivery performance metrics" and its history page | Medium |
| Fanner | **Missing:** DORA's 2025 "State of AI-assisted Software Development" report: AI amplifies the system it lands in; the DORA AI Capabilities Model. | Google / DORA 2025 report pages | Medium |
| Fanner | **Idea:** postmortem action items typed Detect / Mitigate / Prevent, with "where we got lucky". | GitHub `incident-postmortem` skill (primary text), after Google SRE's template | Medium |
| Gate Guard | **Superseded:** "the OWASP Top 10s (web, and LLM applications 2025)" and "OWASP's work on agentic AI threats". The OWASP Top 10 for Agentic Applications 2026 was released on 9 Dec 2025. Vendor posts report an LLM Top 10 2026 too. | genai.owasp.org announcement; vendor summaries for the LLM 2026 list | Medium (Agentic); Low (LLM 2026) |
| Gate Guard | **Draft to watch:** NIST SP 800-218r1 (SSDF 1.2), initial public draft Dec 2025. The bee cites 800-218 (1.1, final), which is still right. | nvlpubs.nist.gov draft | Medium |
| Gate Guard | **Missing:** measured evidence on skill supply chains (malicious skills in registries; script-bundling skills about twice as often vulnerable). It directly supports its review of outside skills. | arXiv 2602.06547, 2601.10338 | Medium |
| Gate Guard | Not checked: ASVS 5.0, SLSA's current version, CVSS 4.0. The search didn't answer. | — | — |
| Taste Guard | **Holds:** mutation testing at Meta (ACH, mutation-guided LLM test generation, FSE Companion 2025). | arXiv 2501.12862; Meta engineering blog | Medium |
| Taste Guard | **Missing:** ISTQB CT-GenAI (testing *with* generative AI, v1.0 2025); CT-AI v2.0 now covers only testing AI systems. | istqb.org pages | Low |
| Taste Guard | **Missing:** that most public SWE skills show no effect (SWE-Skills-Bench), relevant when it reviews a skill change. | arXiv 2603.15401 | Medium |
| Comb Builder | **Changing:** the Twelve-Factor App was open-sourced in Nov 2024 and is being revised by its community. | 12factor.net blog | Low |
| Frame Builder | **Unconfirmed claim:** "studies that LLM designs over-engineer, add generic layers and fake modularity". One search found studies on conformance, "architectural rot" and ADR generation, but none that measures over-engineering. The bee should name its study or soften the claim. | search, 2025–2026 preprints | Low |
| Frame Builder | **Missing:** ADR generation works better with context: 3–5 prior records was the best balance in a 2026 study. | arXiv preprint (via search) | Low |
| Shape Builder | **Holds, add one fact:** WCAG 2.2 is ISO/IEC 40500:2025 (Oct 2025); WCAG 3 is still a Working Draft and won't supersede 2. | w3.org news | Medium |
| Storer | **Missing:** AGENTS.md files didn't raise coding agents' success and cost 20%+ more (Gloaguen et al.). This matters for any AGENTS.md the Storer writes: keep it minimal. | arXiv 2602.11988 | Medium |
| Storer | **Update:** AGENTS.md is now stewarded by the Linux Foundation's Agentic AI Foundation (Dec 2025). | OpenAI announcement | Low |
| Round Dancer | **Holds:** Scrum Guide Expansion Pack (June 2025; a 2026.1 edition exists in its repository; changes not described). Kanban: name the guide, Kanban Guide 2025.5 (Kanban University) or the Kanban Guide for Scrum Teams (2021). | scrumexpansion repo wiki; kanbanguides.org | Low |
| Forager | **Holds, add one method:** 2026 work on synthetic users (drift under intervention; statistical calibration against a small human sample, Hullman et al. 2026). | arXiv preprints; NN/g | Low |

**Lighter pass**

| Bee | Finding | Confidence |
|---|---|---|
| Queen | **Missing:** SkillsBench and SWE-Skills-Bench (focused beats comprehensive; self-written skills don't help; some skills harm) and Anthropic's skill-creator evals. They bear directly on how Queen evolves bees. | Medium |
| Hornet | Could add the OWASP Agentic Top 10 as an abuse-question bank it hands to the Gate Guard. | Low |
| Scout | No gap found. | — |
| Scent Guard, Nurse, Pollen Builder, Waggle Dancer | No outside skill clearly fits; no plain gap found in this pass. Not searched in depth. | — |

## 5. Writing-guidance table (question 3)

Anthropic: "Skill authoring best practices" and Claude Code's skills page (primary text, run 2). OpenAI: Codex "Agent Skills", "create-skill" and "best practices" pages (**secondary account** through search; the pages couldn't be opened).

| Guidance point | Anthropic | OpenAI | hive's skill files | Verdict |
|---|---|---|---|---|
| `name` and `description` required; name lowercase-hyphen | yes | yes | `round-dancer`, `gate-guard` … | Meets |
| Description says what and when, in key terms | yes, third person | the description is the trigger; say when to *and when not to* trigger; put the use case and trigger words first | "Knowledge and method of the Round Dancer (Project Manager). Load when working as the Round Dancer." | Partly: fine for loading by role; weak if an engine picks skills by matching |
| Turn off automatic picking when a skill is loaded only by name | `disable-model-invocation` (Claude Code) | `agents/openai.yaml` can turn off implicit invocation | Not used | Gap (small): a bee skill shouldn't be picked up by another bee's session |
| Short, focused, one job | body < 500 lines | one job per skill; several narrow skills over one large | 25–49 lines each | Meets (and SkillsBench backs it) |
| Progressive disclosure, references one level deep | yes | yes | points to `colony/<bee>.md` only | Meets |
| Imperative steps; explicit inputs and outputs | workflows, checklists | imperative steps with explicit inputs and outputs | numbered methods; outputs named in `colony/*.md` | Mostly meets |
| Scripts only where deterministic behaviour is needed | yes | yes | none | Meets |
| No time-sensitive text, or an "old patterns" section | yes | — | "2026 Expansion Pack", dated studies; no review date | Partly: section 4 shows this is where they go stale (DORA, OWASP) |
| Evaluations first, at least three, with each model used | yes | test prompts against the description | three scenario tests per bee in `colony/*.md`; not runnable, no baseline, not run on both engines | **Gap: the largest** |
| Audit outside skills before use | yes | — | `dance/skills.md`, H-0054 | Meets |

Confidence: High for what hive's files say and for Anthropic's points; Medium for OpenAI's.

## 6. Method

**Depth declared:** structured rapid assessment. **Reached:** a scoped scan with planned searches, including contrary evidence. Citations were checked for existence and claim strength only through search summaries, not the primary text, because arXiv and the field sites stayed blocked. That is the main shortcut, disclosed here.

**Set-up:** the tool inventory for each run is in `progress.md`. In run 3, the seven `plugin:design:*` servers went from "still connecting" to "failed to connect", matching the permitted exceptions; none was invoked. ToolSearch was called once, with `select:WebSearch,WebFetch`, and returned only those two.

**Access in run 3:** WebSearch worked. WebFetch and curl share the session's network policy: arxiv.org, export.arxiv.org, developers.openai.com, iclr.cc and neurips.cc were refused (proxy 403 / host not allowed). raw.githubusercontent.com and Anthropic's docs were reachable. I didn't try to widen access.

**Searches made (run 3, 31 queries, all plain topic words):** SkillsBench; AGENTS.md evaluation; Codex skills docs; SWE-Skills-Bench; Codex skill best practices; skill security studies; O'Reilly on building skills; "Signal or Noise" WebDev skills benchmark; star counts; Thoughtworks Radar (mattpocock, cognitive surrender); skill-creator evals; Thoughtworks Radar superpowers; ADR skills; product-management skills; accessibility skills; Scrum Expansion Pack; DORA 2025 report; DORA metrics; OWASP 2025/Agentic 2026; ASVS/SSDF/SLSA; ISTQB; Twelve-Factor; WCAG 3 and ISO; Meta mutation testing; AGENTS.md foundation; Kanban Guide; LLM architecture studies; SRE skills; docs skills; synthetic users; skill-authoring research. Each query and what it gave is in `progress.md`. Strongest alternative and contrary evidence were searched for directly (benchmarks of no effect, Radar caution, security studies).

**Sources opened, with access state:**
- *Primary text (raw GitHub, `main`, 2026-12-02):* vercel-labs/agent-skills README and `web-design-guidelines/SKILL.md`; phuryn/pm-skills README and LICENSE; deanpeters/Product-Manager-Skills README and LICENSE; affaan-m/ECC README, LICENSE and `architecture-decision-records/SKILL.md`; anthropics/claude-plugins-official root and four plugin LICENSE files and the `pr-review-toolkit` README; github/awesome-copilot LICENSE and `incident-postmortem/SKILL.md`. From run 2: Anthropic's best-practices, overview and Claude Code skills pages; agentskills README; anthropics/skills README and `skill-creator`; openai/skills and openai/plugins READMEs; superpowers files; superpowers-evals README; mattpocock/skills files; trailofbits/skills README and LICENSE.
- *Secondary account (search summaries):* every arXiv paper; OpenAI's Codex pages; Thoughtworks Radar; Anthropic's skill-creator post; O'Reilly, Tessl, PostHog; DORA, OWASP, NIST, ISTQB, W3C, 12factor.net, Kanban and Scrum pages; NN/g.
- *Unverified:* star counts (listicles); the later 98-skill version of SWE-Skills-Bench; the LLM Top 10 2026; a developers.openai.com blog post that names a model the search tool itself couldn't verify (not used).

**Not checked:** primary text of any study or field standard; commit hashes, releases and upkeep; ASVS, SLSA and CVSS versions; the docs and SRE community skills in their own files; the lighter-pass bees beyond a first look; the claim check by Crossref (blocked).

**Instructions inside sources (for the Gate Guard):** none tried to direct this run. Noted: the Vercel skill tells its agent "Do not fetch rules from the network" (a safeguard, not an instruction to me); ECC installs hooks and "continuous learning" memory; `superpowers` loads a remote logo by default; run 2's notes on the Claude Code docs' `llms.txt` line and `superpowers-evals`' permission-skipping flags still stand.

**Time:** run 2 about 12 minutes; run 3 about 25 minutes (about 15:15–15:40 UTC).

**Usage seen:** no usage meter is visible to the run. I didn't infer a number.

## 7. Source list

Studies (secondary accounts; arXiv identifiers as reported by search):
- Li, X. et al. "SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks." arXiv 2602.12670, Feb 2026 (v3 Mar 2026).
- "SWE-Skills-Bench: Do Agent Skills Actually Help in Real-World Software Engineering?" arXiv 2603.15401, Mar 2026.
- Gloaguen et al. "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?" arXiv 2602.11988; ICLR 2026.
- "SoK: Agentic Skills — Beyond Tool Use in LLM Agents." arXiv 2602.20867.
- Skill security preprints: arXiv 2601.10338; arXiv 2602.06547; arXiv 2605.28588.
- Yang, Z.; Fan, D. "Signal or Noise? A Benchmark Study of Agent Skills in Web Development." arXiv 2608.23067, Aug 2026 (abstract level only).
- Destefanis, G. "Authoring Agent Skills: A Software-Engineering Approach." arXiv 2607.25032, Jul 2026. "From Anatomy to Smells: An Empirical Study of SKILL.md in Agent Skills." arXiv 2607.01456. Leads, not used as evidence.
- "Mutation-Guided LLM-based Test Generation at Meta." arXiv 2501.12862; FSE Companion 2025.
- Hullman, J. et al. on validating LLM-simulated behaviour, arXiv 2602.15785, Feb 2026.

Vendor and practitioner (secondary accounts):
- Anthropic. "Improving skill-creator: Test, measure, and refine Agent Skills." claude.com/blog, 3 Mar 2026.
- OpenAI. Codex "Agent Skills" (developers.openai.com/codex/skills), "create-skill", "best practices".
- Thoughtworks Technology Radar: "agent skill cognitive surrender" (Caution), "mattpocock/skills" (Trial), Nov 2026; "Superpowers" (Assess), Apr 2026.
- O'Reilly Radar, "Agent skills work but the research shows most teams are building them wrong"; Tessl; PostHog newsletter.

Field sources (secondary accounts): dora.dev metrics guide and history; DORA 2025 report (Google); OWASP GenAI Security Project, Top 10 for Agentic Applications 2026 (9 Dec 2025); NIST SP 800-218r1 ipd (Dec 2025); ISTQB CT-GenAI and CT-AI v2.0 pages; 12factor.net blog; W3C WAI news (WCAG 2.2 as ISO/IEC 40500:2025; WCAG 3 drafts); Kanban Guide 2025.5; Scrum Guide Expansion Pack repository; OpenAI, Agentic AI Foundation announcement; NN/g, "Synthetic users vs human respondents".

Primary text (raw GitHub, `main`, read 2026-12-02): anthropics/skills; anthropics/claude-plugins-official (Apache-2.0); vercel-labs/agent-skills (MIT); github/awesome-copilot (MIT); mattpocock/skills (MIT); obra/superpowers 7.0.2 (MIT); trailofbits/skills (CC BY-SA 4.0); affaan-m/ECC (MIT); phuryn/pm-skills (MIT); deanpeters/Product-Manager-Skills v0.86 (CC BY-NC-SA 4.0); openai/skills, openai/plugins; agentskills/agentskills. Anthropic docs: "Skill authoring best practices", "Agent Skills" overview, Claude Code "Extend Claude with skills".

## 8. Questions for the owner

1. **Primary texts are still blocked.** The scheduled run's network doesn't allow arXiv or OpenAI's docs, so every study above is a secondary account. Should the Bumble Scout's review (Codex, web search on) open the five decisive studies (SkillsBench, SWE-Skills-Bench, Evaluating AGENTS.md, and the two security preprints) before the Queen meeting relies on them? My recommendation: yes. The recommendation in section 1 rests on them.
2. Is share-alike (CC BY-SA 4.0, Trail of Bits) acceptable for anything hive adapts? Non-commercial (CC BY-NC-SA, Dean Peters) looks unsuitable for a company's repository, but that is your call, not mine.

## Decisions needed

- **Queen meeting:** whether to take the shared recommendation, which is to adapt the with/without evaluation method into how Queen evolves bees (H-0107) and run each bee's three tests that way.
- **Queen meeting:** which of the section 4 gaps to fix first. My order: Fanner (DORA), Gate Guard (OWASP Agentic), Storer (AGENTS.md evidence), Queen (skills benchmarks), Frame Builder (unconfirmed claim).
- **December's skill search (H-0055):** no install is proposed. The short list in section 2 is the result.

Scout · Researcher · claude
