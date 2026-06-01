# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/), and the project follows
[Semantic Versioning](https://semver.org/).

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
