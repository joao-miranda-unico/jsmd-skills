# Changelog

Versions follow [SemVer](https://semver.org). While the version is 0.x, a minor release may change how a mode
behaves. Each release is tagged `vX.Y.Z` on `main`, and the tag publishes a
[GitHub Release](https://github.com/JoaoMiranda11/jsmd-skills/releases) with the same notes.

## Unreleased

### Added

- `artifacts` settings: where the glossary, decision records, specs and tickets, and rejected ideas go, and
  whether they are committed or kept local (listed in `.git/info/exclude`, in the main checkout), with
  per-folder overrides. A location the repo's AGENTS.md or CLAUDE.md names still wins. `config.py artifacts`
  prints the paths in effect; `/jsmd config artifacts` sets them.
- `conduct.questions`: `rounds` makes `grill` and `config` ask every question that can be asked now in one
  message, numbered, each with its recommended answer; a bare yes accepts them all. `one`, the default, keeps one
  question per message.
- `lead` mode: plans the day (and the week on its first working day), opens one agent session per task, then
  relays between the user and the sessions, keeping only each task's state. Writes to trackers, chat, and mail
  go through a subagent after the user's yes.
- `lead` settings: the name that calls the lead, the session name template, the commands that open, message,
  and list sessions (a Claude Code background session in its own worktree by default), how a session sends its
  report back, the nudges before escalating, and the minutes between check-ins.
- Each version tag publishes a GitHub Release whose notes are that version's section of this file.
- `templates/security.md`: the security pass `review` runs at level 5, and at level 4 when Criticality is high
  for a security reason: triage by what the diff touches, what slips most, a check list per area, and severity.

### Changed

- `pr` checks the branch against its base before writing: unpushed or diverged commits, conflicts, files the
  base changed too, and sequence-numbered files (such as migrations) that collide with or sit below the base's.
- `pr` looks for other open PRs for the same item (by id and by files, bots' PRs included) and compares them
  against the item's criteria; `brief` lists an open PR the item does not link under Conflicts.
- `review` maps each changed file to the criterion it serves or supports; a file with neither is reported as
  work nobody asked for.
- `brief` takes a screenshot of the item: it transcribes the ask, decisions, and people verbatim, cites the
  image, and marks unreadable text `[illegible]`. Its Ask line quotes the source.
- `handoff` to a receiver that builds adds Scope: the ask quoted, each task tied to the part of the ask it
  serves, out of scope, checks as commands, and the report shape. A task that adds data or behaviour the ask does
  not name becomes a question instead.
- Shared rule 1: a search across files cites each match with its own file.
- Shared rule 3: fetch before reading a remote ref, and re-read a claim's files that changed since the sha it was
  read at before repeating it.
- Shared rule 12: a subagent's brief points to the project's rule files it must follow.
- `review` also reads the rule files written for other agents (`.agents/`, `.cursor/rules/`,
  `.github/copilot-instructions.md`, `GEMINI.md`) as standards.

## 0.1.0 (2026-11-30)

First versioned release: the `jsmd` skill with 32 modes, the shared rules, personal settings, and eleven scripts.
The entries below are the changes since the docs site was last checked against the repo (`60b052e`).

### Added

- `backlog` mode: a repo's task files, by default in `.jsmd/`. `TODO.md` holds refined work an agent can pick
  up, `SUPPORT.md` tracker work, `REQUIRE-ACTIONS.md` actions only the user can do, and `IDEAS.md` unrefined
  ideas. Verbs: `add`, `need`, `refine`, `move`, `pick`, `done`, `review`.
- `backlog` settings: the folder, the file names, and whether the files are committed or kept local, with
  per-folder overrides. `config.py backlog` prints the paths in effect.
- `conduct` settings: what to do in recurring situations (where questions for others go, who drafts a message
  about another session's item, whether a relayed fact is verified first), plus free-form rules.
  `/jsmd config conduct` sets them.
- `git.commit.id: scope`, for repos that write the ticket id as the commit scope (`fix(ABC-12): ...`).

### Changed

- Modes end on their result. `brief`, `todo start`, `implement`, `routine end`, `pr`, and `watch close` no longer
  offer another mode or message after it; the next mode stays in each file's `Next:` line. `routine end` no
  longer offers `drift` on the last working day of the week.
- `review` accepts uncommitted work: it diffs the working tree against the base and reports
  `working tree, not pinned`. Its base is the one the `git` settings name, else the remote's default branch.
- `config.py branch` prints the base when no branch pattern is set, and a linked worktree inherits the settings
  scoped to its repo with `only_in`.

### Fixed

- `drift`: `**/` in a Source of truth glob also matches no folder, so `app/**/x.py` covers `app/x.py`.
- `SKILL.md` lists `aimem.py`, the `day` and `brief` templates, and the investigator subagent.
