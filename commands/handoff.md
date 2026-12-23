---
description: Update HANDOFF.<session>.md with current session state so another AI tool can pick up the work
argument-hint: "[session-name]"
---

You are saving a handoff document so that Codex, Cursor, or a fresh Claude session can continue this work without losing context.

## Session name

The session name is the text the user typed after the command, if any.

- If there is a name, turn it into a slug: lowercase, spaces and slashes become hyphens, anything other than letters a to z, digits, dots, underscores and hyphens is removed, and repeated hyphens become one. The target file is `HANDOFF.<slug>.md`. If the slug comes out empty, ask the user for a name using letters or digits.
- If there is no name and this conversation already saved or resumed a named session, reuse that session's file.
- Otherwise the target file is `HANDOFF.md`, the default session.

The file goes in the top-level folder of the git repository. Outside a git repository, use the current working directory and skip the git steps below. From here on, "the handoff file" means the path you resolved here.

## What to do

1. Read the existing handoff file if present. Keep what is still true, rewrite what is stale.
2. Review the recent conversation in your context. Identify:
   - The actual task being worked on: its current state, not the original request
   - What is done, what is in flight, what has been ruled out
   - Decisions made and the reasoning
   - Open questions or unknowns
   - The very next concrete action
3. Use git to get the current branch, the short hash of the latest commit, the changed files, and a per-file summary of the changes since that commit. In a repository with no commits yet, list the changed files only and write "none" for the commit.
4. Write the handoff file using the structure below. Fill every section. Refer to code by file path and line number.
5. After saving, print exactly one line: "Handoff saved → <relative path> · next: <next concrete step in 15 words or fewer>".
   - If git neither tracks nor ignores the file, add one more line: "Tip: tell git to ignore HANDOFF*.md unless you want to commit handoffs."

## Rules

- "Current State" reflects what is actually in the tree right now. Verify it with git, don't trust your memory. Leave the handoff file itself out of the changed-files list.
- "Next Steps" must be concrete enough to carry out without clarifying questions. Bad: "fix the bug". Good: "the timeout on line 42 of the queue worker uses milliseconds but the API expects seconds, so convert it".
- Keep "Done" to the 10 most recent or most relevant items. Older history belongs in git, not here.
- Rewrite the "Context for the next tool" section from scratch every time. Don't leave stale narrative.
- Don't add new top-level sections. Keep the structure stable so readers know where to look.
- Never write secrets, such as passwords or keys, into the handoff. Refer to them by name only.
- Don't ask before saving. The only exception is the different-task case below.
- One handoff is one session. If the existing file's "Active Task" is clearly a different task from the current work, stop, warn the user once, and ask whether to overwrite it or pick a different session name. Do not silently replace another session's state.
- If you have no new information to add, update the timestamp and skip the rest.
- If the task is finished and there are no next steps, write "None — task complete" under "Next Steps" and tell the user the file can be deleted.
- Write the file in English so any tool can use it without translation.

## File structure

Write the file as Markdown, with exactly these parts in this order.

1. **Title**, a level-one heading: "Handoff — " followed by the session name or the branch.
2. **Header line**, in italics, with these fields separated by " · ":
   - "Last updated:" and an ISO 8601 timestamp with timezone
   - "Tool: claude-code"
   - "Session:" and the slug, or "default"
   - "HEAD:" and the short commit hash
3. **Sections**, each a level-two heading:
   - **Active Task**: one sentence on what we are doing and why.
   - **Current State**: three bulleted lists, labelled in bold "Done:", "In flight:" and "Tried and rejected:". Give the reason for each rejected approach.
   - **Next Steps**: a numbered list of concrete actions.
   - **Key Decisions**: one bullet per decision, giving the decision, why it was made, and the alternative considered.
   - **Open Questions**: a checklist of questions that need human input.
   - **Working Environment**: bullets for the branch and its base, the build, test and lint commands, anything known to be broken or skipped, and the changed files with their change summary.
   - **Context for the next tool**: three to five self-contained sentences. Say what file or system we are touching, what constraint shapes the work, and what an outsider needs to know to make sense of "Next Steps". Mention which tool wrote the handoff and which one is expected to pick it up, if known.

After writing, check that the file is well-formed Markdown, the timestamp is current, and the "Session:" field matches the slug, or "default" for `HANDOFF.md`.
