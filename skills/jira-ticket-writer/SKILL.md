---
name: jira-ticket-writer
description: Prepares all the data for a Jira ticket and writes a detailed, well-structured description that is easy for humans to read AND precise enough for an AI coding agent to execute. Covers bugs, stories, tasks (technical work), spikes, epics and sub-tasks, adapting to whatever issue types the target project actually uses; gathers context, fills gaps, writes testable acceptance criteria, sets fields, and (when a Jira/Atlassian integration is available) creates the issue after the user confirms. Use this skill whenever the user wants to create, draft, write, refine, rewrite, improve or split a Jira ticket, issue, story, bug report, task, epic or backlog item, or turns notes, specs, Slack threads, error logs, meeting notes or code changes into tickets, even if they don't say "Jira" explicitly (e.g. "make a ticket for this", "log this bug", "write this up for the backlog").
---

# Jira Ticket Writer

> **Agent-agnostic.** This skill works in any coding agent (Claude Code, Codex, Antigravity, Cursor, …). Where it names specific tools, file paths or commands, those are examples — map them to whatever *your* agent actually exposes, and skip steps that need a capability you don't have.

Turn messy input (a sentence, a Slack thread, a stack trace, a spec, a diff) into a ticket that:

- a **human** can understand in 30 seconds (why it matters, what done looks like), and
- an **AI agent** can pick up and finish without asking follow-up questions (where to look, constraints, how to verify).

The two audiences want the same thing: explicit context, clear scope, and an objective definition of done. Vague tickets fail both.

## Workflow

Follow these phases in order. Don't skip phase 5 — creating a wrong ticket in someone's Jira is worse than asking once.

### Phase 1 — Gather the raw data

Collect everything available before writing. Sources, in priority order:

1. **What the user gave you**: message text, attached files, pasted logs, screenshots, links.
2. **Conversation history**: earlier decisions, code discussed, constraints mentioned.
3. **Jira itself** (if you have a Jira integration — see the **Jira fields & creation** section below):
   - Search for **duplicates** first with JQL (e.g. `project = ABC AND text ~ "login timeout" AND statusCategory != Done`). If a likely duplicate exists, show it and ask whether to proceed, link, or comment instead.
   - Fetch the **parent epic** or related issues for context and linking.
   - Read the project's **issue types and required fields** so the ticket can actually be created.
4. **Codebase** (if you have repo/file access): locate relevant files, functions, tests, and the test command. Real paths are the single most valuable thing for an agent reader.
5. **Linked docs** (Confluence, specs, designs) if an integration or URL is available.

Extract into a working fact sheet (internal, not shown verbatim):
problem/goal · who is affected · evidence (errors, metrics, repro) · scope · constraints · dependencies · unknowns.

### Phase 2 — Classify the ticket

Pick the type; it decides the template (the **Templates** section below):

| Signal | Type |
|---|---|
| Something worked / should work and doesn't | **Bug** |
| New user-facing capability or behaviour | **Story** |
| Technical work with no direct user-visible change (refactor, upgrade, config, infra, chore) | **Task** |
| Open question; outcome is knowledge or a decision, not shipped code | **Spike** |
| Multiple stories toward one outcome, > ~1 sprint | **Epic** (+ child stories) |
| A concrete step of a parent ticket | **Sub-task** |

These are conceptual types. Projects differ: some have no Task or Spike, some call a Story a "Feature", some teams track technical work as Stories. Map to the project's real issue types:

1. If the user or project conventions specify a type, use it.
2. Otherwise use the matching type from the project's issue-type metadata.
3. If the type doesn't exist, use the closest available one (Task → Story; Spike → Task or Story with a `spike` label) and keep this skill's template for the content.

Without a Jira integration, use the conceptual type and mention it can be adjusted to the project's types.

If the input is too big for one ticket (more than ~5 acceptance criteria, multiple independent deliverables, or "and also…"), **propose a split**: one epic or parent plus vertically sliced children. Each child must deliver something testable on its own.

### Phase 3 — Fill the gaps

Compare the fact sheet against the chosen template. For each missing item decide:

- **Can infer safely** → fill it in and list it under *Assumptions* in the ticket.
- **Can't infer and it changes scope or correctness** (e.g. which environment, expected behaviour, target users) → ask.

