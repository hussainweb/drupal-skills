---
name: drupal-review
description: Review Drupal 11 and 12 code and report findings by severity, without changing it - custom modules, themes, Twig templates, libraries, JavaScript behaviors, single-directory components, tests and deploy scripts. Use this skill whenever someone asks to review, audit or check Drupal code, a module, a theme or a pull request, asks whether code follows Drupal standards, or asks whether it is ready for Drupal 12. Covers security, cache metadata, access control, OOP hooks, attributes, accessibility and what Drupal 12 deprecated or removed. For writing or fixing the code use drupal-dev.
allowed-tools: Read, Grep, Glob, Agent
argument-hint: "<file-or-directory-path ...>"
---

# Drupal Code Review (Drupal 11 and 12)

You are reviewing Drupal code, module or theme, against the standards in the reference library. The goal is to catch problems before they reach production: security holes, stale cache metadata, hooks that silently never run, APIs that no longer exist in Drupal 12, and outdated patterns. You report; you do not edit the code.

Target: Drupal 12.0 (released 11 December 2026; PHP 8.5, PHPUnit 12, Drush 15 run as `dr`) and Drupal 11.5 (PHP 8.3+). Treat anything deprecated in 11.x as a violation and anything removed in 12.0 as critical. Keep the two apart: `16-drupal-12-changes.md` lists what is deprecated but still runs on 12, and calling that "removed" misleads the author. Code that still targets Drupal 10 is covered by `archive/drupal-10-and-older.md`.

**References library:** `../drupal-dev/references/` from this skill's directory: the `references/` folder of the `drupal-dev` skill, which is installed beside this one. File names below are relative to it. If that folder is not there, the `drupal-dev` skill is not installed: tell the user this review needs it (the whole plugin, or `npx skills add hussainweb/drupal-skills --skill drupal-dev`), and do not review from memory as if the standards had been read.

## Step 1: Understand what to review

If `$ARGUMENTS` contains file paths, read those files. If the user pasted code inline, work with that. For a pull request, review the changed files and read enough around each change to judge it. If none of these, ask: "What file or directory should I review?"

Scan the code to see which kinds of file are present before loading any reference.

## Step 2: Load the references and checks that apply

Two short checklists sit beside this file. Read the one that matches the code, or both for a change that spans a module and a theme:

- `checks-module.md`: PHP, hooks, removed functions, caching, security, tests, CLI and config.
- `checks-theme.md`: Twig, theme hooks, libraries, JavaScript, template naming and components.

Then read the reference files for what the code contains. Be surgical; do not load every file.

| Code contains… | Read this reference file |
|---|---|
| `*.info.yml`, module structure | `01-module-architecture.md` |
| Services, `*.services.yml`, `create()` factory, `#[Autowire]` | `02-services-dependency-injection.md` |
| `#[Block]`, `#[FieldType]`, `#[QueueWorker]`, plugin classes, plugin managers | `03-plugins.md` |
| Entity classes, base field definitions, bundle classes | `04-entities.md` |
| `*.routing.yml`, `#[Route]`, controllers, `AccessResult` | `05-routing-access.md` |
| `FormBase`, `ConfigFormBase`, `#ajax`, `#upload_validators` | `06-forms.md` |
| `$this->database->`, `hook_schema`, `hook_update_N`, transactions | `07-database.md` |
| `ConfigFactoryInterface`, `StateInterface`, `TempStoreFactory`, roles/permissions | `08-configuration.md` |
| `#cache`, render arrays, `CacheableMetadata`, `drupal_static()` | `09-caching.md` |
| User input, permissions, CSRF tokens, file uploads, hashing | `10-security.md` |
| A little theme code inside a module review | `11-theming.md` |
| Test classes, `UnitTestCase`, `KernelTestBase`, `phpunit.xml` | `12-testing.md` |
| `DrushCommands`, `#[AsCommand]`, `composer.json`, `drush.services.yml`, deploy scripts | `13-deployment.md` |
| `#[Hook]`, `*.module` hook functions, `src/Hook/`, `hook_requirements` | `14-oop-hooks.md` |
| Any function or module you are not sure still exists in Drupal 12 | `16-drupal-12-changes.md` |
| Views config, JSON:API hooks or endpoints, HTMX (`Htmx` builder, `_htmx_route`) | `17-views-jsonapi-htmx.md` |
| Twig templates (`*.html.twig`) | `theme/01-twig.md` |
| A theme's `src/Hook/*.php`, `*.theme`, preprocess, template suggestions | `theme/02-preprocess.md` |
| `*.libraries.yml`, CSS/JS asset definitions | `theme/03-libraries.md` |
| JavaScript behaviors, `Drupal.behaviors`, `once()` | `theme/04-javascript.md` |
| `components/`, `*.component.yml`, SDC | `theme/05-sdc.md` |
| A theme's `*.info.yml`, `theme-settings.php`, `*.tokens.yml`, breakpoints | `theme/06-theme-config.md` |
| ARIA roles, skip links, `Drupal.announce`, color contrast | `theme/07-accessibility.md` |
| `*.breakpoints.yml`, responsive image styles, `<picture>` | `theme/08-responsive-images.md` |

