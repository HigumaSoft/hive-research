Revision of 2026-12-02 (run 4, report-only revision): applies the corrections of the Bumble Scout's review, `review.bumble-scout.md` (2026-12-03 JST, verdict "Fix required before reliance"). No new research questions or candidates.

# Skills for the bees: research report

Scout · Researcher · claude · runs of 2026-12-02 (scheduled, H-0109): run 2 (11:55–12:07 UTC, blocked), run 3 (about 15:15–15:40 UTC, research) and run 4 (about 16:05–16:30 UTC, this revision). The review's IDs (A1, C7, F5 …) are cited next to each corrected claim.

**How to read the access labels in this revision.** The run's network still can't reach arXiv, OWASP, DORA, W3C, ISTQB, Kanban or Scrum sites (checked again in run 4: no connection). Where the review opened those primary texts, the claim is labelled **"checked by the Bumble Scout's review"**: the review read the primary text, I did not. Raw GitHub was reachable, so I re-opened the candidate files whose fit the review corrected, at the review's pinned commits (**primary, run 4**).

## 1. The answer first

**Install nothing now. Improve hive's own skills, and test each change against a stated baseline. Take a small number of ideas from outside skills, in hive's own words, with credit.** This is a recommendation to the Queen meeting, not a decision.

Evidence and judgement are kept apart below. The studies support one thing directly: **a skill's effect depends on the task, model and harness, so it has to be tested where it will be used.** They do *not* compare adapting a skill in hive's words with installing it pinned; that preference is my judgement about governance and fit (section 1.2), not a measured result (review A9).

### 1.1 Evidence (what the sources report)

- **SkillsBench** (Li et al., arXiv 2602.12670; current version **v4, 14 June 2026**; checked by the Bumble Scout's review, P1, A1–A5). v4: 87 tasks, 8 domains, 18 agent–model configurations; curated skills **+16.6 points** over no skills overall; software engineering **+11.6**; the smallest gain is mathematics/operations research (+9.7). Self-generated skills underperform the baseline on average (v4's three dedicated configurations are below it); this tested self-generation, not every human-assisted authoring process. Focused skills (2–3 modules) are *associated* with larger gains than comprehensive documentation; that is a pattern across task groups, not proof that shortening any given bee improves it. A SoK paper (arXiv 2602.20867, §VIII-D) calls for independent replication: the numbers rest mainly on one non-peer-reviewed benchmark. A coauthor's page lists NeurIPS 2026 acceptance (Evaluations and Datasets Track); no proceedings record was opened. *Confidence: High that the paper reports these numbers; Medium on transfer to hive.*
  - *Why v3 is no longer quoted as the answer:* run 3's figures (+16.2 overall, software engineering +4.5, healthcare +51.9, 7 configurations, 7,308 trajectories) are real but are **v3 (13 March 2026)**. v4 changes the sample and results; on v4, software engineering does **not** benefit least (review A2: run 3's ranking is contradicted).
