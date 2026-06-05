<p align="center">
  <img src="assets/vetmanager-logo.svg" alt="Vetmanager" height="48">
</p>

# AI Rules Unification (`sync-ai-rules`)

**One source of truth for AI-assistant rules across Cursor, Codex CLI, and Claude Code.**

Cursor reads `.cursorrules` and `.cursor/rules/*.mdc`. Codex CLI and Claude Code
read `AGENTS.md` / `CLAUDE.md`. Maintaining both by hand drifts. This tool keeps
**one** source (the Cursor rules) and **generates** a thin `AGENTS.md` / `CLAUDE.md`
navigation layer (root + nested) that simply points each agent at the right rule
file. A `check` command fails on any drift, so the layer can never silently rot.

> Used in production at **Vetmanager** in the main monorepo. This repo is the
> extracted, project-independent engine plus a step-by-step setup guide.

**Version 1.0.1** · see [CHANGELOG.md](CHANGELOG.md).

## Repository layout

```
sync-ai-rules.py            # the generator (generate / check / self-test)
sync-ai-rules.config.json   # config template (prune_dirs, allowlist)
examples/                   # pre-commit, GitLab CI, GitHub Actions, Makefile,
                            #   .gitattributes, .cursor/rules/.gitignore
assets/vetmanager-logo.svg
CHANGELOG.md · LICENSE · README.md
```

---

## TL;DR for an AI agent

If you were handed this repo to reproduce the setup in another project, do this:

1. Copy `sync-ai-rules.py` and `sync-ai-rules.config.json` into the target repo
   (e.g. into `scripts/`). The script is location-independent (it finds the repo
   root via `git`).
2. Edit `sync-ai-rules.config.json`: set `prune_dirs` (heavy/ignored dirs to skip;
   **must** include `.git` and `.cursor`) and `allowlist` (usually `[]`).
3. Create `.cursor/rules/.gitignore` as **ignore-all + whitelist** (see step 2
   below). It is the shared/local boundary.
4. Make sure `.cursorrules` exists at the repo root (it is a source of truth).
5. Run `python3 scripts/sync-ai-rules.py generate`, then **commit** the generated
   `AGENTS.md` / `CLAUDE.md` files.
6. Add the Makefile targets, the `pre-commit` hook, and the CI job from
   `examples/` (adjust the script path).
7. Verify: `python3 scripts/sync-ai-rules.py self-test` and `... check` both pass.

Everything below explains each step in detail.

---

## What it generates

- **Root `AGENTS.md`** — links to `.cursorrules`, lists `alwaysApply: true` rules,
  and a catalog of the remaining rules with their `description`.
- **Root `CLAUDE.md`** — just `@AGENTS.md` (an import).
- **Nested `<dir>/AGENTS.md` + `<dir>/CLAUDE.md`** — created in the directories a
  rule's `globs` point at; they tell the agent which `.mdc` to read before editing
  files there.

Generated files never contain rule content of their own — only pointers. Each
carries an auto-generated marker; the tool only ever touches marked files.

## Commands

```
python3 scripts/sync-ai-rules.py generate   # build/update the layer, remove stale files
python3 scripts/sync-ai-rules.py check       # verify it is in sync (non-zero exit on drift)
python3 scripts/sync-ai-rules.py self-test   # run the tool's own test suite (isolated temp repo)
```

`check` is the authoritative gate (used by CI and the hook). `self-test` drives the
real CLI against a throwaway git repo and asserts behavior — run it in CI to catch
regressions in the tool itself.

## Requirements

- **Python 3.8+** — standard library only, no third-party dependencies.
- **git** — the shared/local boundary (`git check-ignore --no-index`) and the
  tracked-file scan (`git ls-files`) require it. The tool **fails closed** if git
  is unavailable, rather than silently producing a wrong layer.

---

## Setup (detailed)

> The snippets below assume the script lives at `scripts/sync-ai-rules.py`. If you
> put it elsewhere (Vetmanager uses `build/system_scripts/`), update the path in
> the Makefile, hook, and CI job accordingly.

### 1. Add the script and config

