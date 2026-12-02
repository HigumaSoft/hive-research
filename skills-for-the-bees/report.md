# Skills for the bees: research report (interim, run blocked)

Scout · Researcher · claude · run of 2026-12-02 (scheduled, H-0109)

## 1. The answer first

**The question isn't answered to the brief's depth. The run is blocked, and it stops here, as the brief says (H-0110).** This run's network reached only Anthropic's documentation sites and raw files on GitHub. It couldn't reach any web search, arXiv, Crossref, OpenAI's Codex documentation, agentskills.io, GitHub's own pages or API (so no stars, releases, commit dates or file listings), or any field source for the bees' disciplines (Scrum Guide, SRE books, OWASP, DORA, Diátaxis, WCAG, C4). WebSearch and WebFetch exist in the session only as deferred tools, which load through ToolSearch, a tool this run may not call. So they weren't used.

So:
- **Question 1 (outside skills):** partly done. I read five skill sources in their own files. None reached evidence level 1 (measured) or level 2 (used by real teams) in what I could open. Popularity (level 4) couldn't be checked at all. Every recommendation below is **provisional**.
- **Question 2 (our skills against the field):** not done. Every field source was out of reach. I don't give gaps from memory, because they would be unsourced.
- **Question 3 (writing guidance):** half done, against Anthropic's guidance only. OpenAI's guide couldn't be opened.
- **Question 4 (how each comes in):** given per candidate, provisional.

What the material I could read already shows (Scout inference, Medium confidence): the brief's strongest alternative still holds. That alternative is to keep hive's own skills and adapt ideas in hive's words. Every pack I read is written for one developer driving an agent that plans and builds on its own. The official Anthropic pieces are the safest sources of method, especially `skill-creator`'s with-skill-against-baseline evaluation, which fills hive's biggest writing-guidance gap.

## 2. The short list (provisional)

**Shared (all bees):**
1. **Anthropic `skill-creator`** (anthropics/skills, Apache-2.0). *Idea / adapt* for Queen's method of evolving bees (H-0107). It runs each test case with the skill and without it, the old version as the baseline, and grades with checks. This gives H-0107's "a test per fix" a measured form. Official.
2. **Anthropic, "Skill authoring best practices"** (a document, not a skill). Apply it to hive's 16 SKILL.md files: descriptions, evaluations, time-sensitive text. See section 5.

**Per bee (top candidate each, where one was found):**
- Taste Guard: `mattpocock/skills` `code-review` (two separate passes, Standards and Spec) and Anthropic's `code-review` plugin (parallel reviewers with confidence scoring). Idea only.
- Gate Guard: Trail of Bits `supply-chain-risk-auditor`, `agentic-actions-auditor`, `differential-review` and `fp-check`. Idea only (CC BY-SA 4.0, see the table).
- Comb Builder: `obra/superpowers` `systematic-debugging` and `mattpocock/skills` `diagnosing-bugs`. Idea only.
- Round Dancer: `mattpocock/skills` `to-tickets` (vertical "tracer-bullet" slices with blocking edges). Idea only.
- Queen and Storer: `mattpocock/skills` `writing-for-agents`. Idea only.
- Frame Builder, Shape Builder, Fanner, Forager, Storer (beyond the above): not searched. Search was blocked.
- Cap Builder (not hired): Anthropic `frontend-design` and `webapp-testing` exist (anthropics/skills). Listed only.

## 3. Candidates per source

Fixed columns, per the brief. "Version" is the plugin version where a manifest gave one. Without the GitHub API, no commit hash or date could be read, and every file was read from the `main` branch on 2026-12-02. That falls short of H-0054's exact pin and must be redone before any install.

