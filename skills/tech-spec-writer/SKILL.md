---
name: tech-spec-writer
description: Writes, updates or reviews a concise technical specification from provided notes, tickets, PRDs, conversations or code. The spec has a table of contents, numbered sections, EARS-style requirements with IDs (REQ-{SECTION_ID}-{NN}), a folder tree, a Mermaid flow diagram and approximate types/entity structures. Use when the user asks to write, draft, update or review a tech spec, technical specification, design doc, technical design, RFC or implementation spec, or to turn requirements or a feature description into one.
---

# Tech Spec Writer

Turn the provided input into a technical specification that an engineer or a coding agent can implement without asking follow-up questions, and that a reviewer can read in under 10 minutes.

The spec records what the input and the project establish. Where they are silent, it says so under *Assumptions* or *Open questions*. It does not fill the silence with invented design: every invented detail is something a reviewer has to read, question and possibly undo.

Write in the language of the input. Keep identifiers, paths and code in their original form.

## Workflow

1. **Collect facts.** Use, in this order: what the user gave you (text, files, tickets, links), earlier conversation, then the codebase, if the workspace is the project the spec is about. In that codebase, find the real stack, folder conventions, existing entities and naming. Real paths and type names beat invented ones.
2. **Fill gaps.** A missing fact that changes scope or correctness is a question for the user. Ask at most 3, in one message, choosing the ones whose answers would change the spec the most; the rest become open questions. Any other missing fact: infer it and record it under *Assumptions*. If the user says "just write it" or cannot answer, pick the most likely answer to each question you would have asked, record it as an assumption, and name it first in the closing note.
3. **Write** the spec with [references/template.md](references/template.md). For a worked example see [references/example.md](references/example.md).
4. **Self-check** against the checklist at the end of this file and fix every miss before returning.
5. **Deliver.** If the user names a path, write the file there. If the workspace is the project the spec is about and it has a docs folder, save to `docs/specs/<kebab-case-title>.md`. Otherwise return the spec in chat. Then tell the user, outside the spec and in a few lines, which assumptions and open questions affect scope the most and anything about the document they would not expect. Do not repeat the full lists.

### Updating or reviewing an existing spec

- **Update:** change only what the request touches and leave the other text as it is. Amend affected requirements in place; do not add sentences that override them. Delete removed requirements and sections, then renumber (see *IDs*). When a requirement is removed because of a decision, record the decision as a non-goal so the behaviour is not re-added later. Re-check the diagram, folder tree, types and testing table against the change. Set the date; leave the status unless told otherwise. In the closing note, list what changed by section and every requirement ID that changed, as `old → new`, so references in tickets can be fixed.
- **Review:** report misses against the self-check with section numbers and requirement IDs, most serious first. Do not rewrite unless asked.

## Structure rules

- Start with the title, a metadata line (status, author if known, date), then the **Table of contents** linking to every section and subsection.
- Number every section and subsection: `## 1. Overview`, `### 4.2 Password reset`. Numbering is contiguous: if a section does not apply, drop it and renumber, do not leave a placeholder.
- Max depth is 3 levels (`4.2.1`). Deeper nesting means the section should be split.
- TOC anchors follow GitHub style: lowercase, punctuation removed, spaces to hyphens. `### 4.2 Password reset` → `#42-password-reset`.
- Section titles and order follow the template by default. Rename a section when another title describes its content better.

## Requirements (EARS)

Every requirement is one sentence in one EARS pattern, with exactly one `shall`:

| Pattern | Template |
|---|---|
| Ubiquitous | The `<system>` shall `<response>`. |
| Event-driven | When `<trigger>`, the `<system>` shall `<response>`. |
| State-driven | While `<state>`, the `<system>` shall `<response>`. |
| Unwanted behaviour | If `<condition>`, then the `<system>` shall `<response>`. |
| Optional feature | Where `<feature or flag is enabled / disabled>`, the `<system>` shall `<response>`. |
| Complex | While `<state>`, when `<trigger>`, the `<system>` shall `<response>`. |

Clauses combine in the order *Where*, *While*, *When*. Prohibitions use `shall not`.

Rules:

- **Observable behaviour.** A requirement states something a user, caller, operator or test can observe at the product's boundary. `<system>` is the product or its public surface (`the CLI`, `the API`, `the web client`), or a component that the input or the existing codebase names. Components you propose in *Architecture* are design that the implementer may restructure, so they are not requirement subjects.
- **Testable.** Replace vague words (fast, secure, user-friendly, appropriate, properly) with numbers, limits or observable outcomes. `within 200 ms at p95`, not `quickly`.
- **One requirement per behaviour a tester would check separately.** Conditions that lead to the same response share one requirement (`If the stored value is missing, unreadable or invalid, then …`). Two independent responses get two requirements.
- **Do not restate a table.** Flags, defaults, error codes and fields live in *Interfaces* or *Types*; a requirement refers to them instead of repeating them one by one.
- **Error and edge cases** use the *Unwanted behaviour* pattern. Cover the ones the input raises and the ones where a wrong guess would lose data, weaken security or break a contract. For a case the input leaves open, write the conventional behaviour for this kind of product as an assumed requirement; if there is no clear convention, add an open question instead of inventing one.
- **Implementation stays out** of a requirement unless it is a constraint (e.g. "shall store hashes using bcrypt").
- **Assumed requirements are marked.** A requirement that rests on an assumption ends with that assumption's ID: `… valid for 30 minutes. (A1)`

### IDs

Format: `REQ-{SECTION_ID}-{NN}`.

- `SECTION_ID` is the number of the section that contains the requirement: `REQ-4.2-01` in section 4.2, `REQ-6-03` in section 6 with no subsections.
- `NN` is two digits, starting at `01` in each section, with no gaps.
- Place requirements only in leaf sections (sections without subsections).
- Render each as a list item: `- **REQ-4.2-01** When ..., the ... shall ...`
- IDs follow the document. When sections or requirements are added, removed or reordered, renumber the IDs to match and update every reference to them (testing table, assumptions, open questions).

## Required content

- **Folder structure:** a fenced tree of the files the work creates or changes, anchored at the nearest meaningful root. Mark each entry `# new`, `# modified` or `# deleted` with a one-line purpose; if every entry is new, say so once above the tree and keep only the purposes. Omit untouched files except as context for parent folders. Without access to the project, base the tree on the stack's default layout and say so in one line under the tree.
- **Flow diagram:** a fenced `mermaid` block. Use `sequenceDiagram` for interactions between components and `flowchart TD` for decisions and state. Names match the *Components* table. Show the main path, and the most important error branch if the flow has one; the diagram does not have to cover every requirement. Keep it under ~15 nodes or messages, and add a second diagram only for a second flow that readers would otherwise get wrong.
- **Types / entities:** approximate structures in the project's language (TypeScript if unknown) for data that is stored or crosses a boundary: persisted entities, request and response payloads, file formats, stored keys, event payloads. Public function signatures and component props belong in *Interfaces*. Leave out internal helper types. Include fields, types, optionality and relations; add a short comment only for non-obvious constraints (units, uniqueness, format). Mark the section *approximate*, since final shapes may change in implementation.

## Writing style: no bloat, no AI slop

- Every sentence states a fact, a decision or a constraint. Delete sentences that only introduce, summarise or restate.
- No openers like "This section describes…", "In today's fast-paced…", "It is important to note…". Start with the content.
- Banned words unless literally meant: robust, seamless, leverage, comprehensive, cutting-edge, streamline, empower, holistic, delve, ensure (use `shall` or a concrete verb), various, best-in-class.
- No emojis, no bold scattered through prose, no marketing tone, no closing summary.
- Prefer tables for enumerable facts (fields, endpoints, error codes) and lists for requirements. Prose only for context and rationale.
- State non-goals explicitly; they prevent scope creep more cheaply than requirements.
- Unknowns go to *Open questions* with an owner if known, and a proposed answer when you have one, so the implementer is not blocked. Never hide them in hedged wording ("might", "could potentially").
- In a greenfield project, drop the *New / existing* column and the per-file `# new` markers; say once that everything is new.
- Size to the input. A small feature is 1–2 pages. When the spec grows far past what the input supports, such as a dozen notes turning into fifty requirements, the surplus is invented design: cut it or turn it into open questions.
- Do not add sections to look complete.

## Self-check

```
- [ ] TOC lists every section and subsection; each anchor is derived from its heading by the rule above
- [ ] All sections numbered, contiguous, max 3 levels
- [ ] Every requirement: one EARS pattern, one "shall", testable, observable at the product's boundary
- [ ] No requirement has a component invented for this spec as its subject
- [ ] Every requirement ID matches its section number; no gaps or duplicates; references to IDs are current
- [ ] Open cases with no clear convention are open questions, not invented requirements
- [ ] Requirements resting on an assumption carry its ID
- [ ] Folder tree states what is new, modified or deleted and uses the names used elsewhere
- [ ] Mermaid re-read line by line: sequence participants declared and every alt/opt/loop closed with end; flowchart node labels containing punctuation quoted; rendered if a renderer is available
- [ ] Types cover stored and boundary-crossing data, and nothing internal
- [ ] Spec length is proportionate to the input
- [ ] No banned words, filler sentences or restated content
```