Copy `sync-ai-rules.py` and `sync-ai-rules.config.json` into the target repo.
**Both files must live in the same directory** — the script reads its config from
right next to itself (`<script-dir>/sync-ai-rules.config.json`), not from the repo
root. Then edit the config:

```json
{
  "prune_dirs": [".git", ".cursor", "vendor", "node_modules"],
  "allowlist": []
}
```

- **`prune_dirs`** — bare directory names never scanned or generated into (heavy or
  ignored trees). **Must include `.git` and `.cursor`.** Add your project's heavy
  dirs (e.g. `var`, `dist`, `build`, `.venv`, `node_modules`). Bare names only — no
  slashes, backslashes, drive letters, `.` or `..`.
- **`allowlist`** — repo-root-relative `AGENTS.md`/`CLAUDE.md` paths that may exist
  **without** the auto-generated marker (hand-written pointers you want left alone).
  Usually `[]`.

The config is **required** for `generate`/`check` (the tool refuses to guess);
`self-test` does not need it.

### 2. Define the shared/local boundary — `.cursor/rules/.gitignore`

> Only needed once you have `.cursor/rules/*.mdc` files. A project with **only**
> `.cursorrules` and no `.cursor/rules/` directory generates and checks fine
> without this file — skip to step 3.

This file decides which `.mdc` are **shared** (go into the generated layer) and
which are **local-only** experiments. The pattern is **ignore-all + explicit
whitelist**. Start with the copy-paste-safe **zero-rule** version (template:
`examples/cursor-rules.gitignore`):

```gitignore
*
!.gitignore
```

Then add one `!name.mdc` line **per shared rule, only after the file exists**:

```gitignore
*
!.gitignore
!my-first-rule.mdc
```

> Do **not** copy placeholder names like `!your-rule.mdc` for files you have not
> created — a whitelist entry without a matching file is a fatal error.

Only whitelisted (`!name.mdc`) rules are tracked and published; any other `.mdc`
you drop into `.cursor/rules/` stays personal and never leaks into committed
`AGENTS.md`. The tool enforces this boundary strictly — `check` fails on:

- a missing `*` ignore-all baseline (when `.cursor/rules/` exists);
- a missing `.cursor/rules/.gitignore` **when the rules directory exists**;
- an unsafe/broad un-ignore (e.g. `!*.mdc`);
- a `!name.mdc` whose file does not exist (stale entry — a future leak vector);
- a `!name.mdc` that a later rule re-ignores (ineffective — last match wins);
- a tracked `.mdc` that is **not** whitelisted (would be silently dropped);
- the whole `.cursor/rules/` dir deleted while its files are still tracked.

> **Root `.gitignore` caveat (important).** If your repository's **root**
> `.gitignore` ignores `.cursor/` (or `.cursor/rules/`), git cannot re-include the
> `.mdc` from the nested `.cursor/rules/.gitignore` — they stay ignored, so the
> tool sees the shared rules as "ineffective" and `check` fails. Re-include the
> rules directory in the **root** `.gitignore`:
>
> ```gitignore
> # root .gitignore — instead of a blanket ".cursor/":
> .cursor/*
> !.cursor/rules/
> ```
>
> (You cannot re-include a file whose parent directory is excluded, so ignore the
> *contents* of `.cursor/` selectively rather than the directory itself.)

### 3. Ensure `.cursorrules` exists

The root `.cursorrules` is the base rule and a source of truth the catalog links
to. `check` fails if it is missing.

### 4. Generate and commit the layer

```
python3 scripts/sync-ai-rules.py generate
git status                              # review the generated AGENTS.md / CLAUDE.md (root + nested)
git add AGENTS.md CLAUDE.md             # plus any nested <dir>/AGENTS.md, <dir>/CLAUDE.md it created
git commit -m "Add generated AI-rules navigation layer"
```

