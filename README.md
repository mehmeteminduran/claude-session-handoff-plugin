# session-handoff

A Claude Code plugin that lets you **hand off** an in-flight task from one AI tool to another — Claude Code → Codex, Codex → Cursor, Cursor → a fresh Claude session — without losing decisions, dead-ends, or "what to do next." Sessions are named, so multiple parallel threads of work can coexist in the same repo.

Ships three slash commands:

- `/handoff [session]` — write the current session's state into `HANDOFF.<session>.md`
- `/resume [session]` — read that file, compare it with the current state of the repo, and carry out the next concrete step
- `/handoffs` — list the saved sessions with their age, branch and task

In Claude Code, `/resume` on its own may open Claude Code's conversation picker instead. If it does, type a slash followed by the plugin name and pick the resume command from the menu.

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
- **Next Steps** — concrete actions with file and line references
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

When Claude Code's context fills up, it summarizes older turns to make room. Summarization is lossy: decisions and dead-ends from the first half of a session can disappear into a five-sentence summary. Run `/handoff` at natural checkpoints and before compacting by hand. After a compaction, ask Claude to read the handoff file to recover what the summary dropped.

The plugin does not do this for you. Version 0.1.0 stopped a compaction when there was no fresh handoff; later versions do not.

---

## Example flow

1. In Claude Code, mid-refactor, you run `/handoff auth-jwt-rotation`. Claude writes `HANDOFF.auth-jwt-rotation.md` and prints the next step: change how long the signing keys are cached.
2. You open Codex in the same repo and say "resume auth-jwt-rotation". Codex reads the file, prints the task and the next step, and does it.
3. You tell Codex "handoff auth-jwt-rotation". It updates the same file. The next step is now an integration test.
4. Back in Claude Code, possibly hours later, you run `/resume auth-jwt-rotation` and carry on from there.

Three tools, one task. The PR description practically writes itself from the "Key Decisions" section.

---

## Cursor

Copy the `.cursor` folder of this repo into any project you open with Cursor. Cursor then offers `/handoff`, `/resume` and `/handoffs` as project commands. They read and write the same files as the Claude Code plugin.

To make the protocol available in normal Cursor chats too, create a project rule and paste in the contents of the handoff protocol file in the `codex` folder.

## Codex

Add the contents of the handoff protocol file in the `codex` folder to the project instructions file that Codex reads. After that, tell Codex "resume auth-jwt-rotation" or "handoff auth-jwt-rotation" in plain words, and it follows the same protocol and file format.

---

## Should handoff files be committed?

By default, no. A handoff is working state for one person's in-flight task, and it changes on every `/handoff`. Tell git to ignore `HANDOFF*.md` in your project.

`/handoff` prints a one-line tip when git neither ignores nor tracks the file it wrote. Commit a handoff only when you mean to pass the task to someone else through the repo. `/resume` treats a tracked handoff file with more caution: it shows the next step and asks before carrying it out, because the file may have come from a clone or pull rather than from your own session.

`/handoff` is told to refer to secrets by name only, but that is an instruction to a model, not a guarantee. Skim the file before you commit or share it.

---

## File naming reference

| Invocation                       | File written / read                  |
| -------------------------------- | ------------------------------------ |
| `/handoff` (no args)             | The session already saved or resumed in this conversation, else `HANDOFF.md` |
| `/handoff dlq-bug`               | `HANDOFF.dlq-bug.md`                 |
| `/handoff "Auth / JWT rotation"` | `HANDOFF.auth-jwt-rotation.md` (slugified) |
| `/resume dlq-bug`                | `HANDOFF.dlq-bug.md`                 |
| `/resume` (no args)              | `HANDOFF.md`; if it is missing, the only other session, or a list to choose from |

Slug rules: lowercase, spaces and `/` become `-`, anything outside `[a-z0-9._-]` is stripped, and repeated hyphens become one.

When a task is finished, `/handoff` writes "None — task complete" under Next Steps and `/resume` offers to delete the file, so finished sessions do not pile up.

---

## Troubleshooting

- **`/resume` opens the conversation picker:** type a slash followed by the plugin name and pick the resume command from the menu.
- **No handoff file is found:** run `/handoffs` to see which sessions exist. The files are looked up in the top-level folder of the repo you are in.
- **`/resume` reports a mismatch:** the branch or the files changed after the handoff was saved. Check the difference, then carry on or save a new handoff.
- **`/resume` asks before doing the next step:** the file is tracked by git, or the step is risky. This is intended.

## Privacy and support

The plugin sends nothing anywhere itself and has no server. When you run `/handoff`, Claude writes a summary of the current session to a file in your repo, where you can read, edit or delete it. It is not saved unless you ask.

For questions, bugs or security concerns, open an issue on the GitHub repo or write to the author's email address in the plugin manifest.

---

## Contributing

The `commands` folder is the canonical copy of the command prompts. After editing a file there, make the same change in the Cursor copies and in the handoff protocol, which is a condensed version. The Cursor copies have no frontmatter and write "Tool: cursor" in the header.

---

## License

MIT. See [LICENSE](LICENSE).
