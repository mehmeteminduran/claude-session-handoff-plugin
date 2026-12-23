---
description: List the handoff sessions saved in this repo with their age, branch and active task
---

List the handoff files in this repository so the user can choose one to resume. This command is read-only: do not edit, delete, or resume anything.

## Steps

1. Look in the top-level folder of the git repository. Outside a git repository, use the current working directory.
2. Search that folder for files matching `HANDOFF*.md`, including untracked ones. Keep `HANDOFF.md` and files named `HANDOFF.<session>.md`.
3. If there are none, print "No handoff files found. Run /handoff to create one." and stop.
4. Read the header line, the "Active Task" section and the branch of each file.
5. Print a table with one row per file, newest first, and these columns:
   - **Session**: the slug from the file name; `HANDOFF.md` is "default".
   - **Updated**: the age, such as "2h ago". Add ⚠ when it is more than 7 days old.
   - **Branch**: the branch named in the file.
   - **Tool**: the tool that wrote the file.
   - **Task**: the active task in one line, or "(task complete)" when "Next Steps" says so.
6. End with one line: "Resume with /resume <session>."