- **SWE-Skills-Bench** (Han et al., arXiv 2603.15401; current version **v2, 27 October 2026**; checked by the Bumble Scout's review, P2, A6–A8). v2: 98 public software-engineering skills, 3,920 paired evaluations; **92 with no statistically significant effect**, mean **+0.34 points**, 4 helpful, 2 harmful, losses down to −17 points. Harmful cases include template interference (the agent anchors on the skill's own templates over the task's instructions). v1 (16 March 2026) was a separate experiment: 49 skills, 565 instances, 39 with zero delta, mean +1.2, losses down to −10. *Reading at the right strength:* most of the **sampled** skills showed no statistically significant effect **under this protocol**. No significant effect is not proof of no effect; small effects aren't ruled out. *Confidence: High that the paper reports this; Medium on transfer.*
- **Evaluating AGENTS.md** (Gloaguen, Mündler-Sasahara, Müller, Raychev, Vechev; arXiv 2602.11988 v3, 29 September 2026; **ICLR 2026 Workshop on Memory for LLM-Based Agentic Systems**, ETH and industry affiliations; checked by the Bumble Scout's review, P3, A10). No significant improvement in task success overall. LLM-generated files add 20–23% cost. Developer-written files raise the point estimate by 2.4% (not significant against no file), cost up to 19% more, and do better than generated files. *Medium on transfer: the benchmark doesn't measure documentation's other purposes, such as role governance.*
- **Practitioner evidence** (Thoughtworks Technology Radar, 4 November 2026; checked by the Bumble Scout's review, A11). "Agent skill cognitive surrender" is in Caution (adopting large community skill libraries without understanding them); `mattpocock/skills` is in Trial (small, adaptable, composable). This is a report of team value, without a controlled effect size. *Medium.*
- **Skill supply-chain risk** (checked by the Bumble Scout's review, A12–A13). Liu et al., arXiv 2602.06547 v4: of 98,380 skills, 4,287 candidates, **157 behaviourally confirmed malicious**: a snapshot and a lower bound, not today's prevalence. Liu et al., arXiv 2601.10338: skills that bundle scripts had **2.12 times the odds** of a vulnerability flag (40.6% against 24.2%); an association, and the automated flags include potentially legitimate functionality. *Medium.* This supports `dance/skills.md` and H-0054 as written.

**What would change the recommendation:** a skill with a published with/without test on work like hive's (planning, review, building with an owner in the loop) and no conflict with hive's rules. **None was found in this scoped scan** (*High* for that statement). That is not evidence that none exists, especially since several primary sources were blocked to the run (review A14; run 3's "Medium that none exists" is withdrawn).

### 1.2 Judgement (my inferences, not measured)

- **Adapt rather than install** is a governance and fit choice: every outside skill must pass the Gate Guard, be pinned (H-0054) and get the owner's OK; bees are evolved, not recreated (H-0107); and hive's roles, owner approvals and report-only reviewers aren't what the packs were written for. The benchmarks are consistent with this choice but don't test it. The strongest real alternative remains a carefully selected upstream skill, pinned, tested against hive's current method (the review's closing point). Choosing between the two is the owner's.
- **"A skill can take over from hive's own rules"** is my inference from SWE-Skills-Bench's template-interference finding. Hive's roles, controls and owner approvals were not tested (review A8).
- **Test before adopting** doesn't mean "outside skills don't work": SkillsBench's positive curated-skill result is the strongest contrary evidence, and it stands.

### 1.3 Question by question, with coverage

- **Q1 (outside skills):** answered to a **scoped-scan** depth. Section 3 has **13 assessed rows of mixed units** (3 plugins, 4 single skills, 5 packs, 1 deprecated repository) plus one row of unassessed leads; this is not "14 proven skills" (review C22). None reaches evidence level 1 for itself. The best-evidenced are official (Anthropic, Vercel); one has level-2 practitioner evidence (`mattpocock/skills`).
- **Q2 (our skills against the field):** **partly achieved.** What was done is a **currency check** of the field sources each bee names, not a full comparison of each discipline's methods with the bee's method (review C22, "full-depth not achieved"). Confirmed stale: the Fanner's DORA measures. Gate Guard: name the OWASP Agentic Top 10 **alongside** the LLM Top 10 2025, which is still current (not superseded; review F5). Lighter-pass bees: negative results mean "not established in this pass", not a clean audit.
- **Q3 (writing guidance):** done for both vendors; OpenAI's half was checked in primary text by the Bumble Scout's review. The largest gap stays: no runnable evaluations with a baseline in `hive/skills/`.
- **Q4 (how each comes in):** per candidate in section 3. No "install".

## 2. The short list (December's skill search, H-0055)

**Shared (all bees):**
1. **Anthropic `skill-creator`'s evaluation method:** adapt. Name the question each comparison answers (review C1, "adds a point"): **old version against new version** when changing a bee (does the change help?), and **no skill against with skill** when judging whether a skill adds anything at all. Grade with named checks on the outcome the owner cares about. Each bee's existing scenario tests (three in most role files, more for Queen) are a **starting set**, not a demonstrated sufficient design. Official (anthropics/skills, Apache-2.0, folder licence). Anthropic's article of 3 March 2026 ("Improving skill-creator") adds clean-context parallel runs, a blind A/B comparator between versions and description tuning (checked by the Bumble Scout's review, A15). Usage and authority rules still apply.
2. **The writing guidance** (section 5): keep skills focused (SkillsBench's association supports this, without proving it for each bee) and add evals.

**Per bee, ideas worth considering** (content checked against its source; benefit for hive unmeasured; details in section 3):
- **Taste Guard:** Anthropic `pr-review-toolkit` (`silent-failure-hunter`, `pr-test-analyzer`) and the `code-review` plugin (independent parallel reviewers, confidence scored); `mattpocock/skills` `code-review` (separate Standards and Spec passes).
- **Gate Guard:** Trail of Bits `supply-chain-risk-auditor` and `differential-review` (idea only, CC BY-SA); the skill-security preprints as references for `dance/skills.md`.
- **Comb Builder:** `obra/superpowers` `systematic-debugging` and `verification-before-completion`; `mattpocock/skills` `diagnosing-bugs` and `tdd`.
- **Frame Builder:** ECC `architecture-decision-records` (asks before writing each ADR; Nygard-adapted format).
- **Shape Builder** (and Cap Builder when hired): Vercel `web-design-guidelines` (rules bundled and pinned to a commit with a declared hash).
- **Fanner:** GitHub `awesome-copilot` `incident-postmortem`: a template refinement (typed actions, "where we got lucky"), not a missing practice.
- **Forager:** `phuryn/pm-skills` discovery chain. Idea only.
- **Round Dancer:** `mattpocock/skills` `to-tickets` (vertical slices with blocking links).
- **Storer and Queen:** `mattpocock/skills` `writing-for-agents`.
- **Cap Builder (not hired):** Anthropic `frontend-design`, `webapp-testing`; Vercel `web-design-guidelines`. Listed only, without full fit rows; not adoption-ready (review B16).

## 3. Candidates

**Versions.** Run 3 read files from moving `main` on 2026-12-02, and its exact commits weren't recorded (GitHub's API was blocked). The commits below are the **review's snapshots** (Bumble Scout, 2026-12-02 UTC), not proof of the exact bytes run 3 read (review B14). Run 4 re-read five files at these commits (marked *primary, run 4*). Any adapt or install must record its own commit first (H-0054).

| Repository | Commit (review snapshot) | Commit date UTC |
|---|---|---|
| anthropics/skills | `6e83444ffacecd38b93d1be8381967de84a427f6` | 2026-12-01 |
| anthropics/claude-plugins-official | `9555ab2ea7f859f614e6302923fc9a4b559c3f99` | 2026-12-02 |
| vercel-labs/agent-skills | `5a37a6329fbad3666c3207392a6a7c0110e92efb` | 2026-11-20 |
| github/awesome-copilot | `248b8a4c2574212218cf6b219c9d8c6eca1eefca` | 2026-12-02 |
| mattpocock/skills | `fe3b143d813e0d9f0b22531e4e4c5f239745d643` | 2026-11-30 |
| obra/superpowers | `22f0b463e7a5e579904dd6211a520321035526f7` | 2026-11-03 |
| trailofbits/skills | `149d7b21f4067765b82e67029730b42d228ef4b4` | 2026-11-12 |
| affaan-m/ECC | `4adeee6732a12d1540f49a4d50a38ce8c97f9a53` | 2026-11-20 |
| phuryn/pm-skills | `9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef` | 2026-11-08 |
| deanpeters/Product-Manager-Skills | `476ae12917b8e77609eb956bcc2203a4e4ec857d` | 2026-11-13 |
| openai/skills | `49f948faa9258a0c61caceaf225e179651397431` | 2026-06-24 |
| openai/plugins | `981b02c0c44058b595f3b4180002c3ae3c806d40` | 2026-11-18 |
| agentskills/agentskills | `83021e2be457a9b6679148719c1f6074f0ad975e` | 2026-11-04 |

Recent activity is not a measure of upkeep quality or safety. **Stars** (review snapshot, GitHub API, 2026-12-02): superpowers 331,148; mattpocock/skills 337,679; anthropics/skills 203,541; phuryn/pm-skills 28,462. Run 3's listicle numbers are dropped (review B13). Stars never decide a case.

Licence labels are documentary checks, not legal advice. Owner approval is an adoption decision; it does not waive a licence's terms (review B11).

| Candidate | Bees; shared? | Evidence level | Source | Fit with hive (conflicts quoted) | Engines | Licence | Recommendation | Confidence |
|---|---|---|---|---|---|---|---|---|
| `skill-creator` | Queen; method shared by all | 3 Official | anthropics/skills `skills/skill-creator` @6e83444; Anthropic article 3 Mar 2026 | Its loop has the agent rewrite the skill: "Rewrite the skill based on feedback from the user's evaluation". In hive only Queen changes bees, with the owner's OK (H-0107): an adaptation choice. Baselines: none for a new skill, old snapshot for an improvement (review C1). Eval runs spawn subagents, which costs usage. | Claude Code; Codex ships its own `skill-creator` | Apache-2.0 (folder LICENSE.txt) | **Adapt** the evaluation method (named comparisons, named checks, version A/B) | Medium: official and read; benefit for hive unmeasured |
| `code-review` plugin | Taste Guard | 3 Official | claude-plugins-official `plugins/code-review` @9555ab2 | Reports in the terminal by default; `--comment` posts on the PR. Four reviewers score issues and filter those "below 80 confidence", which could hide findings the Taste Guard must report. | Claude Code | Apache-2.0 (folder LICENSE) | **Idea only**: independent reviewers, confidence noted, not used as a filter | Medium; calibration of the threshold unmeasured |
| `pr-review-toolkit` plugin | Taste Guard; Comb Builder (self-check) | 3 Official | same repo `plugins/pr-review-toolkit` | Six agents. `code-simplifier` is an implementation/refactoring agent, recommended "After passing code review": excluded from any reviewer role. | Claude Code | Apache-2.0 | **Idea only**: silent-failure and test-gap checks for the Taste Guard's method | Medium |
| `security-guidance` plugin | Gate Guard, builders | 3 Official | same repo `plugins/security-guidance` @9555ab2 (*primary, run 4*) | Credentials for its LLM reviews: "the first of these that applies": a configured cloud provider, then "`ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` in the environment", then sign-in paths. An API key in the environment would be billed per token; sign-in paths are not (review C4). Its hook reviews send the diff for review. | Claude Code | Apache-2.0 | **Idea only**; any install needs the Gate Guard and a credential check | Medium |
| `web-design-guidelines` v1.1.0 | Shape Builder; Cap Builder | 3 Official (Vercel's own guidelines) | vercel-labs/agent-skills `skills/web-design-guidelines` @5a37a63 | Fits: reports findings with `file:line`, no edits. Rules bundled, pinned to upstream commit `434b7f91364665f2f733b310ec54809bf8f37937` with declared SHA-256 `d246b026…0234` (not recomputed), "Do not fetch rules from the network". Scope is Vercel's Web Interface Guidelines, which include accessibility among other house rules; no WCAG conformance is claimed or shown. | Agent Skills format (both) | MIT (README declaration) | **Idea only** now; the best install candidate if the Cap Builder is hired, after Gate Guard review | Medium |
| `incident-postmortem` | Fanner; Scent Guard (blameless reviews) | Hosted in GitHub's community collection; content community-contributed, not validated by the method's maker (Google SRE) (review B4) | github/awesome-copilot `skills/incident-postmortem` @248b8a4 (*primary, run 4*); no per-skill version | Asks the user for inputs; "Never invent timestamps, metrics, names, or causes" (an instruction, not proof of compliance). Saves to `docs/postmortems/…` "unless the user names a different location": a default to configure, not a conflict (review C7). | Agent Skills format (both) | MIT | **Adapt** the template refinements (Detect / Mitigate / Prevent action types, "where we got lucky") | Medium |
| `mattpocock/skills` | Taste Guard, Round Dancer, Comb Builder, Queen, Storer, Frame Builder | 2 Used by real teams (Thoughtworks Radar Trial, 4 Nov 2026, checked by the review; team value reported, no controlled measure) | github.com/mattpocock/skills @fe3b143 (*primary, run 4* for `implement`, `to-tickets`) | `to-spec` publishes to the issue tracker. `to-tickets` iterates "until the user approves the breakdown", then publishes to **local files or the configured tracker** (review C9). `implement` says "commit your work to the current branch. Then call … code-review … Commit any fixes on top": it **commits before review** (run 3 had the order wrong, review C10); automatic commits still conflict with hive's Codex doers, who never commit. The plugin updates itself by default. | Claude Code, Codex (documented; untested here) | MIT | **Idea only / adapt**, as hive did with `grilling` (H-0108) | Medium |
| `superpowers` 7.0.2 | Comb Builder, Taste Guard, Round Dancer | 4 Popular; Radar Assess, 15 Apr 2026 (practitioner description, not a measure; its absence from a later edition isn't a rejection, review C16) | github.com/obra/superpowers @22f0b46 (*primary, run 4* for README) | "Mandatory workflows, not suggestions"; TDD: "Write code before the test? Delete it." (conflicts with asking the owner). Its workflow does include explicit human approval gates (review C13). The maker's logo is loaded from its website by default only in brainstorming's **optional visual companion**, with the version number; opt-out variables exist (review C14). | Claude Code, Codex, others | MIT | **Idea only**: `systematic-debugging`, `verification-before-completion` | Medium for fit; Low for value. Popular, not proven. |
| Trail of Bits skills | Gate Guard; Taste Guard (`mutation-testing`, `property-based-testing`) | not established (a security firm, not "official" under the brief) | github.com/trailofbits/skills @149d7b2 | The README describes `github-triage` as able to "merge ready bot/approved PRs … close resolved issues", against never merging without the owner (README claim only; the skill file itself wasn't opened). That is not a verdict on the two Gate Guard skills: `supply-chain-risk-auditor` requires running collector scripts, which were not run or audited (review C17–C18). | Claude Code, Codex | CC BY-SA 4.0 (share-alike) | **Idea only**; any adaptation must meet share-alike terms | Low |
| ECC `architecture-decision-records` | Frame Builder | 4 Popular (large pack) | affaan-m/ECC `skills/architecture-decision-records` @4adeee6 | Asks first: "Only write … after explicit approval"; Nygard-adapted format; default directory needs adapting. The pack as a whole declares "72 agents, 328 skills", hooks, memory and "continuous learning": the pattern Thoughtworks cautions against. | Claude Code, Codex | MIT | **Idea only** for the one skill; **skip** the pack | Low: popular, not proven |
| `phuryn/pm-skills` | Forager; Round Dancer | 4 Popular | github.com/phuryn/pm-skills @9af7bfd | Commands chain skills and "suggest relevant next commands"; skills "loaded automatically". Built on Torres, Cagan and Savoia, which the Forager already uses. Maker claims, not project outcomes. | Claude Code, Cowork; Codex documented with slash-command limits | MIT | **Idea only** | Low: popular, not proven |
| `deanpeters/Product-Manager-Skills` v0.86 | Forager, Round Dancer | 4 Popular | github.com/deanpeters/Product-Manager-Skills @476ae12 | "95 battle-tested skills" is the author's claim; no test seen. | Claude, Codex | CC BY-NC-SA 4.0: non-commercial and share-alike terms apply to any adaptation | **Idea only**; no adaptation | Low |
| `openai/skills` → `openai/plugins` | — | 3 Official; `openai/skills` deprecated | github.com/openai/skills @49f948f, openai/plugins @981b02c | Deprecation notice points to `openai/plugins`, which holds product workflows and also general app-building examples (review B12). Nothing there was found that fits a bee better than the rows above. | Codex | per skill folder | **Skip** as a candidate source for now | Medium |
| Docs and SRE community skills (Diátaxis, Google style, `sre-runbooks`, etc.) | Storer, Fanner | leads only (directory listings) | skills.sh, tessl.io listings | Not opened in their own files; no URL, version or licence recorded. | — | — | **Not assessed**; not counted as candidates | — |

## 4. Gaps in each bee's own skill (question 2)

**What this section is.** A currency check of each bee's named sources, plus a few ideas, not a full discipline-method comparison. "Missing" is my recommendation unless a source makes the method required; a newer source doesn't by itself make a bee defective (review §F). Access is labelled per row: **R** = checked by the Bumble Scout's review (primary text read by the review); **P** = primary text read by the Scout; **S** = secondary account only.

**Full depth**

| Bee | Finding (kind) | Source | Access | Confidence |
|---|---|---|---|---|
| Fanner | **Out of date:** "DORA's delivery measures (deployment frequency, lead time, change failure rate, time to restore)". DORA now uses five measures in two factors: throughput (change lead time, deployment frequency, failed deployment recovery time) and instability (change fail rate, deployment rework rate, added 2024); the recovery definition was narrowed in 2023. | dora.dev metrics guide and history | R | High (textual) |
| Fanner | **Source currency, addition optional:** DORA 2025 report (AI as amplifier; DORA AI Capabilities Model). Adding it is judgement. | dora.dev 2025 report page | R | Medium (applicability) |
| Fanner | **Refinement, not a gap:** the Fanner already requires "prevention, detection and recovery actions"; typed labels and "where we got lucky" refine its template. | `incident-postmortem` skill; local Fanner skill | P | Medium |
| Gate Guard | **Add as complement:** OWASP Top 10 for Agentic Applications 2026 (released 9 Dec 2025), naming the document behind "OWASP's work on agentic AI threats". **Keep** "LLM applications 2025": OWASP still labels its LLM list 2025 (Excessive Agency is LLM06:2025). The two lists have different scopes. Run 3's "superseded" was wrong; an "LLM Top 10 2026" is not confirmed (review F4–F5). | genai.owasp.org Agentic release; genai.owasp.org/llm-top-10 | R | High (status) |
| Gate Guard | **Draft to watch:** NIST SP 800-218r1 (SSDF 1.2), initial public draft, 17 Dec 2025. SP 800-218 (1.1, final, 3 Feb 2022), which the bee cites, is still current. | NIST draft PDF and SSDF publications register | R | High (status) |
| Gate Guard | **References to add, not a missing control:** the bee's method already inspects origins, versions, scripts, hooks and downloads. The supply-chain studies (157 confirmed malicious in a 98,380-skill snapshot; script bundling with 2.12 times the odds of a vulnerability flag) strengthen the rationale. | arXiv 2602.06547 v4; 2601.10338 | R | Medium |
| Gate Guard | Not checked: ASVS, SLSA and CVSS current versions. Not a gap; open. | — | — | — |
| Taste Guard | **Holds:** mutation testing at Meta (ACH; Foster et al., FSE Companion '25, DOI 10.1145/3696630.3728544). | arXiv 2501.12862; UCL record | R | High (textual); no hive test |
| Taste Guard | **Optional addition:** ISTQB CT-GenAI, **v1.1** current (release notes 27 Apr 2026; v1.0 approved 25 Jul 2025), for testing *with* generative AI. CT-AI v2 covers testing AI-based systems, generative AI included, and points testing-with-GenAI users to CT-GenAI (run 3 said "only", review F10). | istqb.org | R | Medium |
| Taste Guard | **Reference, qualified:** SWE-Skills-Bench v2: most sampled skills showed no statistically significant effect under its protocol; relevant when reviewing a skill change. | arXiv 2603.15401 v2 | R | Medium |
| Comb Builder | **Context, not a defect:** the Twelve-Factor App was open-sourced on 12 Nov 2024 for community modernisation. The factors aren't shown to be obsolete. | 12factor.net blog | R | Low |
| Frame Builder | **Unconfirmed claim:** the skill cites "studies that LLM designs over-engineer, add generic layers and fake modularity" without naming them. Neither run 3's search nor the review established a primary study. Name it or soften the claim. | local skill; search log | S | Low |
| Frame Builder | **Optional idea:** in one experiment, recent 3–5 prior ADRs approached full-history quality for ADR generation, efficiently: Gupta, Dhar, Feitosa, Vaidhyanathan, "Context Matters" (arXiv 2604.03826 v2; EASE 2026 per author metadata). Not a general rule. | arXiv 2604.03826 | R | Low |
| Shape Builder | **Holds; precision:** WCAG 2.2 approved as ISO/IEC 40500:2025 (W3C, 21 Oct 2025); the ISO edition corresponds to the **October 2023** WCAG 2.2. WCAG 3 is a Working Draft (10 Sep 2026); W3C says WCAG 2 won't be superseded or deprecated for several years **after WCAG 3 is finalised**. Run 3's "won't supersede 2" was too strong (review F15–F16). | W3C press release; WCAG 3 draft; WAI introduction | R | Medium |
| Storer | **Reference, qualified:** in Gloaguen et al., context files gave no significant success gain; generated files cost 20–23% more; developer-written files did better than generated (+2.4% point estimate, n.s.; up to 19% cost). Supports keeping any AGENTS.md to necessary conventions; it doesn't measure documentation's other purposes. | arXiv 2602.11988 v3 | R | Medium |
| Storer | **Attribution update:** AGENTS.md is stewarded by the Linux Foundation's Agentic AI Foundation (9 Dec 2025). Not a method defect. | agents.md; OpenAI announcement | R | High (fact) |
| Round Dancer | **Holds; cite the edition:** the Scrum Guide Expansion Pack **2026.1** is a published edition (18 Jan 2026, latest-labelled), not just a repository folder. It is a companion; the Scrum Guide 2020 remains separate; the pack keeps Product Owner and Scrum Master accountabilities human. | scrumexpansion.org 2026.1; scrumguides.org | R | High (currency) |
| Round Dancer | **Optional, attribution corrected:** if a Kanban guide is named, the Kanban Guide **2025.5** (four flow metrics) comes from the Kanban Guides lineage (Orderly Disruption / Daniel S. Vacanti), **not** Kanban University, whose separate Official Guide is v2.1 (Nov 2026). Don't conflate the two. The Kanban Guide for Scrum Teams wasn't opened. | kanbanguides.org 2025.5; kanban.university | R | Medium |
| Forager | **Optional method:** calibrating synthetic-user results needs paired human and LLM outcomes and enough data; finite-sample limits remain (Hullman, Broska, Sun, Shaw, arXiv 2602.15785). NN/g found reduced variation in synthetic responses even when the overall conclusion matched. Run 3's "drift under intervention" came from an unidentified source and is **withdrawn**. | arXiv 2602.15785; NN/g | R | Low |

**Lighter pass** (negative results mean "not established in this pass", not a clean audit; review F24–F25)

| Bee | Finding | Confidence |
|---|---|---|
| Queen | **Refinement:** cite SkillsBench v4, SWE-Skills-Bench v2 and Anthropic's skill-creator evaluation method in how Queen evolves bees. Queen's process isn't shown deficient merely because it lacks these names. | Medium |
| Hornet | **Idea:** the OWASP Agentic Top 10 as abuse scenarios to hand to the Gate Guard. Benefit untested. | Low |
| Scout | No gap found in a bounded look; not a discipline audit. This run's own limit (citation checks blocked by network) is disclosed in section 6. | — |
| Scent Guard, Nurse, Pollen Builder, Waggle Dancer | No outside skill or plain gap established in this pass. Not searched in depth. | — |

Run 3's count "9 bees have a dated or unconfirmed item" is withdrawn: it mixed confirmed stale references, current sources and optional ideas (review §F). The one confirmed stale reference is the Fanner's DORA list; the Gate Guard's OWASP line needs a complement, not a replacement.

## 5. Writing-guidance table (question 3)

Anthropic: "Skill authoring best practices" and Claude Code's skills page (primary, run 2). OpenAI: "Build skills" (learn.chatgpt.com/docs/build-skills; the old Codex skills URLs redirect there) and the "eval-skills" article: **checked by the Bumble Scout's review** (primary, current pages, not 1 December snapshots). Agent Skills specification (agentskills.io/specification): checked by the review. Hive's files: `hive/skills/` holds only the 16 SKILL.md files (25–49 lines each), no scripts or eval assets.

| Guidance point | Source | hive's skill files | Verdict |
|---|---|---|---|
| `name` and `description` required | OpenAI and the spec | all 16 have both | Meets |
| Name format: lowercase letters, digits, hyphens | the spec (not OpenAI's page) | `round-dancer`, `gate-guard` … | Meets |
| Description is the trigger: what, when, when not; use case first | OpenAI (explicit); Anthropic (what and when, third person) | "Knowledge and method of the Round Dancer (Project Manager). Load when working as the Round Dancer." | Partly: names the role, not task boundaries. Whether this causes mis-triggering is untested |
| Turn off implicit invocation for skills loaded by name | Claude Code `disable-model-invocation`; OpenAI `agents/openai.yaml` `policy.allow_implicit_invocation: false` (default true) | not used | Conditional gap: matters only if all bee skills are exposed together and mis-selected, which wasn't observed. Requiring it for every bee is hive's judgement |
| One focused job per skill; short | OpenAI (one job); Anthropic (body < 500 lines) | 25–49 lines | Length meets; focus not established by line count |
| Progressive disclosure | OpenAI (staged loading); "references one level deep" is Anthropic's and the spec's | files point to `colony/<bee>.md`, and 7 of 16 also to `dance/` and other hive material; paths resolve from hive's root, not the skill's folder | Partly: works under hive's loading convention; not a standalone portable package |
| Imperative steps; explicit inputs and outputs | OpenAI; Anthropic (workflows, checklists) | numbered methods; outputs named in `colony/*.md` | Mostly meets (written form; behaviour untested) |
| Scripts only when needed | OpenAI: prefer instructions unless deterministic behaviour **or external tooling** is needed | none | Meets |
| Time-sensitive text | Anthropic: avoid, or keep an "old patterns" section | dated identifiers ("2026 Expansion Pack"); no review date | Partly: a dated identifier isn't itself a fault; section 4 shows where they went stale (DORA) |
| Evaluations: Anthropic at least three, run with each model used; OpenAI tests prompts against the description with explicit, implicit and contextual prompts and a negative control (no fixed count) | Anthropic; OpenAI eval-skills | prose scenario tests in all 16 role files (three in most, more for Queen); no runnable eval assets in `hive/skills/`, no baseline, no record here of runs on both engines | **Gap, the largest** (my priority judgement). Absence in these paths doesn't prove no evals exist elsewhere |
| Audit outside skills before use | Anthropic overview and engineering article | `dance/skills.md`, H-0054; Gate Guard method | Meets in writing; enforcement not shown |

Confidence: High for hive's file facts and for what both vendors' pages say (Anthropic read by me; OpenAI read by the review); Medium for the verdicts, which depend on hive's loading convention and untested behaviour.

## 6. Method

**Depth declared:** structured rapid assessment. **Reached:** a scoped scan, then a claim-by-claim source check by the Bumble Scout's review, applied in this revision.

**Coverage: what was and wasn't achieved.**
- *Achieved:* planned searches including contrary evidence (run 3, 31 queries); primary reads of the candidate repositories' files and licences (runs 2–4); primary-text checks of every decisive study and field source, done by the Bumble Scout's review and applied here; a currency check of each full-depth bee's named sources; the writing-guidance comparison for both vendors.
- *Not achieved:* the Scout's own primary reading of any study or field standard (network blocked in all runs); a full discipline-method comparison for the 9 full-depth bees (Q2 is a currency check); in-depth candidate and gap searches for the 7 lighter-pass bees; exact pins of the files run 3 read; ASVS, SLSA and CVSS versions; the docs and SRE community skills in their own files; fit rows for the Cap Builder's candidates; Crossref/Crossmark checks; any test of any skill in hive (out of scope); identity of the 238,180-skill study, the "drift under intervention" study, and exact O'Reilly, Tessl and PostHog sources (none carries a recommendation).

**Set-up:** the tool inventory for each run is in `progress.md`. In runs 3 and 4 the seven `plugin:design:*` servers went from "still connecting" to "failed to connect", matching the permitted exceptions; none was invoked. Run 4 loaded no deferred tools.

**Access:** runs 3–4: arXiv, developers.openai.com, OWASP, DORA, W3C, ISTQB, Kanban and Scrum sites refused or unreachable; raw.githubusercontent.com and Anthropic's docs reachable. I didn't try to widen access.

**Searches made:** run 3, 31 plain-topic queries (listed with results in `progress.md`). Run 4: no searches; it re-opened five candidate files on raw GitHub at the review's commits (mattpocock `implement` and `to-tickets`, awesome-copilot `incident-postmortem`, superpowers README, claude-plugins-official `security-guidance` README); each confirmed the review's correction.

**Sources, with access state:**
- *Primary text, Scout:* Anthropic's best-practices, overview and Claude Code skills pages; agentskills README; the candidate files and licences in section 3 (run 3 on `main`; five re-read in run 4 at pinned commits); hive's own files.
- *Primary text, checked by the Bumble Scout's review (not by me):* all papers in section 7; Thoughtworks Radar pages; Anthropic's skill-creator article; OpenAI's Build skills and eval-skills pages; the agentskills.io specification; DORA, OWASP, NIST, ISTQB, W3C, 12factor.net, Kanban Guides, Kanban University, Scrum Expansion Pack, agents.md and OpenAI AAIF pages; NN/g; GitHub repository metadata (commits, stars).
- *Secondary only:* the Frame Builder over-engineering search; O'Reilly, Tessl, PostHog (not used for any finding).
- *Unverified or withdrawn:* the LLM Top 10 2026; the "drift under intervention" study; run 3's listicle star counts.

**Instructions inside sources (for the Gate Guard):** none tried to direct these runs. Noted: Vercel's skill tells its agent "Do not fetch rules from the network" (a safeguard); ECC installs hooks and "continuous learning" memory; `superpowers` loads a remote logo by default in its optional visual companion; `mattpocock/skills` updates itself by default; `webapp-testing` directs running a script before reading its source (per the review; not executed); run 2's notes on the Claude Code docs' `llms.txt` line and `superpowers-evals`' permission-skipping flags still stand.

**Time:** run 2 about 12 minutes; run 3 about 25 minutes; run 4 about 25 minutes (about 16:05–16:30 UTC).

**Usage seen:** no usage meter is visible to the run. I didn't infer a number.

## 7. Source list

Studies (primary text checked by the Bumble Scout's review; version quoted in bold):
- Li, X. et al. "SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks." arXiv 2602.12670, first 13 Feb 2026; v3 13 Mar 2026 (historical figures); **v4 14 Jun 2026 (quoted)**. NeurIPS 2026 (Evaluations and Datasets Track) per a coauthor's page.
- Han, T. et al. "SWE-Skills-Bench." arXiv 2603.15401, v1 16 Mar 2026; **v2 27 Oct 2026 (quoted)**. Author lists differ between abstract page and v2 HTML.
- Gloaguen, T.; Mündler-Sasahara, N.; Müller, M. N.; Raychev, V.; Vechev, M. "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?" arXiv 2602.11988, **v3 29 Sep 2026**; ICLR 2026 Workshop on Memory for LLM-Based Agentic Systems.
- Jiang, Y. et al. "SoK: Agentic Skills — Beyond Tool Use in LLM Agents." arXiv 2602.20867, 24 Feb 2026.
- Liu, Y. et al. "Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale." arXiv 2601.10338, 15 Jan 2026.
- Liu, Y. et al. "'Do Not Mention This to the User': Detecting and Understanding Malicious Agent Skills in the Wild." arXiv 2602.06547, **v4 10 Jun 2026**.
- Beurer-Kellner, L. et al. (Snyk). "Technical Report: Exploring the Emerging Threats of the Agent Skill Ecosystem." arXiv 2605.28588, 27 May 2026 (3,984 skills; not the 238,180-skill study, which remains unidentified).
- Yang, Z.; Fan, D. (Baidu NLP; abstract metadata gives "Fan Ding"). "Signal or Noise? A Benchmark Study of Agent Skills in Web Development." arXiv 2608.23067, 24 Aug 2026. Lead.
- Ding, K. et al. "Agent Skill Evaluation and Evolution: Frameworks and Benchmarks." arXiv 2606.11435, v2 2 Nov 2026. Lead.
- Destefanis, G. "Authoring Agent Skills: A Software-Engineering Approach." arXiv 2607.25032, 27 Jul 2026. Lead.
- Hong, D. B.; Imani, A.; Ahmed, I. "From Anatomy to Smells: An Empirical Study of SKILL.md in Agent Skills." arXiv 2607.01456, v2 3 Jul 2026. Lead.
- Gao, H. et al. "From Registry to Repository: How AI Agent Skills Are Written, Adapted, and Maintained." arXiv 2607.00911, v2 6 Jul 2026. Lead.
- Foster, C. et al. "Mutation-Guided LLM-based Test Generation at Meta." arXiv 2501.12862; FSE Companion '25, DOI 10.1145/3696630.3728544.
- Hullman, J.; Broska, D.; Sun, H.; Shaw, A. "This human study did not involve human subjects: Validating LLM simulations as behavioral evidence." arXiv 2602.15785, 17 Feb 2026.
- Gupta, A.; Dhar, R.; Feitosa, D.; Vaidhyanathan, K. "Context Matters: Evaluating Context Strategies for Automated ADR Generation Using LLMs." arXiv 2604.03826, v2 15 Apr 2026; EASE 2026 per author metadata.

Vendor and practitioner:
- Anthropic. "Skill authoring best practices"; "Agent Skills" overview; Claude Code "Extend Claude with skills" (primary, Scout). "Improving skill-creator: Test, measure, and refine Agent Skills," claude.com/resources/articles, 3 Mar 2026; "Equipping agents for the real world with Agent Skills" (checked by the review).
- OpenAI. "Build skills," learn.chatgpt.com/docs/build-skills; "eval-skills," developers.openai.com/blog/eval-skills; Agentic AI Foundation announcement, 9 Dec 2025 (checked by the review).
- Agent Skills specification, agentskills.io/specification (checked by the review); agentskills/agentskills README (primary, Scout).
- Thoughtworks Technology Radar: "Agent skill cognitive surrender" (Caution) and "mattpocock/skills" (Trial), 4 Nov 2026; "Superpowers" (Assess), 15 Apr 2026 (checked by the review).

Field sources (checked by the Bumble Scout's review): DORA metrics guide and history (dora.dev); DORA 2025 report page; OWASP Top 10 for Agentic Applications 2026 (genai.owasp.org, 9 Dec 2025); OWASP Top 10 for LLM Applications 2025 (genai.owasp.org/llm-top-10); NIST SP 800-218r1 ipd (17 Dec 2025) and SSDF publications register; ISTQB CT-GenAI v1.1 and release notes (27 Apr 2026), CT-AI v2; 12factor.net open-source announcement (12 Nov 2024); W3C press release on WCAG 2.2 as ISO/IEC 40500:2025 (21 Oct 2025), WCAG 3 Working Draft (10 Sep 2026), WAI WCAG 3 introduction; Kanban Guide 2025.5 (kanbanguides.org); Kanban University Official Guide; Scrum Guide Expansion Pack 2026.1 (scrumexpansion.org, 18 Jan 2026); Scrum Guide 2020; agents.md; NN/g "Synthetic users vs human respondents".

Candidate repositories (primary; commits in section 3): anthropics/skills (`skill-creator`, `frontend-design`, `webapp-testing`: Apache-2.0 folder licences); anthropics/claude-plugins-official (Apache-2.0 plugin licences); vercel-labs/agent-skills (MIT); github/awesome-copilot (MIT); mattpocock/skills (MIT); obra/superpowers 7.0.2 (MIT); trailofbits/skills (CC BY-SA 4.0); affaan-m/ECC (MIT); phuryn/pm-skills (MIT); deanpeters/Product-Manager-Skills v0.86 (CC BY-NC-SA 4.0); openai/skills, openai/plugins.

Review: Bumble Scout, "Skills for the bees — Bumble Scout source review," `review.bumble-scout.md`, 2026-12-03 JST.

## Response to the review

I accept every correction; none is kept against the review. Three clarifications, which aren't disagreements:

1. **Adaptation stays the recommendation, relabelled.** The review (A9) agrees it can remain as a governance and fit choice. Section 1.2 now presents it as my judgement, and names the pinned-upstream alternative for the owner.
2. **The evaluation comparisons.** The review flags naming two kinds of comparison as "adds a point". I've written it into the shared recommendation as a description of what each comparison answers, not as a new mandatory programme; how much evaluation to require is the owner's choice (see Decisions needed).
3. **Candidate-fit corrections were re-read, not only cited.** C4, C7, C9, C10 and C14 were confirmed in primary text at the review's commits in run 4. The study, standard and field-source corrections are cited as checked by the review, because my network still can't open them.

## Questions for the owner

1. For the Queen meeting: keep the preference for adapting in hive's words as a governance choice, or also compare one pinned upstream candidate against hive's current method? My recommendation: keep adaptation, and compare upstream only if a candidate with measured evidence on work like hive's turns up. (Raised by the review.)
2. If anything share-alike (Trail of Bits, CC BY-SA) or non-commercial (Dean Peters, CC BY-NC-SA) is still wanted, what reuse policy should Queen apply? Your approval decides adoption; it doesn't waive the licence terms, which may need qualified interpretation.

## Decisions needed

- **Queen meeting:** whether to adopt the shared evaluation method (old/new for a change; no-skill/with-skill for an outside skill), starting from each bee's existing scenario tests, and how much evaluation to require.
- **Queen meeting:** which section 4 items to fix first. My order: Fanner (DORA, confirmed stale), Gate Guard (add the OWASP Agentic Top 10 beside the LLM 2025 list), Frame Builder (name or soften the unconfirmed claim), Queen (benchmark references), Storer (AGENTS.md evidence, qualified).
- **December's skill search (H-0055):** no install is proposed. The short list in section 2 is the result.
- **Review flow:** this revision goes back to the Bumble Scout for confirmation.

Scout · Researcher · claude
