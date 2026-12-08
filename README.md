# Greg Barbosa's Agent Skills

Personal, reusable [Agent Skills](https://skills.sh) for AI coding agents: Claude Code, Codex, Cursor, and 70+ others. Plus a few [Claude Code mods](#claude-code-mods).

## Skills

| Skill | Description |
| --- | --- |
| `handoff` | Write a post-compact continuation prompt (done, in-flight, next, hard rules) to a new dated file under `~/.claude/handoffs/<repo>/` (outside every repo, so parallel agents never overwrite each other), then hand the user the `/compact` command. Use when context is running low mid-project or the user says "handoff". |
| `afk` | `/afk` when you step away: the agent carries the current work to its one final gate (a merge, a release, a decision on numbers), decides reversible things itself, keeps a wake-up armed while it waits, and leaves one question. It never merges, releases or publishes for you. |
| `civic-hygiene` | Review a project, feature or design that collects personal data, links data sets, or creates a new way to watch, score or restrict people. Returns a short report with a verdict and concrete changes; it recommends and never refuses the work. |
| `transcribe` | Transcribe a video URL or a local audio/video file to text with `yt-dlp` and the MacWhisper CLI (`mw`). macOS only; needs MacWhisper.app with a model downloaded. |
| `component-system-builder` | Stand up a closed-world component + agent-rules system for a platform (Electron, Astro, SwiftUI, …), or retrofit one onto an existing project through an audited, pass-by-pass loop. Makes AI-generated apps consistent by removing choices. |

### `component-system-builder`: consistency by removing choices

The premise is that an agent produces consistent, polished UI when the platform gives it fewer choices, not when the model is smarter. The skill builds six artifacts (a component kit with docs beside source, seed-variable theming, a pattern-table gate, rules skills plus a tiny always-on constraints file, context-economy plumbing, and a scaffold) and places each rule as high on an enforcement ladder as the platform allows (prose → checklists → the gate → closed type surfaces → lint/CI → physically blocked).

Two modes. Green-field starts from a platform scaffold and builds outward. Retrofit runs an audit loop over an existing project, one merge-able commit per pass: inventory, tokens, componentize, build the gate, then mechanical enforcement. Each pass writes its state into `docs/system-audit.md`, so a cold session can resume from it.

```shell
/component-system-builder retrofit a component system onto this Astro site
```

Three reference files (`references/operations.md`, `references/enforcement.md`, `references/runtime-discipline.md`) load on demand rather than up front.

## Install

Requires Node.js (for `npx`).

```shell
# Install all skills, globally, for Claude Code
npx skills add gregbarbosa/skills -g -a claude-code -y

# Install just one skill
npx skills add gregbarbosa/skills -s handoff -g -a claude-code -y
```

Drop the `-g` flag to install into the current project (`.claude/skills/`) instead of your user directory.

Without `-a`, `npx skills add gregbarbosa/skills -g -y` installs into `~/.agents/skills` and links every detected agent. If you have PromptScript installed, a line like `✗ <skill> → PromptScript does not support global skill installation` is harmless: PromptScript has no global scope, and every other agent still installs. To avoid it, name your agents with one `-a` each (a comma list is rejected).

## Evals

`evals/` holds trigger evals for the skills Claude invokes on its own: each case checks that the right skill fires (or stays quiet) for a realistic prompt, against a no-skill baseline. Cases allow only the `Skill` tool, so nothing launches real agents. Run them from the repo root:

```shell
claude plugin eval . --no-publish --max-cost-usd 6 -j 4
```

A full run is 24 short sessions. Each case lists the skill directories it loads under `plugins:`; add a case per new model-invoked skill, with near-miss negative cases beside it: prompts that use the skill's trigger words but do not ask for the skill. A negative case needs no baseline, so run the negatives alone with `--case '<skill>-no-trigger-*' --ablation none` to halve their cost.

## Claude Code mods

The repo is also a Claude Code plugin marketplace (`.claude-plugin/marketplace.json`) for mods: function-hook plugins that add commands, bands and status lines inside Claude Code. Mods are Claude Code only, so they install separately from the skills above; `npx skills` ignores them.

| Mod | What it does |
| --- | --- |
| `handoff-compact` | `/handoff-compact [notes]` runs the `handoff` skill, then, once the file is saved under `~/.claude/handoffs/`, shows a band (`Handoff saved: <file> · compacting in 10s`, with Compact now and Cancel), compacts with the handoff's resume instructions and submits the resume prompt. Typing anything (at the terminal or through Remote Control) stops the countdown. An automated message, such as a notification or another session's note, only pauses it: the countdown starts again when that turn ends. An interrupted or failed turn waits for Compact now. Where the host lets no mod compact (the desktop app), the mod puts the `/compact` command in the prompt box instead, and sends the resume prompt once you run it. Needs the `handoff` skill installed. |

Install from the prompt of a terminal Claude Code session, answering `y` to add the marketplace and choosing the user scope:

```shell
/plugin install handoff-compact --marketplace gregbarbosa/skills
```

If you already load the mod from a local folder (`--plugin-dir` or `CLAUDE_CODE_PLUGIN_DIRS`), remove that entry when you install it here: both copies load otherwise, and each runs its own countdown and compaction.

An installed mod is a copy in the plugin cache, kept per version. To pick up a newer one:

```shell
claude plugin marketplace update gregbarbosa
claude plugin update handoff-compact@gregbarbosa
```

then restart Claude Code. The update compares versions, so a change merged without a `version` bump in the mod's `plugin.json` never reaches an installed copy.

To work on a mod, run it from your clone with `claude --plugin-dir mods/<name>`, then `claude plugin validate mods/<name>` and `claude plugin test mods/<name>` before opening a PR. Every PR that changes a mod bumps its `version`. `python3 -m unittest discover tests` checks what a mod shares with a skill (`handoff-compact`'s resume text matches the `handoff` skill's `/compact` line).

## Add or modify a skill

```shell
git clone https://github.com/gregbarbosa/skills.git
cd skills
npx skills init my-new-skill        # scaffolds skills/my-new-skill/SKILL.md
# edit skills/my-new-skill/SKILL.md, then:
git add . && git commit -m "Add my-new-skill" && git push
```

Pushed changes are live immediately; `npx skills add` pulls `main`.

### Claude Code frontmatter

Beyond the portable `name` and `description`, some skills use Claude Code's own frontmatter. Whether every other agent ignores keys it does not know is untested here; claude.ai uploads accept only the portable set, so strip these before an upload.

| Key | Skills | Effect in Claude Code |
| --- | --- | --- |
| `argument-hint` | `handoff`, `transcribe` | Autocomplete hint after the slash command. |

In a body, `${CLAUDE_SKILL_DIR}` resolves to the skill's directory; each use says what to read it as outside Claude Code. Dynamic `` !`command` `` injection is not used. In headless `claude -p` tests (2.1.292), a plain `echo` ran under `allowed-tools: Bash(echo:*)`, but `echo "$VAR"` and a `cmd || echo fallback` did not, even pre-approved, and each left the whole skill empty; everything ran under `--allowedTools Bash`. Interactive sessions were not tested.

## Layout

```
skills/
  <name>/SKILL.md
  <name>/references/*.md      # optional, loaded on demand
  <name>/<config>.json        # optional
mods/
  <name>/.claude-plugin/plugin.json
  <name>/hooks/hooks.json, register.tsx, *.test.ts
  <name>/types/index.d.ts     # the mod's state contract
.claude-plugin/marketplace.json   # lists the mods
```

Each skill is one folder containing a `SKILL.md`. The `skills` CLI discovers them automatically, and sibling files and subdirectories install alongside it. Each mod is one plugin folder under `mods/`, listed in the marketplace file.