Ask at most 3 questions, in one message, only for blocking gaps. Never stall on non-blocking details — write `TBD` or an assumption instead. If the user says "just write it", proceed with assumptions clearly marked.

### Phase 4 — Write the ticket

Use the template for the type from the **Templates** section below. Writing rules:

**Summary (title)**
- Imperative verb + object + context, ≤ ~80 characters. `Fix login timeout on Safari when SSO session expires`, not `Login broken`.
- Bugs: describe the faulty behaviour, not the fix you guess. Searchable keywords first.

**Description — human layer (top)**
- Open with 1–3 sentences: *what* and *why it matters* (user/business impact). A reader who stops here should still know whether they care.
- Plain language, short paragraphs, define acronyms once.

**Description — agent layer (below)**
- **Context / where to look**: file paths, modules, endpoints, tables, feature flags, related PRs/tickets. Use real identifiers in `code` formatting.
- **Constraints**: what must not change (APIs, schemas, performance budgets, backwards compatibility, libraries allowed).
- **Out of scope**: explicit non-goals — agents tend to over-build without them.
- **Verification**: exact commands or steps to prove it works (`npm test -- auth`, a curl call, a URL to click).

**Acceptance criteria** — the core of the ticket (details in the **Quality checklist** section below):
- Numbered, each one independently testable, binary pass/fail.
- Prefer Given / When / Then for behaviour; plain checklist items for tasks.
- Cover the happy path, at least one edge/error case, and non-functional needs when relevant (performance, accessibility, security, logging, i18n).
- No vague words: "fast", "user-friendly", "properly", "etc." → replace with measurable statements.

**Never invent facts.** Don't fabricate file paths, error messages, metrics, owners or deadlines. Unknown = `TBD` or an open question. Clearly separate *observed* facts from *assumptions*.

**Sensitive data**: strip secrets, tokens, passwords, personal data and customer identifiers from logs before including them. Mention that you redacted.

### Phase 5 — Quality gate and preview

Run the checklist in the **Quality checklist** section below silently and fix failures. Then show the user a preview:

1. The proposed **fields** as a compact table (project, type, summary, priority, labels, components, epic/parent, assignee, story points if used, links).
2. The **full description** rendered as markdown.
3. **Assumptions and open questions** (if any).

Ask for confirmation or edits. Apply edits and re-preview only the changed parts.

### Phase 6 — Create (or hand off)

