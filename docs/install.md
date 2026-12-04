# Installing the PHP Coding Plugin

> This plugin is Markdown and JSON, plus two shell hooks and reference PHP config. There is no build step and **no MCP server** to wire up.

This plugin is distributed for both [Claude Code](https://docs.claude.com/en/docs/claude-code/plugins) (`.claude-plugin/`) and [Cursor](https://cursor.com/docs/plugins) (`.cursor-plugin/`). Skill, agent, and rule content is shared; only the manifest and hook layer differ.

## Claude Code

### Install (from the Cadasto marketplace)

```
/plugin marketplace add Cadasto/plugin-marketplace
/plugin install php-coding@cadasto
```

The marketplace name is `cadasto`, so the plugin is addressed as `php-coding@cadasto`.

### Load a local working copy (development)

```bash
claude --plugin-dir /path/to/php-coding-plugin
```

The flag loads the plugin for that session only. Pass it again in each new session.

### Inspect / update

```bash
claude plugin validate .
claude plugin details php-coding
```

A session restart is required for an update to take effect.

## Cursor

Add this repository as a plugin (Cursor **Settings → Plugins**, via Git URL or local path). The repo root contains `.cursor-plugin/plugin.json`, which declares the `skills`, `agents`, `rules`, and `hooks` paths. After changing content locally, reload or reinstall the plugin so Cursor picks it up.

## Host toolchain

Installing the plugin needs no PHP toolchain. Enforcement does. The pin is **PHP 8.4** (`"php": "^8.4"`). Current stable on 2026-12-03 is **PHP 8.6.0**. A repo on 8.4 must not use 8.5- or 8.6-only syntax; PHPStan `phpVersion: 80400` is what rejects it.

| Tool | Used for | If missing |
|------|----------|------------|
| PHP 8.4.28+ | running the tools; 8.4.28 and 8.5.13 are the latest security releases; 8.6.0 is current stable, but php-cs-fixer 3.95.33 and the BC check do not run on it yet | no toolchain |
| `vendor/bin/php-cs-fixer` | `@PER-CS` plus `declare_strict_types`; the format-on-save hook | hook no-ops; style is not enforced |
| `vendor/bin/phpstan` 2.1.41+ | level 8, `phpVersion: 80400`, `reportIgnoresWithoutComments` | type errors are not enforced |
| `vendor/bin/phpunit` | the `testing` reference | tests are not run |
| Composer 2.4+ (2.11.3+ recommended) | `composer audit`, the `security` reference's backstop; 2.11.3 fixes `audit` ignoring `policy.advisories.audit` | advisories are not checked |
| `vendor/bin/rector` | optional PHP 8.4 modernization | leave it uninstalled; it is default-off |
| `intelephense` with the official `php-lsp` plugin | the `LSP` tool for the index's *Symbol questions* (definition, references, symbols on the free tier) | symbol questions fall back to `grep` |
| `vendor/bin/pint` (Laravel apps) | the style check in place of php-cs-fixer, per `laravel.md` | the project's own Pint setup decides |

`/php-lint-setup` writes the reference config. Install the binaries with Composer in the target repo, for example `friendsofphp/php-cs-fixer`, `phpstan/phpstan:^2.1.41`, and `phpunit/phpunit:^12.5`. Download PHP from <https://www.php.net/downloads.php>.

The format-on-save hook looks for `.php-cs-fixer.php` (or `.php-cs-fixer.dist.php`) and `vendor/bin/php-cs-fixer` in its working directory, then for `php-cs-fixer` on `PATH`. Claude Code runs it in the session's current directory. Cursor runs it in the plugin install, so the hook changes to `CURSOR_PROJECT_DIR` first. It does not install the fixer.
