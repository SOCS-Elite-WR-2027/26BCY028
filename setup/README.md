# Project Template Setup

Reusable Flutter project template setup with four top-level folders, a commit-progression
workflow, a Windows keylogger, a changelog helper, and a ready-to-paste build prompt.

## Folder contract

| Folder | Purpose |
|---|---|
| `assets/` | Screenshots in `assets/screenshots/` for README, changelog and store listings. |
| `setup/` | Template scaffolding: the commit-progression skill, `keylogger/`, `AGENTS.md`, `COMMIT_COMMAND.md` and this README. |
| `apk/` | Release APKs copied here after `flutter build apk --release`. Generated, never hand-edited. |
| `Source-Code/` | The Flutter application. All `flutter` commands run from inside this folder. |

## Quick start (for a new project)

1. Copy the four folders into the new repository.
2. Open your AI chat, add/select an agent or model, then paste the block in `PROMPT.md`,
   filling in **app name**, **statement** and **outcome**.
3. The agent scaffolds the Flutter app in `Source-Code/`, verifies analyze/test/build, copies the APK
   into `apk/`, uses `/commit` for checkpoints, and reports the keylogger status.

## The commit-progression skill

`setup/.agents/skills/commit-progression-changelog-builder/` contains `SKILL.md` and
`scripts/update_changelog.py`. The skill provides the commit-progression workflow:

1. You stage files and provide a commit message.
2. The staged changes are committed with your message.
3. A progression entry (Progression Summary and Keylogger Report) is prepended to
   `CHANGELOG.md` and committed separately as
   `docs(changelog): record progression for <hash>`.
4. Both commits are pushed to `origin`.

The root `opencode.json` points OpenCode to the skill and defines `/commit`; the command reads
its prompt text from `setup/COMMIT_COMMAND.md` (skills alone never appear in the `/` menu).
The helper script remains at
`setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py`.

Helper script (run from the repository root):

```powershell
python setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py `
  --changelog CHANGELOG.md --from-git `
  --keylog-dir setup/keylogger/Windows/logs `
  --summary "<3-4 line summary>" `
  --keylog-comparison "<3-4 line keylogger report>" `
  --auto-commit --auto-push
```

## The keylogger

`setup/keylogger/Windows/klog_main.cpp` is a low-level Windows keyboard hook. It is **source only** —
there is no compiled binary in this template.

```powershell
cd setup\keylogger\Windows
.\build.ps1     # compiles klog.exe (needs Visual Studio Build Tools, C++ workload)
.\run.ps1       # starts it in the background, working directory set correctly
.\check.ps1     # reports BUILT / RUNNING / LOGGING
```

It writes `logs\YYYY-MM-DD__HH-MM-SS.log`, which the commit workflow uses for its Keylogger
Report. If `cl.exe` is unavailable the build script says so plainly; the workflow can report
"No keylogger log recorded for this session" instead of inventing content.

## Root `.gitignore`

`*.log` is ignored, so session logs stay local; `setup/keylogger/Windows/logs/.gitkeep` keeps
the directory in the repository. `android/local.properties` is machine-specific and ignored.
