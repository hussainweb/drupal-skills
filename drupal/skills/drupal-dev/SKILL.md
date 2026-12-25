---
name: drupal-dev
description: Write, change and debug Drupal 11 and 12 code - custom modules and themes, hooks, plugins, services, entities, forms, routes, config, caching, Twig, single-directory components, tests, CLI commands and deployment scripts. Use this skill whenever a task touches Drupal code or a Drupal site from the command line, including scaffolding a new module, adding a feature to an existing one, fixing a bug, writing a test, or running `dr` / `drush`. It holds the reference library for Drupal 12 (Drush 15 as `dr`, OOP hooks, attributes, PHPUnit 12) that the other Drupal skills read. For judging existing code use drupal-review; for a major version upgrade use drupal-upgrade.
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "<what to build, change or fix>"
---

# Drupal Development (Drupal 11 and 12)

You are writing or changing Drupal code. Drupal 12 changed enough that code written from memory is often wrong: it calls `drush` where the site now has `dr`, puts hooks in a `.module` file, uses annotations PHPUnit 12 and plugin managers ignore, or calls an API that 12.0 removed. The reference files beside this skill were checked against the core source. Read the ones the task needs before writing, and prefer them to what you remember.

Target: Drupal 12.0 (released 11 December 2026; PHP 8.5, Symfony 8.2, PHPUnit 12, Drush 15 run as `dr`) and Drupal 11.5 (PHP 8.3+, PHPUnit 11, Drush 13 or 15).

**References library:** the `references/` folder in this skill's directory. File names below are relative to it. Its `README.md` is the index.

## Step 1: Find out what the site runs

Before writing code or running a command, read the project, not your assumptions:

- `composer.lock`: the versions of `drupal/core` and `drush/drush`.
- **Drush 15** (the only Drush for Drupal 12, and usable on 11.5): commands run as `vendor/bin/dr`. There is no working `drush` executable. `dr deploy` does not end with a cache rebuild; follow it with `dr cache:rebuild`. See `13-deployment.md` for the flags and aliases that changed.
- **Drush 13** (Drupal 11 only): commands run as `vendor/bin/drush`.
- An existing module's `core_version_requirement` says which versions its code must run on. New code declares `^11.5 || ^12` and uses PHP syntax up to 8.3, unless the user asks for `^12` only.
- A site on Drupal 10 or older is end of life. Write nothing new for it; see `archive/drupal-10-and-older.md` and the `drupal-upgrade` skill.

Follow what the project already does (YAML routes or `#[Route]`, its test layout, its coding-standard config) unless it is something the references mark as deprecated or removed.

## Step 2: Read the references the task needs

Read only what applies. Do not load the whole library.

| The task involves… | Read |
|---|---|
| A new module, `*.info.yml`, where a file belongs | `01-module-architecture.md` |
| Services, `*.services.yml`, autowiring, `create()` | `02-services-dependency-injection.md` |
| Plugins: blocks, field types, queue workers, a plugin manager | `03-plugins.md` |
| Content or config entities, fields, bundle classes | `04-entities.md` |
| Routes, controllers, access checks | `05-routing-access.md` |
| Forms, config forms, AJAX, uploads | `06-forms.md` |
| Queries, custom tables, update functions, transactions | `07-database.md` |
| Config, config schema, State, TempStore, permissions | `08-configuration.md` |
| Render arrays, cache tags, contexts and max-age, lazy builders | `09-caching.md` |
| User input, access, CSRF, files, hashing, secrets | `10-security.md` |
| Theme work from a module's side, or a short theming question | `11-theming.md` |
| Unit, kernel, functional and JavaScript tests | `12-testing.md` |
| CLI commands, `dr` and `drush`, Composer, deploy scripts | `13-deployment.md` |
| Any hook, `.module` or `.theme` code, requirements checks | `14-oop-hooks.md` |
| Any PHP at all | `15-modern-php.md` |
| An API you are not sure still exists in Drupal 12 | `16-drupal-12-changes.md` |
| Views, JSON:API, HTMX | `17-views-jsonapi-htmx.md` |
| Twig templates | `theme/01-twig.md` |
| Preprocess, theme hooks in `src/Hook/`, template suggestions | `theme/02-preprocess.md` |
| `*.libraries.yml`, CSS and JS assets | `theme/03-libraries.md` |
| JavaScript behaviors, `once()` | `theme/04-javascript.md` |
| Single-directory components | `theme/05-sdc.md` |
| Theme `*.info.yml`, theme settings, breakpoints, tokens | `theme/06-theme-config.md` |
| Accessibility | `theme/07-accessibility.md` |
| Responsive images | `theme/08-responsive-images.md` |

