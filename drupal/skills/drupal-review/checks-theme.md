# Theme checks

Run these on every review of theme code: Twig templates, theme hooks, libraries, JavaScript and components. Reference file names are relative to the `drupal-dev` skill's `references/` folder.

Themes implement hooks in `THEME/src/Hook/` classes; `.theme` and `theme-settings.php` are deprecated in 11.5, still load on 12 and go in 13. Olivero, Claro and Stable 9 are contrib themes now; core ships Default Admin and Starterkit.

**What is critical in theme code:** XSS via `|raw` on user input, `$(document).ready()` instead of `Drupal.behaviors`, missing `once()` (causes duplicate event listeners after AJAX), broken cache metadata that causes stale content, hook functions in `.inc`/`includes/` files (ignored in Drupal 12), base theme or library overrides pointing at Olivero/Claro/Stable 9 without the contrib project.

**What is a standards violation:** Deviations from Drupal 12 theming patterns — hooks in a `.theme` file or `theme-settings.php` instead of `src/Hook/`, `\Drupal::service()` inside hook classes, wrong CSS SMACSS weight, per-file `weight:` instead of `before`/`after`, `hide()`/`show()`, missing library dependency declarations, stale SDC `$schema` URL, template naming convention errors.

**What to recommend:** Best-practice improvements — using SDC instead of inline components, `html_classes()`/`html_cva()` instead of string-built class lists, design tokens for tunable values, responsive images, lazy builders for per-user content, accessibility enhancements.

## Checks

**Twig / Security**
- No `|raw` on user-supplied variables — Twig auto-escapes by default; `|raw` disables that protection
- `{{ content|without('field_x') }}` used instead of manually listing fields — `|without` preserves cache metadata; manual field listing silently drops it
- No `{% set %}` blocks used to build markup strings that are then output with `|raw`

**Theme PHP**
- Hooks are `#[Hook]` methods in `src/Hook/` (11.3+); a `.theme` file with functions is deprecated (11.5), and any hook in another file does not run on Drupal 12
- Hook classes inject services instead of calling `\Drupal::service()`; theme hook attributes do not use `order:`/`module:` (unsupported in themes)
- `theme-settings.php` replaced by `#[Hook('form_system_theme_settings_alter')]`
- `core_version_requirement` is at least `^11.3` when `src/Hook/` exists (`^11.5 || ^12` for new themes)

**Caching**
- Preprocess hooks that add custom variables also bubble up the correct `#cache` metadata
- Block preprocess: `getCacheContexts()`, `getCacheTags()`, `getCacheMaxAge()` overridden when block content varies
- No `max-age: 0` components embedded directly — lazy builders used instead

**JavaScript**
- `Drupal.behaviors` used instead of `$(document).ready()` or `DOMContentLoaded`
- `once()` wraps every `attach()` handler — without it, AJAX and htmx requests re-attach listeners and cause duplicates
- `core/once` and `core/drupal` declared as library dependencies

**Libraries**
- Every JS file that uses `$` declares `core/jquery` as a dependency — don't assume jQuery is global
- CSS files placed under the correct SMACSS weight key (`base`, `layout`, `component`, `state`, `theme`)
- Ordering done with `before:`/`after:` (11.5+), not per-file `weight:` (deprecated; negative weights are ignored) or fake dependencies
- `libraries-override`/`libraries-extend` do not reference `olivero/*`, `claro/*`, `bartik/*` unless that contrib theme is installed

**Template naming**
- Underscores in PHP hook names become single hyphens in filenames; `__` (double underscore in hook) → `--` (double hyphen in filename)
- Templates placed in a logically organized subdirectory under `templates/`

**SDC**
- `$schema` points at `core/assets/schemas/v1/metadata.schema.json`, not the removed `core/modules/sdc/...` path
- `with_context = false` on includes; `{{ attributes }}` used; heading level is a prop
