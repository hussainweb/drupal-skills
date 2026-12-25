# Module checks

Run these on every review of module code. They catch the most common mistakes and are worth checking before reading the full reference files. Reference file names are relative to the `drupal-dev` skill's `references/` folder.

**What is critical in module code:** security vulnerabilities, broken access control, data loss risks, and code that fatals or silently stops working on Drupal 12: removed APIs, hooks in `.inc` files, `hook_module_implements_alter()`, annotation-only plugin managers, test classes with annotation-only metadata, overrides of core methods missing `: void`, Drush commands in `src/Drush/Commands/`.

**PHP / OOP patterns**
- No `\Drupal::` static calls inside classes (hook classes, services, controllers, forms, plugins all use constructor injection; the only exceptions are `.install` files, `InstallRequirementsInterface`, static plugin methods and theme helper classes)
- PHP native attributes used, not Doctrine annotations: `#[Block(...)]` not `/** @Block(...) */`; custom plugin managers pass an attribute class (one that passes only an annotation class throws on 12.0)
- Constructor property promotion: `public function __construct(private readonly FooService $foo)` — the verbose property-then-assign pattern is outdated
- All parameters, return types, and properties have type declarations; `declare(strict_types=1);` at the top of each file

**Hooks**
- Hooks implemented as `#[Hook]` methods in `src/Hook/`, not as procedural functions. A `.module` file with hook functions is a standards violation (deprecated 11.5); hook functions in `.inc` files are critical (ignored in 12)
- No `hook_module_implements_alter()` or `hook_hook_info()` (removed in 12); ordering uses `order:`, `#[ReorderHook]`, `#[RemoveHook]`
- No `hook_requirements()` or `REQUIREMENT_*` constants; use `InstallRequirementsInterface`, `runtime_requirements`, `update_requirements`, `RequirementSeverity`
- `hooks_converted:` in `info.yml` is wrong (never a valid key); the parameter is `MODULE.skip_procedural_hook_scan` in `services.yml` and is pointless once the `.module` file is gone
- Hook classes are not registered or tagged in `services.yml` (auto-discovered); `#[LegacyHook]` shims are dead code (they served Drupal 10.1–11.0) and should be deleted

**Removed or deprecated functions**
- `drupal_static()`, `check_markup()`, `hide()`/`show()`, `watchdog_exception()`, `user_role_grant_permissions()`, `node_access_rebuild()`, `file_validate_*` upload validators
- `md5()`, `sha1()`, `crc32()` and weak `hash()` algorithms (core's PHPStan config rejects them); `uniqid()` for tokens
- Transactions without an explicit `commitOrRelease()`
- Dependencies on modules that left core in 12.0 (`search`, `toolbar`, `shortcut`, `contact`, `ban`, `telephone`, `history`, `field_layout`, `settings_tray`) or themes (`olivero`, `claro`, `stable9`) without the contrib project in `composer.json`

**Caching**
- Every render array has `#cache` with `tags` and `contexts` — missing cache metadata causes stale content for users
- Cache context is `user.roles` not `user` for role-based variations (the `user` context disables page caching)

**Security**
- No user input concatenated into SQL (use DB API placeholders)
- No `|raw` in Twig on user-supplied content (Twig auto-escapes; `|raw` bypasses it entirely)
- Routes have explicit `requirements:` keys, whether defined in YAML or `#[Route]`
- Forms do not rely on HTML5 client-side validation (disabled by default in 12); every rule is in `validateForm()` or a constraint

**Tests**
- `#[Group]`, `#[CoversClass]`, `#[DataProvider]` attributes, not `@group`/`@covers`/`@dataProvider` (PHPUnit 12 ignores annotations)
- `#[RunTestsInSeparateProcesses]` on every concrete Kernel/Functional/FunctionalJavascript test class
- Functional tests create the content types they use (`testing` profile has none)

**CLI**
- Commands are `#[AsCommand]` invokable classes in `src/Command/`; `src/Drush/Commands/`, `DrushCommands` and `drush.services.yml` do not load under Drush 15, the only Drush for Drupal 12
- Deploy scripts and docs that call `drush` on a Drupal 12 site fail: Drush 15 runs through `dr`; a script that ends at `dr deploy` needs a `dr cache:rebuild` after it

**Config**
- Config schemas defined in `config/schema/` for every key the module introduces
- `core_version_requirement` matches the APIs used (`^11.5 || ^12` for new code; a constraint that still names `^10` is stale, since Drupal 10 is end of life)
