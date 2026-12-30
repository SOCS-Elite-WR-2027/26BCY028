# Repository workflow

## Required commit workflow

Use the
[`commit-progression-changelog-builder`](setup/.agents/skills/commit-progression-changelog-builder/SKILL.md)
skill for every commit. It is the single active commit skill in this repository. The root
`opencode.json` points to `./setup/.agents/skills`, loads this file, and defines `/commit`
using `setup/COMMIT_COMMAND.md`.

Before any commit, review the staged paths and repository state without exposing file contents,
secrets, remote URLs, or keylogger log contents. Ask “Commit these files?” and wait for an
explicit affirmative response, then ask for the commit message. Do not stage files on your own;
if there are no staged files, stop and ask the user to stage them.

After confirmation, commit only the already-staged changes. Follow the skill to add the
Progression Summary and Keylogger Report to `CHANGELOG.md`, commit that changelog separately as
`docs(changelog): record progression for <hash>`, and push both commits to `origin`. Do not
display keylogger log contents.

The skill and helper live only in `setup/`; there is no root `.agents/`, root `keylogger/`, or
active `.github/skills/commit/` copy. The newest `.log` in
`setup/keylogger/Windows/logs/` is used by the skill for its Keylogger Report. The helper is
`setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py`.

Never force-push. Never commit secrets or `android/local.properties`.
