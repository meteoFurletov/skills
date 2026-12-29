# skills

Public collection of agent skills, shipped as the `meteof-skills` Claude Code
plugin from a marketplace that lives in this repo. The marketplace also lists
`balka` (`../balka`) and `balka-changes` (`../balka-changes`), each in its own
repo. Private counterpart:
`../skills-private`.

## Layout

- `.claude-plugin/marketplace.json` — marketplace manifest, one entry per plugin.
  The `meteof-skills` entry uses `"source": "./"` because the repo root *is* that
  plugin; the others point at their repos' `https://` addresses by `url` source.
  Not the `github` shorthand: that clones over SSH and fails for
  anyone without GitHub SSH keys.
- `.claude-plugin/plugin.json` — the `meteof-skills` manifest. Bump `version` on
  every release.
- `skills/<name>/SKILL.md` — one directory per skill. Nothing else in `skills/`
  belongs there: every subdirectory is loaded as a skill, so templates and scratch
  files live in `templates/`, not here.
- `templates/skill/` — starting point for a new skill.

## Rules

- The frontmatter `description` is the whole triggering surface. Write it as
  "use when …" plus the literal words a user would type. A vague description means
  the skill never loads.
- Do not restate a skill's content in `README.md` — link to it. The table there
  carries one line per skill and its license.
- A skill carrying an upstream license keeps its own `LICENSE` file inside its
  directory and is listed in the README licensing section. The repo default is MIT.
- `balka-changes` versions in its own repo. Its entry here changes only when its
  name, source or description does.
- The `balka` entry is pinned by `sha` to 0.7.0, the last version that was a
  plugin. Do not unpin it: Balka's `main` has no plugin files, so an install from
  there succeeds and adds nothing. Removing the entry breaks the projects that
  still use the plugin.
- Validate before committing: `claude plugin validate .`
- An installed plugin's skill descriptions load into every session. Keep the
  count low and the wording tight.
- Anything with client names, credentials, or internal TKB/Knigomag specifics goes
  to `../skills-private`, not here.
