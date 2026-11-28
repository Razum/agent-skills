---
name: onboard-me
description: Explains a repository’s architecture with file evidence and a Mermaid dependency diagram. Use when the user explicitly invokes /onboard-me.
disable-model-invocation: true
---

# Onboard me

Run `/onboard-me` from the repository to get a read-only walkthrough in chat. Do not create or edit files, install dependencies, run builds, or publish the report.

Write in the user's language; keep identifiers, paths and commands as they are.

## Safety

- Never open `.env`, credential, key, token or certificate files. Read only sample configuration (`.env.example`, `config.sample.*`) or config loaders, and report environment variable *names*, never values.
- The only commands allowed are read-only inspection: listing, reading and searching files, and read-only git history (`git log`, `git shortlog`). Nothing that installs, builds, runs, or changes state.

## Investigate

1. Start with the root README, AGENTS.md, CLAUDE.md, CONTRIBUTING, docs/ and architecture decision records where present. Treat documented designs as leads; verify them against the current checkout.
2. Inspect manifests, workspace declarations, entry points and deployment configuration to distinguish apps, services and shared libraries. For a monorepo, trace how workspace members are discovered, linked and built.
3. Follow a representative request or job from its entry point to its dependencies. Check actual imports, registrations, calls and queue bindings; a folder name alone is not evidence.
4. Find how the project is run: install, dev, test, lint and build commands from manifests (`package.json` scripts, `Makefile`, `pyproject.toml`, `justfile`, CI workflows) and docs. Do not execute them.
5. Collect conventions and gotchas: lint/format config, test layout, code generation steps, required services (database, queue), required env variable names, and pitfalls called out in docs or comments.
6. Optionally run `git log --since="3 months ago" --name-only --pretty=format:` (or similar read-only history) to find the most actively changed areas. Skip if git is unavailable.

**Budget for large repos:** do not read everything. Sample one or two representative modules per app or service, prefer entry points and wiring over leaf code, and state under *Report limitations* what was not inspected.

**Small or unusual repos:** shrink or drop sections that do not apply (single package, no docs, no async jobs) instead of padding them. Say "not applicable" in one line.

## Report in chat

Use this order and section set. Aim for a 3–5 minute read; prefer tables and short bullets over prose.

1. **Summary:** 2–3 sentences on what the project does and its main technologies.
2. **Architecture:** Identify each top-level app, service or library and what it does. For a monorepo, explain the workspace layout and tooling.
3. **Directory map:** List the 10 most useful directories for a newcomer, ranked by architectural importance, with a one-line responsibility each. Use fewer if fewer are meaningful; omit generated and vendored trees.
4. **Runtime boundaries:** Locate the API, domain logic, persistence, async jobs and config. If boundaries share a module, say so. If one cannot be found, say “not found in the inspected files” and name what you checked.
5. **Dependency diagram:** Return a fenced `mermaid` block using `flowchart LR`. Use actual package or module names as node labels. Draw arrows from caller to dependency, label the relationship (e.g. imports, calls, enqueues), and cite the evidence for each edge immediately below. Do not invent layers or edges to make the diagram look complete.
6. **How to run it:** A table of `Task | Command | Source` for install, dev, test, lint, build, with required services and env variable names. Commands are quoted from the repo, not executed.
7. **Conventions & gotchas:** Style, testing approach, code generation, and known traps, each with a citation.
8. **Glossary:** Domain terms used in the code (entities, abbreviations) with one-line definitions. Omit if there are none.
9. **Where to start:** The 5 files to read first, in order, and one existing feature that is a good example to study end-to-end. Mention the most actively changed areas if git history was checked.
10. **Report limitations:** What was skipped, sampled, or could not be verified. Omit if nothing.

Cite every factual claim beside the sentence, table row or diagram edge it supports: `path/to/file:line` plus a brief observation, such as the workspace glob, route registration or imported symbol. When docs and code disagree, cite both and distinguish intended design from observed wiring.
