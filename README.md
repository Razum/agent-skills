# agent-skills

Reusable AI agent skills that encode domain expertise, best practices, and structured workflows for consistent, high-quality results.

Each skill is a self-contained folder with a `SKILL.md` file. The format is harness-agnostic, so the same skill works in Cursor, Claude Code, OpenAI Codex, Gemini CLI and any other agent that supports the open Agent Skills standard.

## Repository layout

```
skills/
  <skill-name>/
    SKILL.md          # skill definition (required)
    scripts/          # helper scripts (optional)
    references/       # supporting docs / examples (optional)
    assets/           # images and other binary files (optional)
```

## Skills catalog

| Skill | Description | When to use |
|-------|-------------|-------------|
| [`jira-ticket-writer`](skills/jira-ticket-writer/SKILL.md) | Turns notes, logs, specs or diffs into a well-structured Jira ticket (bug, story, task, spike, epic, sub-task) readable by humans and executable by AI agents; can create it via a Jira integration after confirmation. | Creating, drafting or refining a ticket or backlog item. |
| [`onboard-me`](skills/onboard-me/SKILL.md) | Read-only walkthrough of a repository's architecture with file citations and a Mermaid dependency diagram. | Run `/onboard-me` when getting to know a new codebase. |
| [`solution-path`](skills/solution-path/SKILL.md) | Reconstructs the clean path to a solution from the current session: the actual commands run, with every flag explained, and dead ends collapsed. | Run `/solution-path` after a task is solved to get a recap or runbook. |
| [`tech-spec-writer`](skills/tech-spec-writer/SKILL.md) | Writes a concise technical specification with a table of contents, numbered sections, EARS requirements with `REQ-{SECTION_ID}-{NN}` IDs, a folder tree, a Mermaid flow diagram and approximate types. | Turning notes, tickets, PRDs or a feature description into a tech spec or design doc, or updating or reviewing an existing one. |

## Quick install

Use the `skills` CLI. It detects which agents are installed on your machine and writes each skill to the correct folder automatically.

```bash
# Install all skills
npx skills add Razum/agent-skills

# Install a single skill
npx skills add Razum/agent-skills --skill <name>

# Global (user-level) install
npx skills add Razum/agent-skills -g

# Target a specific agent
npx skills add Razum/agent-skills -a claude-code
npx skills add Razum/agent-skills -a cursor
```

## Updating

```bash
npx skills update
```

## License

MIT
