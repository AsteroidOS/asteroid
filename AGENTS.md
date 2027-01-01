# Instructions for coding agents

This repository is part of [AsteroidOS](https://asteroidos.org), an open-source Linux distribution for smartwatches. AI-assisted contributions are welcome, provided the person submitting them understands and has tested them. [CONTRIBUTING.md](CONTRIBUTING.md) applies to everything you help produce.

## This repository

Entry point for building AsteroidOS. `prepare-build.sh` clones the layers into `src/`, writes the initial configuration in `build/conf/` and sets up the BitBake environment.

- Work on `master`, the default branch (Qt 6). Use `2.0` (stable, Qt 5) only when the user asks for a fix to the stable release.
- Source the script, do not execute it: `source ./prepare-build.sh <codename>`, then `bitbake asteroid-image`. A full build takes hours and a lot of disk space, so ask first.
- The script supports both bash and zsh. Keep it working in both.
- The layer list pins branches and revisions. Do not change a pin as a side effect of another fix.
- Recipes live in the layer repositories, not here.

## Working with the user

The user is the author of the change and will have to answer reviewers' questions about it. Help them do that.

- Explain the approach and its trade-offs before a non-trivial change, and let the user decide.
- Keep changes small enough for the user to read in full. If the task needs more, suggest splitting it.
- Say what you are unsure of. Do not invent APIs, D-Bus interfaces, UUIDs, device properties or hardware behavior. Look them up in the source or ask.
- Before the user submits, walk them through the diff and point out anything a reviewer is likely to question.

## Before writing code

- Check for existing work in the open issues and pull requests. If someone is already on it, tell the user and stop.
- Read the files you will change and their callers. Reuse what is there before adding a new helper or dependency.
- Check the branch. Development happens on `master` (or `main`) and uses Qt 6. The `2.0` branches, where they exist, hold the stable release, which uses Qt 5. Do not mix the two.

## Writing code

- Match the surrounding file: indentation, naming, comment density. Do not reformat lines you are not otherwise changing.
- Make one logical change at a time. Leave out drive-by cleanups.
- Comment only what the code cannot say for itself. Never refer to the user's prompt or this conversation.
- Keep existing copyright and license headers. Do not paste in code of unknown origin or incompatible license.
- Watches have small batteries, little memory and slow GPUs. Prefer signals to polling, stop timers and animations when nothing is visible, and avoid needless wakeups.
- UI must work on round and square screens and at different resolutions. Use relative sizes, not fixed pixels.
- User-visible strings must be translatable. In QML, follow the existing pattern:

  ```qml
  //% "Pulse"
  text: qsTrId("id-beacon-pulse")
  ```

- Do not hand-edit translations in `i18n/*.ts`. They are managed through Weblate.

## Building and testing

- Use the commands under "This repository". Without a watch SDK or a full build environment you may be unable to build. If so, say so and give the user the commands to run.
- Report only what you actually ran. Never say or imply that something was tested on a watch or emulator unless it was.
- If the repository has automated tests or linters, run them. For a bug fix, add a test where a suitable suite exists, and confirm that it fails without the fix.
- Ask before flashing, rebooting or changing anything on a connected watch.

## Commits and pull requests

- Ask the user before you commit, push, open a pull request, or post anything publicly.
- Commit summary: `component: What changed`, one short line. Use the body to say why, in a few plain sentences.
- Do not add a `Signed-off-by` line on the user's behalf.
- Before a commit, check `git status` and the diff, and remove notes, plans, logs and debug code.
- Do not write issues, review replies or Matrix messages for the user to paste. We ask contributors to use their own words. Give the user the facts they need instead.
- For the pull request, remind the user to state:
  - which AI tool was used, with the key prompts or a link to them
  - how the change was validated, and on which watch or emulator
  - anything untested or uncertain
- Open one pull request at a time, and not the same change across many repositories unless a maintainer has asked for it.

If no person is going to review your work and answer questions about it, do not open a pull request.
