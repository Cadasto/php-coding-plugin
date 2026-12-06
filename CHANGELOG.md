# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.

- Keep a Changelog: https://keepachangelog.com/en/1.1.0/
- Semantic Versioning: https://semver.org/spec/v2.0.0.html

## [Unreleased]

## [0.3.0] - 2026-12-07

### Added
- Skills: `idioms.md` gains `## Newer in PHP 8.6 (hints)` with the 8.6 idioms and deprecations.
- Skills: `security.md` notes the PHP 8.6 session defaults.
- Skills: `laravel.md` says where a Laravel app's Pint preset, Larastan level and test framework win over this plugin's defaults, keeps models and controllers open, and gives the Laravel forms of the SQL, mass-assignment, Blade and `env()` rules; framework idioms stay with Laravel Boost.
- Skills: the index gains *Symbol questions*: the `LSP` tool (official `php-lsp` plugin, Intelephense free tier) for definitions, uses and implementers, `grep` as a stated fallback.
- Skills: `idioms.md` ignores a PHPStan error by identifier with a reason, and never grows the baseline to pass; the reference `phpstan.neon` and `/php-lint-setup` set `reportIgnoresWithoutComments: true`.
- Skills: `testing.md` fails on PHPUnit's own deprecations (`failOnPhpunitDeprecation`) and names the PHPUnit 13 removals.
- Skills: `slim.md` adds the CSRF and `MethodOverrideMiddleware` order rule, with `slim/slim` `^4.16.1` (GHSA-w62v-rcw8-mxvw).
- Skills: `guzzle.md` warns that a `host:port` path replaces the base host (deprecated in 8.6) and resumes timed-out reads with `read()`.
- Skills: `opentelemetry.md` covers `OTEL_CONFIG_FILE`, the gRPC endpoint default and sem-conv `^1.45.1`; `symfony-components.md` covers the 8.2 signal exit code.
- Evals: `laravel-pint-and-input` case.
- Validator: `scripts/validate.py` fails when a `/php-lint-setup` config block and its `references/` file differ, comments aside.

### Changed
- Docs: current stable is PHP 8.6.0 (was 8.5.11); 8.5 and 8.6 features are hints on the 8.4 pin, in `README.md`, `AGENTS.md`, `docs/install.md`, the index, the agent and the Cursor rule `rules/php-context.mdc`.
- Skills: library references re-read against their changelogs up to Guzzle 8.6.2, Monolog 3.13.0, OpenTelemetry sdk 1.19.0, Slim 4.16.1 and Symfony 8.2.0 (was: latest versions noted, rules not re-read).
- Skills: `security.md` requires PHP 8.4.28 or later, or 8.5.13 (was 8.4.27), and Composer 2.11.3; the `policy` block is credited to Composer 2.10.
- Skills: `monolog.md` requires `^3.13`, which fixed three formatter security bugs.
- Skills: `testing.md` says `with()` on a stub never checked arguments and is deprecated since PHPUnit 12.5.11.
- Skills: `idioms.md` lists the remaining PHP 8.6 deprecations.
- Skills: `/php-lint-setup` suggests `phpstan/phpstan` `^2.1.41` and `failOnPhpunitDeprecation`, leaves `.php-cs-fixer.php` out of a Laravel app, and warns that php-cs-fixer and the BC check do not run on PHP 8.6 yet.
- Skills: the index description covers Laravel apps' tooling and moves the tool versions to shorter form; non-Laravel scope is unchanged.
- Agents: `php-reviewer` reads the index from the plugin install on Cursor, sets `permissionMode: readonly`, says so when the skill cannot be loaded, and defers to a Laravel app's Pint and Larastan.
- Hooks: on Cursor, `session-start.sh` prints the index's `SKILL.md` path for subagent briefs; a Laravel app maps to `laravel.md`.
- Cursor rule `rules/php-context.mdc`: rows for a Laravel app and for `@phpstan-ignore` and the baseline.
- Docs: `AGENTS.md`, `README.md`, `docs/install.md` and `docs/authoring.md` carry the 2026-12-04 tool versions, the Laravel scope and the `php-lsp` option.

## [0.2.1] - 2026-10-27

### Added
- Validator: `scripts/validate.py` fails a `hooks/cursor-hooks.json` without `"version": 1` or with `${CLAUDE_PLUGIN_ROOT}`.

### Fixed
- Hooks: on Cursor, `session-start.sh` and `format-on-save.sh` read the workspace from `CURSOR_PROJECT_DIR`, not the plugin install, and stay silent without it.
- Hooks: on Cursor, `session-start.sh` returns its line as JSON `additional_context` and names `/php-coding`.
- Hooks: `hooks/cursor-hooks.json` declares `"version": 1` and a `timeout` per hook.

## [0.2.0] - 2026-10-19

### Changed
- Agents: `php-reviewer` follows the agent description form (typical triggers, a *When to invoke* section) and reviews only `.php` files and `composer.json`, naming the other files in a diff, unread, in its closing line.

## [0.1.0] - 2026-10-01

Initial plugin. Pin is PHP 8.4. Current stable recorded as PHP 8.5.11; 8.5 features are hints. Style is PER Coding Style 3.1.

### Added
- Skills: `php-coding` index with references `style`, `idioms`, `testing`, `security`, `compatibility`, `psr`, `guzzle`, `monolog`, `opentelemetry`, `slim`, `symfony-components`.
- Skills: `/php-lint-setup` writes `.php-cs-fixer.php` (`@PER-CS` plus `declare_strict_types`) and `phpstan.neon` (level 8, `phpVersion: 80400`). Rector is optional and default-off.
- Agent: `php-reviewer`, report-only, loads `php-coding` through the Skill tool.
- Cursor rule: `rules/php-context.mdc` for `**/*.php`, mirroring the index.
- Hooks: `session-start.sh` names the library references that match `composer.json`; `format-on-save.sh` runs php-cs-fixer on the edited file. Wired for Claude Code and Cursor.
- References: `references/php-cs-fixer.php`, `references/phpstan.neon`, `references/rector.php`.
- Evals: twelve `claude plugin eval` cases, each grading the answer, the skill trigger, and the reference read.
- Validator: `scripts/validate.py` checks manifests and parity, kebab-case names, frontmatter, description length, reference links and orphans, and the Cursor rule mirror.
