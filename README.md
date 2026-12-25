# Drupal skills

Agent skills for Drupal 11 and 12 development: write and change module and theme code, review it, and run a major version upgrade. All three skills read one library of reference files that describes Drupal 12 as it was released, not as it was planned.

**Verified against:** Drupal core 12.0.1 and 11.5.1, Drush 15.0.0, PHPUnit 12.5. Checked on 25 December 2026.

**Status:** 0.1.0, early. The references were checked against the core source, and the hooks and agent pass their tests, but the set has had little use on real sites yet. Reports of what works and what does not are welcome as [issues](https://github.com/hussainweb/drupal-skills/issues).

## What is in it

| Skill | Use it to |
|---|---|
| [drupal-dev](./drupal/skills/drupal-dev/SKILL.md) | Write, change and debug module and theme code, and run the site from the command line. Scaffolding a new module is one workflow in it. It holds the reference library, so install this one whatever else you install |
| [drupal-review](./drupal/skills/drupal-review/SKILL.md) | Have a module, a theme or a pull request judged, with findings by severity: security, caching, accessibility, and what Drupal 12 deprecated or removed. It reads; it does not edit |
| [drupal-upgrade](./drupal/skills/drupal-upgrade/SKILL.md) | Plan and run a major version upgrade, 11 → 12 first |

Beside the skills:

- **[`references/`](./drupal/skills/drupal-dev/references/README.md)**: 30 reference files the skills read as they need them. They keep two things apart that most guides merge: what Drupal 12 *removed*, and what it only *deprecated* and still runs. Material for Drupal 10 and older is in `references/archive/`.
- **[Field notes](./drupal/skills/drupal-dev/references/22-drupal-12-field-notes.md)**: a dated file on what early Drupal 12 upgrades ran into: contrib without a release, open core bugs, leaving Gin, tooling and hosting caveats. It ages; check its date.
- **A session note** (Claude Code): in a Drupal project, the agent is told the site's core and Drush versions and which CLI to use, read from `composer.lock`.
- **A `drush` guard** (Claude Code, Codex, Antigravity): Drush 15 has no `drush` command, and its commands run through core's `vendor/bin/dr`. A `drush` call on such a site is stopped before it runs, with the `dr` form to use. Codex and Antigravity need Node 22.18 or newer for it.
- **A `drupal-reviewer` agent** (Claude Code, Antigravity): read-only, takes one lens of a large audit so the review skill can work in parallel.

## Install

The plugin is the [`drupal/`](./drupal) folder. Installing it as a plugin is the recommended way: it brings the three skills, the hooks and the reviewer agent together.

**Claude Code**

```
/plugin marketplace add hussainweb/drupal-skills
/plugin install drupal@drupal-skills
```

**Antigravity**

```bash
git clone https://github.com/hussainweb/drupal-skills.git
agy plugin install ./drupal-skills/drupal
```

**As skills only (`npx skills`, or any agent without plugins)**

```bash
npx skills add hussainweb/drupal-skills
```

Select `drupal-dev` every time: it holds the reference library, and `drupal-review` and `drupal-upgrade` read it as `../drupal-dev/references/` from their own folders. Installed without it, those two have nothing to read and will say so. This route brings the skills alone: no session note, no `drush` guard and no reviewer agent.

To install by hand, copy the folders under `drupal/skills/` side by side into your agent's skills folder.

## What it does not cover

- **The drupal.org contribution process** (issue forks, merge requests, issue writing, releases). Use the `drupalorg-*` skills in [mglaman/mstack](https://github.com/mglaman/mstack); the skills here point to them for a module that is or will be a drupal.org project.
- **Drupal Canvas code components.** See [drupal-canvas/skills](https://github.com/drupal-canvas/skills).
- **Drupal 10 and older as a target.** Drupal 10 reached end of life on 11 December 2026. The archive explains how to get such a site to Drupal 11.

## Working on it

```bash
python3 scripts/check_repo.py                      # agent twins, skill size, reference links
node --no-warnings --test drupal/core/tests/*.ts   # the command hook and version detection
claude plugin test drupal                          # the Claude Code hooks module
claude plugin validate --strict . && claude plugin validate --strict drupal
agy plugin validate --strict drupal                # Antigravity manifest
```

Everything an installer receives is under `drupal/`; the repository root holds only what maintaining it needs (this README, CI, the check script, and the beads issue database in `.beads/`).

- `drupal/skills/`: the three skills, each with `evals/`.
- `drupal/skills/drupal-dev/references/`: the reference library; `theme/` for theme topics, `archive/` for Drupal 10 and older. It sits inside `drupal-dev` so that a skills-only install carries it.
- `drupal/core/`: code the hooks of every agent share, with its Node tests.
- `drupal/claude-code/`, `drupal/codex/`, `drupal/hooks.json`: the hooks for each agent.
- `drupal/agents/` and `drupal/claude-code/agents/`: the reviewer agent in Antigravity's and Claude Code's schema, with the same body.

When a reference changes, check the claim against the Drupal core source for the versions named at the top of this file, and update that line when a new core or Drush release has been checked.

## Credits

Several rules in the references were prompted by other people's Drupal skill sets and then checked against core: [mglaman/mstack](https://github.com/mglaman/mstack), drupal.org's [AI Best Practices](https://www.drupal.org/project/ai_best_practices) and [grasmash/drupal-claude-skills](https://github.com/grasmash/drupal-claude-skills).

## License

[MIT](LICENSE)