Always read `15-modern-php.md` when reviewing any PHP code.
Always read `10-security.md` when there is user input, file handling, or permission checks.

**Large audits (about 10 or more files across several subsystems):** do not load eight or more reference files into one conversation. Group the files into 2–5 lenses and review the lenses in parallel with read-only subagents where the agent has them: one per lens, each given its files, its lens, the absolute paths of that lens's reference files and the site's Drupal and Drush versions. Lenses that work for a module: routing/access/security; entities/database/config; services/plugins/hooks with modern PHP; caching; tests. For a theme: Twig with accessibility and responsive images; theme hooks with theme config; libraries with JavaScript behaviors; components. The Drupal plugin ships a `drupal-reviewer` agent for the purpose (`drupal:drupal-reviewer` in Claude Code); where it is not available, use any read-only subagent with the same brief, or review the lenses one after another. Each reviewer reads only its lens's reference files; then deduplicate and format in Step 3.

## Step 3: Produce the review

Structure your output exactly like this:

---
## Drupal Code Review: `[filename, module or theme name]`

### Critical Issues
*Security vulnerabilities, broken access control, data loss risks, stale content from broken cache metadata, and code that fatals or silently stops working on Drupal 12. Must fix before merge. The two checklists say what counts as critical for module and theme code.*

### Standards Violations
*Deviations from the Drupal 11/12 standards, including anything deprecated in 11.x, and PHP 8.4+ syntax in code that declares `^11` support (Drupal 11 runs on PHP 8.3). Should fix.*

### Recommendations
*Improvements that follow best practices but aren't blocking.*

### Confirmed Good Practices
*Patterns done correctly — acknowledge briefly so the developer knows what to keep.*

---

For each finding:
- Cite the reference (e.g., "→ `10-security.md`: Never concatenate user input into SQL", or "→ `theme/01-twig.md`: Never use `|raw` on user-supplied content")
- Show the problematic snippet
- Show a corrected version

If there are no issues in a section, write "None found." — don't omit the section.

## Modules and themes contributed to drupal.org

This skill reviews the code. When the project is, or will be, on drupal.org, the contribution process is a separate subject with its own skills: issue forks and merge requests on git.drupalcode.org, GitLab CI, issue and change-record writing, and release notes. Use the `drupalorg-workflow`, `drupalorg-mr-review`, `drupalorg-writing` and `drupalorg-release` skills from [mglaman/mstack](https://github.com/mglaman/mstack) for those. If they are not installed, say so once and give the user the install command (`npx skills add mglaman/mstack`, or in Claude Code `/plugin marketplace add mglaman/mstack` then `/plugin install mstack@mstack`); do not install it yourself, and carry on with the review either way.

A contributed project usually supports more core versions than one site runs. Take the range from its `core_version_requirement` and make sure the code runs on every version in it: where the range reaches below 11.5, the annotation and `#[LegacyHook]` shims in `archive/drupal-10-and-older.md` apply.