Commit the generated files so a fresh checkout has the layer before anyone runs
`generate`. (Root `AGENTS.md`/`CLAUDE.md` are always created; nested pointers
appear only where a rule's `globs` point — add the ones `git status` lists.)

### 5. Makefile targets

See `examples/Makefile.snippet`:

```makefile
ai-rules:
	python3 scripts/sync-ai-rules.py generate
ai-rules-check:
	python3 scripts/sync-ai-rules.py check
ai-rules-test:
	python3 scripts/sync-ai-rules.py self-test
.PHONY: ai-rules ai-rules-check ai-rules-test
```

### 6. pre-commit hook

Copy `examples/pre-commit` into `.git/hooks/pre-commit` (or merge the block into
your existing hook) and `chmod +x` it. On every commit it runs `check`; if the
layer drifted it regenerates and **aborts the commit** so you review and stage
exactly the files you intend (it does **not** auto-stage). Cost is ~0.1 s.

> The hook checks the working tree, not the staged subset, so a partially staged
> commit can still drift — CI is the authoritative safety net.

`.git/hooks/` is **local and untracked**, so teammates and fresh clones do not get
the hook automatically. For a versioned, repeatable install, keep the hook in a
tracked directory and point git at it:

```sh
mkdir -p .githooks
cp examples/pre-commit .githooks/pre-commit && chmod +x .githooks/pre-commit
git config core.hooksPath .githooks      # commit a note so the team runs this once
```

(Or adopt the [pre-commit](https://pre-commit.com/) framework and add a local hook
that runs `python3 scripts/sync-ai-rules.py check`.)

### 7. CI (GitLab) — with and without a Dependency Proxy

The job runs `self-test` then `check` on a plain Python image. Two variants:

**(a) Behind a GitLab Dependency Proxy** (what Vetmanager uses). Container pulls go
through the group Dependency Proxy to avoid Docker Hub rate limits. Use the
**predefined variable** form so the Runner injects proxy credentials automatically
— a hardcoded proxy path is pulled unauthenticated and the proxy answers `403`:

```yaml
ai_rules_check:
  stage: test
  image:
    name: ${CI_DEPENDENCY_PROXY_GROUP_IMAGE_PREFIX}/python:3.12
    entrypoint: [""]
  tags:
    - docker                   # override a default shell-executor tag — see note below
  before_script:
    - python3 --version
    - git --version            # check/self-test need git; fail fast if absent
  script:
    - python3 scripts/sync-ai-rules.py self-test
    - python3 scripts/sync-ai-rules.py check
  needs: []
  rules:
    - if: '$CI_PIPELINE_SOURCE == "schedule"'
      when: never
    - if: '$CI_COMMIT_TAG'
      when: never
    - if: '$CI_COMMIT_BRANCH'
```

**(b) Without a proxy** — pull the image straight from Docker Hub:

```yaml
ai_rules_check:
  stage: test
  image: python:3.12
  tags:
    - docker                   # override a default shell-executor tag — see note below
  before_script:
    - python3 --version
    - git --version
  script:
    - python3 scripts/sync-ai-rules.py self-test
    - python3 scripts/sync-ai-rules.py check
```

Notes:
- **Runner tag / executor (easy to miss).** `image:` only applies on a **docker**
  (or kubernetes) executor. If your pipeline's default runner is a **shell**
  executor — common with a global `default: tags: [werf]` or any project that runs
  `docker compose` directly — a job with no explicit `tags:` inherits that shell
  runner, `image:` is **silently ignored**, and the steps run on the host (failing
  if host `python3` is absent). Set `tags:` to your docker-executor runner tag
  (often `docker`) to override the default. The `before_script` here likewise
  overrides any global `before_script` (e.g. werf/trdl bootstrap) that would fail
  inside the plain python image.
- Use a full `python:3.12` image (not `-alpine`/`-slim` unless you confirm `git` is
  present) — `check`/`self-test` need `git`.
- The `rules:` skip `schedule` and tag pipelines (a doc-drift check must not block a
  release tag) and run on every branch pipeline. Adjust to your pipeline model. If
  you use merge-request pipelines, also match `$CI_MERGE_REQUEST_SOURCE_BRANCH_NAME`.
- `stage: test` must exist in your `stages:` list — rename it to a stage you have,
  or add `test` to `stages:`.

Both variants are in `examples/gitlab-ci.ai_rules_check.yml`.

**GitHub Actions** equivalent (`examples/github-actions.yml`):

```yaml
name: ai-rules-check
on: [push, pull_request]
jobs:
  ai-rules:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.12' }
      - run: python3 scripts/sync-ai-rules.py self-test
      - run: python3 scripts/sync-ai-rules.py check
```

### 8. (optional) Remind agents in `.cursorrules`

Add a short note so assistants regenerate the layer when they change rules:

```markdown
- AGENTS.md / CLAUDE.md (root and nested) are a generated pointer layer for Codex
  CLI / Claude Code and must never hold rule content of their own. If a task
  changed .cursorrules or any .mdc (frontmatter description/globs/alwaysApply
  included), run `make ai-rules` (or `python3 scripts/sync-ai-rules.py generate`)
  and confirm `make ai-rules-check` passes. Do not hand-edit files carrying the
  auto-generated marker.
```

### 9. Commit the setup (so it is repeatable)

Everything except `.git/hooks/` is version-controlled. Commit, in one or more
commits:

- `scripts/sync-ai-rules.py` + `scripts/sync-ai-rules.config.json`
- `.cursor/rules/.gitignore` (and your shared `.mdc`), root `.gitignore` re-include
  if you added one, and `.gitattributes`
- the generated layer: root `AGENTS.md`/`CLAUDE.md` + nested pointers
- `Makefile` targets, the CI job, and `.githooks/pre-commit` (if you use
  `core.hooksPath`)
- the `.cursorrules` reminder (step 8)

A fresh clone then has the layer and the gate without any manual setup (each dev
runs `git config core.hooksPath .githooks` once, or installs the hook).

---

## Migrating an existing project (already has AGENTS.md / .mdc)

If the repo already ships hand-written or differently-generated `AGENTS.md` /
`CLAUDE.md` (e.g. from an older inlining script), the first `generate` will refuse
until the tree is clean, because those files lack **this** tool's marker and are
treated as manual. Do this once, in order:

1. **Normalize globs.** Convert every Cursor-style comma list (`globs: a, b`) in
   `.cursor/rules/*.mdc` to a YAML list `[a, b]` (or block form). Otherwise those
   rules generate no nested pointers (see the comma-form gotcha above).
2. **Fix stale globs.** A glob pointing at a path that no longer exists is a
   **fatal** error. Run `generate` once as a probe (it aborts without writing on any
   error) and fix every reported path — update it to the real location or drop it.
3. **Remove the old generated layer.** Delete the pre-existing `AGENTS.md` /
   `CLAUDE.md` (root and nested) that carry the *old* marker or none — the tool only
   auto-removes files carrying its *own* marker, so old-marker files must go by hand.
   Mind that `find -delete` implies `-depth` and disables `-prune`; delete with an
   explicit path list, not a pruned `find`, so you don't recurse into `vendor/` etc.
4. **Add the boundary.** Create `.cursor/rules/.gitignore` (step 2 above) whitelisting
   your shared `.mdc`. If you keep lazy-loaded rule docs in a **subdirectory** (not
   parsed as rules), anchor the baseline as `/*.mdc` (not `*`) so the subdir stays
   tracked — the tool only probes a flat `.mdc`, so an anchored baseline still passes.
5. **Generate and verify** (next section).

## Verify the setup

After `generate`, confirm all of these before committing:

- `python3 scripts/sync-ai-rules.py self-test` → `self-test: OK`.
- `python3 scripts/sync-ai-rules.py check` → `check: OK (N managed files)` with
  **zero `WARNING:` lines** (each warning is a glob that produced no pointer — a
  coverage gap; fix the glob).
- Root `AGENTS.md` is a small pointer file (base rule + always-applied list +
  optional catalog) — not inlined rule bodies.
- Spot-check one nested `AGENTS.md`: it lists exactly the rules whose globs cover
  that directory.
- `.cursor/rules/.gitignore` boundary works: a non-whitelisted `*.local.mdc` is
  reported as `skipping local-only rule …` and never appears in the catalog.
- `make ai-rules-check` (or your hook / CI job) passes on a clean tree.

---

## Rule file anatomy (input)

The tool reads three frontmatter fields from each `.cursor/rules/*.mdc`:
`description`, `globs`, `alwaysApply`. A shared rule looks like:

```markdown
---
description: Apply when working with billing / tariff integration.
globs: src/Billing/**
alwaysApply: false
---
(the rule body — instructions for the assistant)
```

- `alwaysApply: true` → listed in the root "always read" block (no `globs` needed).
- `alwaysApply: false` + `description` → listed in the optional catalog; `globs`
  decide which directories also get a nested pointer.
- `globs` may be a single value or a YAML list — either the flow form
  `globs: [a/**, b/**]` or the block form (`globs:` then `  - a/**` lines).
- **Cursor's bare comma form is NOT supported.** `globs: a/**, b/**` (a plain
  comma-separated string, no brackets) is read as **one** glob — the whole string —
  not as two. That single "glob" then either warns and produces no nested pointer,
  or fatally errors, depending on how it happens to end. This is the #1 gotcha when
  importing rules written for Cursor: convert every comma list to `[a/**, b/**]` or
  the `- item` block form. (Cursor accepts both, so the conversion is safe.)
- `.cursorrules` (repo root) is the always-first base rule and has no frontmatter.

## Glob handling (reference)

> Nested pointers are **directory-level**: a glob decides *which directories* get a
> pointer, not which files. `dir/A.php` and `dir/**` produce the same pointer (at
> `dir/`). So an over-precise file glob buys nothing at the pointer layer (it only
> sharpens Cursor's own per-file auto-attach) — and an unsupported wildcard that
> yields no pointer silently drops the directory from coverage. Treat every
> generate/check **warning** as a coverage gap to fix, not noise: aim for zero.


A rule's `globs` decide where nested pointers are created:

- A trailing `/**`, `/*` or `/` → "this directory".
- A plain path → a file maps to its directory, a directory to itself.
- Any other wildcard (`dir/Prefix*.js`, `a/*/b.php`) is **not** expanded (a non-fatal
  warning) — the rule stays in the root catalog only, to avoid over-applying it.
- A non-existent path is **fatal** (likely a typo) — never remapped or silently
  dropped. Repo-root files in `globs` are intentionally skipped (already covered by
  the root catalog).
- Targets escaping the repo, absolute paths, or symlinks are rejected.

## Safety & determinism (reference)

- Path containment via `realpath`; symlink targets/outputs rejected; no writes into
  pruned dirs or outside the repo.
- Per-file atomic writes (`mkstemp` + `os.replace`) — no half-written files.
- Deterministic output: sorted, deduped, LF newlines (CRLF drift is detected),
  stable marker.
- git operations fail closed (never silently degrade).

> **Windows / CRLF:** the generator writes LF and treats CRLF as drift. If your
> team checks out on Windows with `core.autocrlf=true`, pin the rule sources and
> generated layer to LF via `.gitattributes` (see `examples/gitattributes`) so
> `check` does not fail on line endings.

---

## Troubleshooting

- **`check` fails / "out of sync"** → run `generate`, review the diff, commit.
- **"git is required"** → run inside a git work tree with `git` installed.
- **".cursor/rules/.gitignore ... unsafe / stale / ineffective"** → fix the
  whitelist (see step 2): explicit `!name.mdc` only, file must exist, and the `*`
  baseline must come **before** the exceptions.
- **"whitelist entry ... is ineffective" but the order looks correct** → your
  repository's **root** `.gitignore` probably ignores `.cursor/`. git cannot
  re-include a file whose parent dir is excluded, so the `.mdc` stay ignored.
  Re-include the rules dir in the root `.gitignore` (`.cursor/*` + `!.cursor/rules/`)
  — see step 2.
- **A committed rule is missing from the layer** → it is tracked but not whitelisted;
  add `!name.mdc` or `git rm` the file.

## License

MIT — see [LICENSE](LICENSE).

The Vetmanager logo (`assets/vetmanager-logo.svg`) is a trademark of Vetmanager
and is **not** covered by the MIT license; it is included for attribution only.
Remove it if you fork this for unrelated use. See [NOTICE](NOTICE).