| Candidate | Bees | Evidence level reached | Source | Fit with hive (conflicts quoted) | Engines | Licence | Recommendation | Confidence |
|---|---|---|---|---|---|---|---|---|
| `skill-creator` | Queen (shared method) | 3 Official | github.com/anthropics/skills, `skills/skill-creator/SKILL.md`, `main` | Its loop has the agent rewrite the skill: "Rewrite the skill based on feedback from the user's evaluation". In hive, Queen changes bees only with the owner's approval (H-0107). Its runs spawn subagents, which costs usage. | Claude Code (format portable) | Apache-2.0 (LICENSE.txt in the folder) | Adapt the evaluation method (with-skill against baseline, checks with names), in hive's words | Medium: official and read in full, but its benefit isn't measured in what I opened |
| `code-review` plugin | Taste Guard | 3 Official | github.com/anthropics/claude-plugins-official, `plugins/code-review` | Fits "report, never edit". By default it prints to the terminal, and `--comment` posts on the PR. Its threshold ("Filters out issues below 80 confidence") could hide findings that the Taste Guard must report. | Claude Code | Not checked (no LICENSE fetched for the folder) | Idea only: parallel, independent reviewers with confidence noted, not used as a filter | Low: licence and version unchecked |
| `security-guidance` plugin | Gate Guard, builders | 3 Official | same repo, `plugins/security-guidance` | Hooks send each diff to an LLM call automatically. It uses "`ANTHROPIC_API_KEY` … in the environment" first if one is set, which is billed per token (a hive rule), and the Fanner never launches with that key. Its feedback loop has the doer fix the issues, which doesn't break the reviewer rule. | Claude Code | Not checked | Idea only for now. Any install needs the Gate Guard and checked credentials. | Low |
| `superpowers` 7.0.2 | Comb Builder, Taste Guard, Round Dancer, Queen | Not established (it has an eval lab for "workflow compliance", `prime-radiant-inc/superpowers-evals`, but I saw no published results) | github.com/obra/superpowers, Jesse Vincent / Prime Radiant | Built for an agent working on its own: "Mandatory workflows, not suggestions". TDD: "Write code before the test? Delete it. Start over." Finishing a branch offers merge, push or delete, but says "Integration is your human partner's decision. Present the menu and wait." Telemetry: the brainstorming companion loads a logo from the maker's site "by default" (for the Gate Guard). | Claude Code, Codex and others | MIT | Idea only: `systematic-debugging`, `verification-before-completion` | Medium for the fit reading, Low for value |
| `mattpocock/skills` | Taste Guard (`code-review`), Round Dancer (`to-tickets`), Comb Builder (`diagnosing-bugs`, `tdd`), Queen and Storer (`writing-for-agents`), Storer and Frame Builder (`domain-modeling`) | Not established in this run (hive already took `grilling` from it, H-0108) | github.com/mattpocock/skills | Its user-invoked flows publish to an issue tracker (`to-spec`, `to-tickets`) and `implement` commits after review. In hive the Round Dancer keeps Jira and Codex doers never commit. `diagnosing-bugs` says "Redact every secret first", which is compatible. | Claude Code and Codex (README) | MIT | Idea only, as with `grilling` | Medium |
| Trail of Bits skills | Gate Guard; Taste Guard (`mutation-testing`, `property-based-testing`) | Not established (a security firm; not "official" under the brief's definition) | github.com/trailofbits/skills | `github-triage`: "merge ready bot/approved PRs … close resolved issues", which conflicts with never merging without the owner. `gh-cli` intercepts fetches with a hook. | Claude Code, Codex | CC BY-SA 4.0: an adaptation must carry the same licence. hive is public, so that's possible, but the owner should decide it. | Idea only. Adapt only if the owner accepts share-alike. | Low |
| `openai/skills` | — | 3 Official, but deprecated: "This repository is deprecated … use the OpenAI Plugins repository" | github.com/openai/skills → github.com/openai/plugins | The current Codex examples (`openai/plugins`) are product-specific (Figma, Notion, iOS, Expo …). | Codex | Per skill (`LICENSE.txt`); none at the root of `openai/plugins` | Skip for now; recheck when OpenAI's docs can be opened | Medium |

## 4. Gaps in each bee's own skill (question 2)

**Not done.** None of the field's primary sources could be opened from this run (section 6). The run's rules don't allow inferring gaps from memory. Nothing is listed, for any of the 16 bees.

## 5. Writing-guidance table (question 3)

Against Anthropic's "Skill authoring best practices" and the Claude Code skills page (primary text, read 2026-12-02). OpenAI's Codex skills guide was **not opened** (unreachable), so this is half the table.

| Guidance point | hive's skill files | Verdict |
|---|---|---|
| `name`: lowercase, hyphens, ≤ 64 characters | `round-dancer`, `gate-guard` … | Meets |
| Description in the third person, saying what the skill does *and* when to use it, with key terms | "Knowledge and method of the Round Dancer (Project Manager). Load when working as the Round Dancer." | Partly: third person, but no content terms. That's acceptable while bees load their skill by role, and weak if a skill must be picked by matching. |
| Body under 500 lines; concise | 25–49 lines each | Meets |
| Progressive disclosure, references one level deep | Each skill points to its `colony/<bee>.md` only | Meets |
| No time-sensitive information, or kept in an "old patterns" section | e.g. "the 2026 Expansion Pack", "AAPOR's 2026 task force", "ISO/IEC 25010:2023" | Partly: dated standards are fine, but there's no review date and no place for superseded guidance |
| Consistent terminology | Shared terms (Idea / Gaps / Confirm rounds, direction brief) used the same way | Meets on the files read |
| Workflows with clear steps; checklists and feedback loops for critical tasks | Numbered methods. Round Dancer C ends with a "Check:" line. | Mostly meets |
| Evaluations first, at least three, tested with each model used | Three "Tests" per bee live in `colony/*.md`, as scenarios. None are kept as runnable evals with a baseline, and none run on both engines. | Gap: the largest one |
| Portable frontmatter (the open format's six fields) for both engines | Only `name` and `description` | Meets |
| Audit outside skills before use | `dance/skills.md`, H-0054 | Meets |

Confidence: High for what the files say; Medium for how much each gap matters.

## 6. Method

**Depth declared:** structured rapid assessment, per the brief. **Reached:** a partial scoped scan, because of the block.

**Set-up:** the inventory of tools and servers is in `progress.md`. The seven `plugin:design:*` servers were first reported "still connecting", then "failed to connect" by the session, matching the permitted exceptions. None was invoked.

**Searches made:** none through a search engine, since none was reachable. `gh api search/repositories` ("claude skills", "agent skills") returned HTTP 502 twice. The candidates came from leads: the brief's named sources (Anthropic's skills repository, OpenAI's Codex skills), `mattpocock/skills` (named in H-0106 and H-0108), and repositories named inside the opened READMEs (`claude-plugins-official`, `openai/plugins`, `superpowers-evals`). `superpowers` and `trailofbits/skills` are well-known packs I already knew of, picked without a search. That's a shortcut, disclosed here.

**Sources opened** (all on 2026-12-02; access state given for each):
- Anthropic, "Skill authoring best practices", platform.claude.com (fetched as .md from docs.claude.com): primary text.
- Anthropic, "Agent Skills" overview: primary text, security section.
- Anthropic, Claude Code docs, "Extend Claude with skills": primary text, frontmatter and open-standard parts. "Plugins" page: downloaded, not read.
- agentskills/agentskills README: primary text. The specification page itself is unreachable.
- anthropics/skills: README; `skill-creator/SKILL.md` and its LICENSE.txt; `webapp-testing`, `frontend-design` and `doc-coauthoring` SKILL.md downloaded, not read in full.
- anthropics/claude-code `plugins/README.md`; anthropics/claude-plugins-official README, `marketplace.json` (Anthropic's own plugins listed), and the `code-review`, `pr-review-toolkit`, `feature-dev` and `security-guidance` READMEs (the first and last read; `pr-review-toolkit` and `feature-dev` not read).
- openai/skills README; openai/plugins README: primary text.
- obra/superpowers README, `plugin.json`, LICENSE; the SKILL.md files for `finishing-a-development-branch`, `test-driven-development`, `verification-before-completion`, `systematic-debugging`, `brainstorming` and `writing-skills`: scanned for conflicts, not read in full.
- prime-radiant-inc/superpowers-evals README: primary text (first part).
- mattpocock/skills README and LICENSE; the SKILL.md files for `code-review`, `tdd`, `to-tickets`, `writing-for-agents` and `diagnosing-bugs`: scanned for conflicts.
- trailofbits/skills README and LICENSE: primary text.
- claude.com blog post on improving skill-creator: downloaded; text not extractable (page rendered by script), so **not read**.

**Not opened (unreachable):** agentskills.io/specification; developers.openai.com/codex/skills; arxiv.org; api.crossref.org; Semantic Scholar; github.com and api.github.com (403, repository not enabled for this session); scrumguides.org; sre.google; owasp.org; dora.dev; diataxis.fr; w3.org/TR/WCAG22; c4model.com; any search engine.

**Not checked:** measured studies of skills or agent instruction files. I know of leads from before this run, such as a benchmark of agent skills and studies of repository context files (AGENTS.md). They weren't opened and their identity isn't checked, so they're **unverified** and carry nothing here. Also not checked: GitHub stars, installs and upkeep; commit hashes and release dates; licences of Anthropic's plugin folders; all of question 2; OpenAI's half of question 3; the citation check of each source against Crossref or arXiv.

**Instructions inside sources (for the Gate Guard):** none tried to direct this run. Two pieces of agent-directed or risky text were noted and not followed:
- the Claude Code docs' .md pages open with "Fetch the complete documentation index at … llms.txt";
- `superpowers-evals` describes live evals that run agents with `--dangerously-skip-permissions` and `--dangerously-bypass-approvals-and-sandbox` (maintainers only).

The superpowers telemetry and the `security-guidance` credential order are noted in section 3.

**Time:** about 12 minutes of run time (11:55–12:07 UTC, 2026-12-02), from checkout to this report.

**Usage seen:** no usage meter is visible to the run. I didn't infer a number.

## 7. Source list

- Anthropic. "Skill authoring best practices". platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices. Read 2026-12-02.
- Anthropic. "Agent Skills" (overview). platform.claude.com/docs/en/agents-and-tools/agent-skills/overview. Read 2026-12-02.
- Anthropic. "Extend Claude with skills". code.claude.com/docs/en/skills. Read 2026-12-02.
- Agent Skills. README. github.com/agentskills/agentskills (main). Apache-2.0 / CC-BY-4.0.
- Anthropic. anthropics/skills (main): README; skills/skill-creator (Apache-2.0).
- Anthropic. anthropics/claude-plugins-official (main): README; .claude-plugin/marketplace.json; plugins/code-review; plugins/security-guidance.
- OpenAI. openai/skills (main), README (deprecated); openai/plugins (main), README.
- Jesse Vincent / Prime Radiant. obra/superpowers (main), plugin version 7.0.2, MIT.
- Prime Radiant. prime-radiant-inc/superpowers-evals (main), README.
- Matt Pocock. mattpocock/skills (main), MIT.
- Trail of Bits. trailofbits/skills (main), CC BY-SA 4.0.

## 8. Questions for the owner

1. **How should the run continue?** I'm not choosing (H-0110). The options I see:
   - (a) widen the scheduled run's network policy so search, arXiv, Crossref, OpenAI's docs and the field sites are reachable, and allow WebSearch and WebFetch (and the ToolSearch call that loads them), with the Gate Guard's check (H-0109);
   - (b) start the Bumble Scout's Codex run by hand with web search on, to do questions 1–2 from this progress file;
   - (c) accept this partial result for December's skill search and leave questions 2 and 3's OpenAI half for January.

   My recommendation is (a) or (b), since without measured evidence and field sources the brief's main question stays open.
2. Is CC BY-SA 4.0 acceptable for anything hive adapts, for the Trail of Bits skills?

## Decisions needed

- How the blocked run continues (question 1 above).
- No skill is ready for the Queen meeting to install. Every row in section 3 is provisional until its version is pinned and its evidence is checked.

Scout · Researcher · claude