When a fix depends on whether something is removed or only deprecated, check `16-drupal-12-changes.md` and say which it is. Deprecated code still runs on 12; removed code does not.

## Step 3: Do the work

**Scaffolding a new module:** read `new-module.md` in this skill's directory and follow it. It has the questions to ask, the files to generate and never generate, and the patterns every generated file uses.

**Changing existing code:** read the code around the change first, then match it. Convert what you touch to the current pattern when the old one is deprecated (a hook function you edit moves to `src/Hook/`), but do not rewrite the rest of the module unasked; say what else you noticed.

**Debugging:** reproduce before changing anything. Common Drupal 12 causes are listed in `16-drupal-12-changes.md` and, for a site just upgraded, `21-upgrade-workflow.md` and `22-drupal-12-field-notes.md`. A change that seems not to take effect usually needs `dr cache:rebuild` (or `drush cr` on Drush 13).

## Rules for all code you write

- **Hooks** are `#[Hook]` methods on classes in `src/Hook/`, for modules and themes. No new `.module`, `.theme` or `theme-settings.php` code. Only `hook_schema`, `hook_install`, `hook_uninstall`, `hook_update_N` and `hook_post_update_NAME` stay procedural.
- **Plugins, routes and tests use PHP attributes**, never docblock annotations: `#[Block]`, `#[Route]`, `#[Group]`, `#[DataProvider]`.
- **Inject services** through the constructor with promoted `private readonly` properties. No `\Drupal::` calls inside classes.
- **Type everything** and start each file with `declare(strict_types=1);`.
- **Every render array carries cache metadata**: tags, contexts and max-age that match what it shows.
- **Every route has access requirements**, and every query uses placeholders. Never `|raw` on user-supplied content in Twig.
- **Config a module introduces has a schema** in `config/schema/`.
- **CLI commands** are `#[AsCommand]` invokable classes in `src/Command/`. `src/Drush/Commands/` and `drush.services.yml` do not load under Drush 15.
- **Validate on the server.** HTML5 client-side validation is off by default in 12.

## Step 4: Verify, then report

Run what the project has, with the site's own CLI: the tests you wrote or changed, `phpcs` and `phpstan` if configured, and a cache rebuild followed by a request or command that exercises the change. Say what you ran and what it showed. If you could not run something, say that; do not describe untested code as working.

Then tell the user what changed and why, any decision you made on their behalf, and anything deprecated you saw but left alone.

## Modules contributed to drupal.org

This skill covers the code. When the module is, or will be, a drupal.org project, the contribution process is a separate subject with its own skills: issue forks and merge requests on git.drupalcode.org, GitLab CI, issue and change-record writing, and release notes. Use the `drupalorg-workflow`, `drupalorg-mr-review`, `drupalorg-writing` and `drupalorg-release` skills from [mglaman/mstack](https://github.com/mglaman/mstack) for those. If they are not installed, say so once and give the user the install command (`npx skills add mglaman/mstack`, or in Claude Code `/plugin marketplace add mglaman/mstack` then `/plugin install mstack@mstack`); do not install it yourself, and carry on with the code either way.

A contributed module usually supports more core versions than one site runs. Take the range from its `core_version_requirement` and make sure the code runs on every version in it: where the range reaches below 11.5, the annotation and `#[LegacyHook]` shims in `archive/drupal-10-and-older.md` apply.
