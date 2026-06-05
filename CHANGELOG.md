# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/), and the project follows
[Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-06-05

Documentation and example fixes only — the `sync-ai-rules.py` generator is
unchanged (`check` / `self-test` behavior is identical).

### Fixed
- GitLab CI example (`examples/gitlab-ci.ai_rules_check.yml`) was missing the
  runner `tags:`. On a mixed fleet whose default runner is a shell executor (e.g.
  a global `default: tags: [werf]`), a job with no `tags:` inherits that shell
  runner, `image:` is silently ignored, and the steps run on the host. Both
  variants now set `tags: [docker]`, with the executor/runner-tag caveat explained
  in the example and in README step 7.

### Added
- README "Rule file anatomy": the comma-glob gotcha — Cursor's bare
  `globs: a, b` is parsed as **one** glob (the whole string), not a list, so it
  yields no nested pointers. Convert to a YAML list `[a, b]` or block form.
- README "Glob handling": nested pointers are directory-level; treat every
  generate/check `WARNING` as a coverage gap (aim for zero warnings).
- README "Migrating an existing project" section: normalize comma globs, fix
  stale (fatal) glob paths via a probe run, remove the old-marker generated layer
  by hand (with the `find -delete` vs `-prune` caveat), and use a `/*.mdc`-anchored
  boundary so a lazy-loaded rules subdirectory stays tracked.
- README "Verify the setup" checklist (self-test, zero-warning check, small root
  pointer file, nested-pointer spot-check, boundary skip of local-only rules).

## [1.0.0] - 2026-06-01

### Added
- Initial public release of `sync-ai-rules.py` — a dependency-free Python
  generator with `generate`, `check`, and `self-test` commands.
- Project config (`sync-ai-rules.config.json`): `prune_dirs` and `allowlist`,
  loaded from next to the script, so the tool is project-independent.
- Generated navigation layer: root + nested `AGENTS.md` / `CLAUDE.md` derived
  from `.cursorrules` and `.cursor/rules/*.mdc`.
- Shared/local boundary enforcement via `.cursor/rules/.gitignore`
  (`git check-ignore --no-index`): fails closed on a missing boundary file or
  `*` baseline, unsafe/stale/ineffective `!name.mdc` exceptions, a tracked but
  un-whitelisted rule, or deletion of the tracked rules directory.
- Path safety (realpath containment, symlink/absolute/non-existent rejection),
  per-file atomic writes, git-required fail-closed behavior, deterministic LF
  output with CRLF-drift detection.
- Setup examples: `pre-commit` hook, GitLab CI (Dependency Proxy and plain),
  GitHub Actions, Makefile targets, `.gitattributes`, `.cursor/rules/.gitignore`.
