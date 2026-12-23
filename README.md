# session-handoff

A Claude Code plugin that lets you **hand off** an in-flight task from one AI tool to another — Claude Code → Codex, Codex → Cursor, Cursor → a fresh Claude session — without losing decisions, dead-ends, or "what to do next." Sessions are named, so multiple parallel threads of work can coexist in the same repo.

Ships:

- `/handoff [session]` — write the current session's state into `HANDOFF.<session>.md`
- `/resume [session]` — read that file, reconcile with `git status`, and execute the next concrete step
- `/handoffs` — list the saved sessions with their age, branch and task

In Claude Code, plugin commands are namespaced. If a bare `/resume` opens Claude Code's own conversation picker instead, use `/session-handoff:resume` (likewise `/session-handoff:handoff` and `/session-handoff:handoffs`).

---

## The case — why this exists

Modern AI-assisted development is multi-tool. You start a refactor in Claude Code because its planning is sharp, hit a wall on a tricky regex and ask Codex for a second opinion, then jump to Cursor to wire the change through three files at once. Each tool has its own context window. None of them can see what the others tried, rejected, or decided.

The default workaround is **"copy the conversation into the next tool."** That fails three ways:

1. **You lose nuance.** The conversation contains the *what*, not the *why*. The next tool can read 400 lines of transcript and still not know that you already ruled out approach X because it deadlocks under load.
2. **You lose state.** Half-staged edits, the test you skipped, the lint failure you're tolerating until end-of-day — none of it survives a copy-paste.
3. **You lose the next step.** "Where were we?" is a real cost. Re-deriving "the next concrete action" from a transcript wastes the first 10 minutes of every new session.

`session-handoff` makes the handoff explicit. `/handoff` produces a small, structured Markdown file with five things every AI tool needs to pick up:

- **Active Task** — one sentence, current state of the work (not the original ask)
- **Current State** — what's done, what's in flight, what was tried and rejected
- **Next Steps** — concrete actions with `file:line` references
- **Key Decisions** — the *why*, including alternatives that were ruled out
- **Working Environment** — branch, base, build/test commands, dirty files

Any tool can produce this file. Any tool can consume it. The format is the lingua franca.

### Why "session-based" naming?

In a real codebase you're often juggling more than one thread:

- A refactor of the auth middleware
- A bug fix on the DLQ consumer
- A spike on the new analytics pipeline

A single `HANDOFF.md` collapses all three into one document and loses fidelity. With `/handoff auth-refactor`, `/handoff dlq-bug`, `/handoff analytics-spike`, each thread keeps its own file (`HANDOFF.auth-refactor.md`, etc.) and you can resume whichever you want with `/resume auth-refactor`. Run `/handoffs` to see them all.

### Before you compact

When Claude Code's context fills up, it summarizes older turns to make room. Summarization is lossy: decisions and dead-ends from the first half of a session can disappear into a five-sentence summary. Run `/handoff` at natural checkpoints and before a manual `/compact`. After a compaction, ask Claude to read the handoff file to recover what the summary dropped.

The plugin does not do this for you. It contains only slash commands: no hooks, no scripts and no MCP servers. Versions 0.1.0 to 0.3.1 included a hook that checked for a fresh handoff before compaction; it was removed in 0.4.0.

---

## Example flow

```text
# In Claude Code, mid-refactor
> /handoff auth-jwt-rotation
Handoff saved → HANDOFF.auth-jwt-rotation.md · next: replace JWKS cache TTL in auth/jwt.ts:142

# Switch to Codex in the same repo (see "Codex" below for setup)
$ codex
> resume auth-jwt-rotation
Resuming from HANDOFF.auth-jwt-rotation.md (updated 2m ago, written by claude-code)
Task: rotate JWT signing keys without invalidating live sessions
Next: replace JWKS cache TTL in auth/jwt.ts:142

# Codex executes the next step, hands back
> handoff auth-jwt-rotation
Handoff saved → HANDOFF.auth-jwt-rotation.md · next: add jwks-rotation integration test in test/auth.spec.ts

# Back in Claude Code, possibly hours later
> /resume auth-jwt-rotation
Resuming from HANDOFF.auth-jwt-rotation.md (updated 1h ago, written by codex)
...
```