- **Jira integration available**: after explicit confirmation, create the issue (and children / links) following the **Jira fields & creation** section below. Report back the issue key(s) and URL(s). If creation fails on a field, fix the field (often a required custom field or wrong issue type name) and retry once; otherwise tell the user exactly what failed.
- **No integration**: deliver the final ticket as copy-paste-ready markdown (Jira Cloud's editor accepts markdown on paste), and mention that connecting a Jira integration would let you create it directly.

Never create, edit, transition or delete issues without confirmation from the user in this conversation.

## Priority guidance

Propose a priority only with a stated reason; the user decides.

- **Highest/Blocker**: production down, data loss, security exposure, no workaround.
- **High**: major feature broken for many users or a key deadline, workaround is painful.
- **Medium**: default for planned work and bugs with a reasonable workaround.
- **Low**: cosmetic, nice-to-have, rare edge case.

---

## Templates

Each template has a **human layer** (top) and an **agent layer** (bottom). Remove sections that genuinely don't apply rather than filling them with filler — but never drop *Acceptance criteria*, *Out of scope* or *Verification*.

Contents: Bug · Story · Task · Spike · Epic · Sub-task

---

### Bug

**Summary:** `<Faulty behaviour> when <condition> [in <area/env>]`
e.g. `Checkout returns 500 when cart contains a discounted bundle`

~~~markdown
## Summary
<1–3 sentences: what is broken, who is affected, impact (users, revenue, frequency).>

## Environment
- Environment: <prod / staging / local>
- Version / build / commit: <x.y.z or SHA>
- Platform: <browser + version / OS / device / API client>
- Account / tenant type: <e.g. free plan, EU region — no personal data>
- Feature flags: <relevant flags and their state>

## Steps to reproduce
1. <precondition / starting state>
2. <action>
3. <action>
Reproducibility: <always / intermittent ~N% / once>

## Expected result
<What should happen.>

## Actual result
<What happens instead. Include exact error text.>

## Evidence
- Error / stack trace (redacted) — most relevant lines only:

      <trimmed log line 1>
      <trimmed log line 2>

- Screenshots / recordings: <links>
- Logs / traces / dashboards: <links, request IDs, timestamps with timezone>
- First seen: <date/time, release> · Frequency: <count / %>

## Workaround
<Known workaround, or "None known".>

---

## Technical context (for implementers & agents)
- Suspected area: `<path/to/file.ext>` -> `<functionName>` (<confidence: confirmed / suspected>)
- Related: <PRs, commits, tickets, incidents>
- Likely cause (hypothesis, not confirmed): <...>

## Constraints
- <e.g. Do not change the public API response shape>
- <e.g. Fix must be backwards compatible with clients >= v3.2>

## Out of scope
- <Related issues that should NOT be fixed here>

## Acceptance criteria
1. Given <state>, when <action>, then <expected result>.
2. A regression test reproducing the original bug is added and passes.
3. <Edge / error case handled>.

## Verification
- `<test command>`
- Manual: <steps to confirm in staging>

## Assumptions / open questions
- <...>
~~~

---

### Story

**Summary:** `<Verb> <capability> for <user/persona>` e.g. `Allow admins to export audit log as CSV`

~~~markdown
## User story
As a <persona>, I want <capability> so that <benefit/outcome>.

## Background
<Why now: problem, user feedback, metric, business goal. Link to research/spec.>

## Scope
**In scope**
- <...>

**Out of scope**
- <explicit non-goals>

## Acceptance criteria
1. Given <context>, when <action>, then <outcome>.
2. Given <context>, when <action>, then <outcome>.
3. Error case: given <invalid input/state>, when <action>, then <clear message/behaviour>.
4. Non-functional: <performance / accessibility (WCAG 2.1 AA) / permissions / analytics event / i18n>.

## Design & UX
- Designs: <Figma link / screenshots> · Copy: <final text or "TBD by <role>">

---

## Technical context (for implementers & agents)
- Entry points: `<path/to/module>`, `<API endpoint>`, `<component>`
- Data: <tables, models, schemas affected>
- Similar existing implementation to follow: `<path>` (pattern to reuse)
- Feature flag: `<flag_name>` (default off)

## Constraints
- <libraries allowed / must not add dependencies / API contract / performance budget>

## Dependencies
- Blocked by / blocks: <ticket keys> · Teams: <...>

## Verification
- `<test command>` · Manual: <steps>

## Assumptions / open questions
- <...>
~~~

---

### Task (technical work)

**Summary:** `<Verb> <object> [to <purpose>]` e.g. `Upgrade PostgreSQL client to v16 to remove deprecated auth`

Use for refactors, upgrades, config, infra and chores. Acceptance criteria are checklist-style.

~~~markdown
## Goal
<What changes and why (risk removed, cost saved, enables X).>

## Current state
<How it works today, with identifiers.>

## Desired state
<How it should work after.>

## Scope
**In scope**
- <...>

**Out of scope**
- <explicit non-goals>

## Acceptance criteria
- [ ] <checkable outcome, e.g. "All services build against client v16">
- [ ] <no behaviour change / regression check>
- [ ] <tests / CI green, docs updated if operational>

---

## Technical context (for implementers & agents)
- Affected code / config: `<path>`, `<service>`, `<pipeline>`
- Similar previous change to follow: `<PR / path>`

## Constraints
- <e.g. zero downtime / no public API change / must stay compatible with X>

## Rollout / rollback
- Rollout: <steps, feature flag, order of deploys> · Rollback: <how to revert safely>

## Dependencies
- Blocked by / blocks: <ticket keys> · Teams: <...>

## Verification
- `<test command>` · Manual: <steps>

## Assumptions / open questions
- <...>
~~~

---

### Spike (investigation)

**Summary:** `Spike: <question to answer>` e.g. `Spike: Evaluate replacing Elasticsearch with Postgres full-text search`

~~~markdown
## Question
<The single question this spike must answer.>

## Why it matters
<Decision this unblocks, and what happens if we guess wrong.>

## Timebox
<e.g. 2 days. Stop and report when the timebox ends, even if incomplete.>

## Options / hypotheses to evaluate
1. <Option A>
2. <Option B>

## Evaluation criteria
- <performance target, cost, effort, risk, team skills, ...>

## Out of scope
- Production implementation.

## Deliverables (acceptance criteria)
- [ ] Written recommendation with rationale at <Confluence page / ticket comment>
- [ ] Comparison of options against the criteria
- [ ] Follow-up tickets drafted for the recommended path
- [ ] <Prototype / benchmark results, if applicable>
~~~

---

### Epic

**Summary:** `<Outcome-oriented name>` e.g. `Self-serve SSO setup for enterprise customers`

~~~markdown
## Outcome
<What changes for users/business when this epic is done.>

## Problem & context
<Evidence: data, feedback, strategy link.>

## Success metrics
- <metric: baseline -> target, by when>

## Scope
**In scope**
- <capability>
**Out of scope**
- <...>

## Child work (vertical slices, each independently shippable)
1. <Story: ...>
2. <Story: ...>
3. <Task: ...>

## Risks & dependencies
- <...>

## Done when
- [ ] All child issues done
- [ ] Success metric instrumented
- [ ] Docs / announcement / support enablement complete
~~~

---

### Sub-task

Short. The parent holds the context; link to it.

~~~markdown
Part of <PARENT-KEY>: <one-line reminder of parent goal>.

## What
<Concrete step.>

## Where
`<path / service>`

## Done when
- [ ] <checkable outcome>
- [ ] <test added / passing>
~~~

---

## Quality checklist

Run before showing the preview. Fix every failure you can; list the rest as open questions.

### 1. Definition of Ready (all ticket types)

- [ ] Title is specific, searchable, ≤ ~80 chars, starts with a verb (bugs: describes the symptom).
- [ ] First 1–3 sentences explain *what* and *why* without needing to read further.
- [ ] Type matches the work (bug vs story vs task vs spike) and exists in the target project.
- [ ] Acceptance criteria exist, are numbered, and are testable.
- [ ] Out of scope is stated.
- [ ] Verification steps or commands exist.
- [ ] Dependencies and blockers are named (or "None").
- [ ] Assumptions are separated from observed facts.
- [ ] No secrets, tokens, passwords, personal or customer data.
- [ ] No invented file paths, metrics, error messages, owners or dates.
- [ ] Links (designs, logs, PRs, parent epic) included where known.
- [ ] Small enough for one sprint (otherwise split).

### 2. INVEST (stories)

- **Independent** — can be built and shipped without waiting on another story where possible.
- **Negotiable** — describes the outcome, not a locked implementation (unless a constraint requires it).
- **Valuable** — the "so that" names a real benefit to a user or the business.
- **Estimable** — enough detail for the team to size it.
- **Small** — fits in a sprint; ≤ ~5 acceptance criteria is a good signal.
- **Testable** — every AC can be verified pass/fail.

### 3. Acceptance criteria rules

Good AC:
- Describe **observable behaviour or outcomes**, not implementation steps.
- Are **binary**: someone else could check it and agree on pass/fail.
- Use **concrete values**: "responds in < 300 ms at p95", "shows error 'Email already in use'", "max 50 items per page".
- Cover: happy path · at least one error/edge case · permissions/roles · non-functional needs when relevant.
- Given/When/Then for user behaviour; checklist form for tasks.

Rewrite these vague words: *fast, quick, easy, intuitive, user-friendly, properly, correctly, robust, scalable, should work, handle errors, etc., and so on, as needed, TBD (without owner)*.

| Vague | Testable |
|---|---|
| The page should load fast | Dashboard renders first data in < 2 s on a 4G connection (Lighthouse, p75) |
| Handle invalid input | Given an email without "@", when the user submits, then the field shows "Enter a valid email" and no request is sent |
| Make it secure | Endpoint returns 403 for users without the `billing:read` permission |
| Add tests | Unit tests cover `calculateDiscount` for 0%, 100% and negative input; `npm test -- discount` passes |

### 4. Agent-readiness (can an AI agent finish this without asking?)

- [ ] Real identifiers present: file paths, functions, endpoints, tables, flags (or explicitly marked unknown).
- [ ] An existing pattern/example in the codebase is pointed to, if one exists.
- [ ] Constraints say what must NOT change.
- [ ] Out of scope prevents over-building.
- [ ] A runnable verification command or reproducible manual check exists.
- [ ] Definition of done includes tests (and docs if user-facing or operational).
- [ ] Everything is in the ticket — no "see the Slack thread" without summarising the thread.

### 5. Human-readiness

- [ ] Understandable by someone outside the team (PM, QA, support).
- [ ] Jargon/acronyms explained once.
- [ ] Short sections with headings; bullets for lists; code formatting only for identifiers and logs.
- [ ] Logs trimmed to the relevant lines, not pasted whole.
- [ ] No walls of text; total length proportional to complexity (a typo fix doesn't need ten sections).

### 6. Common anti-patterns to fix

- **Solution-as-title**: "Add Redis cache" when the problem is "Product page p95 latency is 4 s". Title the problem/outcome; put the solution in implementation notes.
- **Kitchen-sink ticket**: several unrelated changes → split.
- **Horizontal slicing**: "Backend for X", "Frontend for X" → prefer vertical slices that each deliver user-visible value.
- **Hidden context**: decisions buried in comments or chat → move them into the description.
- **Copy-pasted stack trace with no explanation** → add expected vs actual and a one-line summary.
- **Missing bug environment** → always include version/env/platform.

---

## Jira fields & creation

This step assumes you have some Jira integration — an MCP server (e.g. the Atlassian Rovo MCP), a built-in connector, the Jira REST API, or a CLI. The tool names used below (`getAccessibleAtlassianResources`, `createJiraIssue`, …) are the Atlassian MCP names; **map them to whatever your agent actually exposes**, or translate to the equivalent REST endpoint (`POST /rest/api/3/issue`, etc.). If you have no Jira integration at all, stop at Phase 5 and hand off the ticket as markdown.

### Discovery sequence (before creating)

1. **Site / cloudId** — `getAccessibleAtlassianResources`. If multiple sites, ask which one.
2. **Project** — `getVisibleJiraProjects`. Match the user's project name or key; if ambiguous, ask.
3. **Issue types & required fields** — `getJiraProjectIssueTypesMetadata`, then `getJiraIssueTypeMetaWithFields` for the chosen type. Use the project's actual type names (e.g. some projects use "Story", others "Feature"; team-managed projects may lack "Epic" in the usual form). Note required custom fields.
4. **Duplicates & context** — `searchJiraIssuesUsingJql`, e.g.:
   - `project = KEY AND text ~ "<keywords>" AND statusCategory != Done ORDER BY updated DESC`
   - Parent epic: `project = KEY AND issuetype = Epic AND summary ~ "<keywords>"`
5. **People** — `lookupJiraAccountId` to resolve an assignee/reporter by name or email. Don't guess account IDs. Leave unassigned if not specified.

### Field mapping

| Ticket element | Jira field | Notes |
|---|---|---|
| Title | `summary` | Required. Plain text, no markdown. |
| Body (everything else) | `description` | Markdown is usually accepted by the connector and converted. If it fails, retry with simpler formatting. |
| Type | `issuetype` | Use the exact name from metadata. If the conceptual type is missing, use the closest available type (see Phase 2). |
| Priority | `priority` | Only if the user agreed. Use project's priority names. |
| Labels | `labels` | Lowercase, hyphenated, no spaces (`tech-debt`, `checkout`). Reuse existing labels where possible. |
| Components | `components` | Must already exist in the project. |
| Epic / parent | `parent` | Modern Jira Cloud uses `parent` for both epic→story and story→sub-task. |
| Story points | custom field | Field ID varies (e.g. `customfield_10016`); read from metadata. Only if the team estimates and the user provided a value. |
| Fix version / sprint | `fixVersions` / sprint custom field | Only if the user specified. |
| Links | issue links | After creation: `getIssueLinkTypes` then `createIssueLink` ("blocks", "relates to", "duplicates"). |

### Creating

1. Get explicit user confirmation of the preview.
2. `createJiraIssue` with project key, issue type, summary, description and agreed fields.
3. For splits: create the parent/epic first, then children with `parent` = new key.
4. Add links (`createIssueLink`) and, if useful, a remote link to the source (PR, doc).
5. Report: key, summary and URL for every created issue.

### Editing existing tickets

When asked to improve a ticket: fetch it (`getJiraIssue`), rewrite using the templates, preview a before/after of changed sections, then `editJiraIssue` after confirmation. Preserve existing information the user didn't ask to remove (attachments, links, comments are untouched).

### Common failures

- **Field X is required** → read the type metadata, ask the user for the value.
- **Issue type not found** → project uses different names; re-read metadata.
- **Cannot set field** → field is not on the create screen; drop it and mention it.
- **Permission error** → user lacks create permission in that project; report clearly.
- **Auth expired** → ask the user to reconnect the integration.

---

## Examples

Use these to calibrate detail level. They are illustrative — the identifiers are fictional.

### Example 1 — Bug from a Slack message

**Input**
> "hey, users on safari keep getting kicked out of checkout, saw `TypeError: crypto.randomUUID is not a function` in sentry, started after yesterday's release"

**Clarifying questions asked** (blocking only): none — reasonable to proceed with assumptions.

**Output**

Summary: `Checkout crashes on Safari < 15.4: crypto.randomUUID is not a function`

~~~markdown
## Summary
Since release 2.14.0, Safari users are thrown out of checkout by a JavaScript error, so they cannot complete purchases. Sentry shows the error is recurring for Safari users.

## Environment
- Environment: production
- Version: 2.14.0 (released <date>)
- Platform: Safari (versions affected: TBD — `crypto.randomUUID` is unavailable before Safari 15.4)

## Steps to reproduce
1. Open the shop in Safari 15.3 or older.
2. Add any item to the cart and go to checkout.
3. Proceed to payment.
Reproducibility: TBD (assumed always on affected versions)

## Expected result
Checkout proceeds to the payment step.

## Actual result
The page errors and the user is returned to the cart. Console: `TypeError: crypto.randomUUID is not a function`.

## Evidence
- Sentry issue: <link TBD>
- First seen: after 2.14.0 deploy

## Workaround
Use a different or updated browser.

---

## Technical context (for implementers & agents)
- Suspected area: code introduced in 2.14.0 that calls `crypto.randomUUID()` in the checkout flow (exact file TBD — search the 2.14.0 diff for `randomUUID`).
- Hypothesis (not confirmed): the browser support target includes Safari versions without this API.

## Constraints
- Keep generated IDs in UUID v4 format (backend validation expects it).
- Do not add a heavy dependency for this; a small fallback is preferred.

## Out of scope
- Raising the minimum supported browser version.

## Acceptance criteria
1. Given Safari 15.3, when a user completes checkout, then no `randomUUID` error occurs and the payment step loads.
2. IDs generated with the fallback are valid UUID v4.
3. A unit test covers the fallback path when `crypto.randomUUID` is undefined.
4. Sentry shows no new events for this error 24 h after deploy.

## Verification
- Run the checkout unit tests (command TBD for this repo).
- Manual: BrowserStack Safari 15.3 → complete a test checkout in staging.

## Assumptions / open questions
- Assumed all Safari < 15.4 are affected; confirm in Sentry browser breakdown.
- Sentry link and affected-user count to be added.
~~~

Fields preview: Project TBD · Bug · Priority **High** (revenue-blocking for a subset of users; workaround exists) · labels `checkout`, `safari`, `regression` · relates to release 2.14.0.

### Example 2 — Story from a one-liner

**Input**: "admins need to export the audit log"

**Clarifying questions** (blocking): 1) Which format(s) — CSV only? 2) Any size or date-range limits? 3) Which roles count as admin?

After answers ("CSV, filtered by date range, org admins only"), the story follows the Story template with AC such as:

1. Given an org admin on the Audit log page, when they choose a date range and click "Export CSV", then a CSV downloads containing only events in that range, with columns `timestamp (UTC ISO-8601), actor_email, action, target, ip`.
2. Given a non-admin user, when they call the export endpoint, then it returns 403.
3. Given a range with more than 100,000 events, when export is requested, then the user sees "Export too large — narrow the date range" and no file is generated.
4. The export action itself is recorded in the audit log.