Three tools, one task, zero context loss. The PR description practically writes itself from the handoff file's "Key Decisions" section.

---

## Install

```text
/plugin marketplace add mehmeteminduran/claude-session-handoff-plugin
/plugin install session-handoff@eduran-marketplace
```

Local development (before pushing to GitHub):

```text
/plugin marketplace add C:/Users/you/path/to/claude-session-handoff-plugin
/plugin install session-handoff@eduran-marketplace
```

After install, the three slash commands are available globally.

## Cursor commands and rules

Cursor does not install Claude Code plugins directly, but this repo also ships a Cursor-native version of the workflow:

```text
.cursor/commands/handoff.md
.cursor/commands/resume.md
.cursor/commands/handoffs.md
cursor/session-handoff-rule.md
```

Copy the `.cursor` directory into any project you open with Cursor. To make the handoff protocol available in normal chats too, also copy `cursor/session-handoff-rule.md` to `.cursor/rules/session-handoff.mdc` in that project; Cursor only loads rules with the `.mdc` extension. After that, Cursor exposes the commands as project slash commands:

```text
/handoff auth-jwt-rotation
/resume auth-jwt-rotation
/handoffs
```

The Cursor commands read and write the same `HANDOFF.md` / `HANDOFF.<session>.md` files as the Claude Code plugin, so sessions can move between Claude Code, Cursor, Codex, and fresh AI sessions.

## Codex

Codex reads project instructions from `AGENTS.md`. Append the contents of [codex/handoff-protocol.md](codex/handoff-protocol.md) to the `AGENTS.md` at the root of your project. After that, tell Codex `resume auth-jwt-rotation` or `handoff auth-jwt-rotation` in plain words and it follows the same protocol and file format.

---

## Should handoff files be committed?

By default, no. A handoff is working state for one person's in-flight task, and it changes on every `/handoff`. Add this to your project's `.gitignore`:

```text
HANDOFF*.md
```

`/handoff` prints a one-line tip when the file it wrote is neither ignored nor tracked. Commit a handoff only when you mean to pass the task to someone else through the repo. `/resume` treats a tracked handoff file with more caution: it shows the next step and asks before running it, because the file may have come from a clone or pull rather than from your own session.

`/handoff` is told to refer to tokens and keys by variable name only, but that is an instruction to a model, not a guarantee. Skim the file before you commit or share it.

---

## File naming reference

| Invocation                       | File written / read                  |
| -------------------------------- | ------------------------------------ |
| `/handoff` (no args)             | The session already saved or resumed in this conversation, else `HANDOFF.md` |
| `/handoff dlq-bug`               | `HANDOFF.dlq-bug.md`                 |
| `/handoff "Auth / JWT rotation"` | `HANDOFF.auth-jwt-rotation.md` (slugified) |
| `/resume dlq-bug`                | `HANDOFF.dlq-bug.md`                 |
| `/resume` (no args)              | `HANDOFF.md`; if it is missing, the only other session, or a list to choose from |

Slug rules: lowercase, spaces and `/` become `-`, anything outside `[a-z0-9._-]` is stripped.

When a task is finished, `/handoff` writes "None — task complete" under Next Steps and `/resume` offers to delete the file, so finished sessions do not pile up.

---

## Contributing

`commands/` is the canonical copy of the command prompts. After editing a file there, make the same change in `.cursor/commands/` and in `codex/handoff-protocol.md`, which is a condensed version. The Cursor copies have no frontmatter, no `$ARGUMENTS` placeholder, and write `Tool: cursor` in the header.

---

## License

MIT. See [LICENSE](LICENSE).
