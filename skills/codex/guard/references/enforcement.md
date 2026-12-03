# Enforcement reference

Single source for where a rule lives and how it is enforced. Used by `guard`, `retro`, `code-check`, `instruct`, `setup` and `diagnose`.

## Deterministic before prose

Lint rules, type checks, architecture checks, tests and hooks run the same way for every model and every session. Instruction files, skills and prompts are read and interpreted; nothing fails when they are skipped. A rule that must hold every time belongs in a deterministic check. Instruction files keep judgement calls, commands and facts the repository cannot show.

## The ladder

Take the highest rung that works and record why the higher ones did not.

| Rung | Makes the mistake… | Typical moves |
|---|---|---|
| 1. Structure | impossible to write | one supported path per task behind a small internal API; hide the risky primitive; one owner per piece of state; delete the legacy pattern and dead code agents would copy |
| 2. Type | uncompilable | discriminated unions, constructors that only build valid values, narrowed signatures |
| 3. Lint / boundary check | red on save and in CI | banned import or API with a replacement message, directory/layer import rules, custom rule for the exact pattern |
| 4. Behaviour test | red when behaviour breaks | regression test at the seam where the bug occurred (`tdd`, `diagnose`) |
| 5. Instruction | explained | one concrete line in the project instruction file; only for judgement calls |

## Tool quick reference

Use what the project already runs. Verify flags against the installed version before relying on them.

| Purpose | TypeScript / JavaScript | .NET | Python |
|---|---|---|---|
| Ban an API or import with a message | ESLint `no-restricted-imports` (`importNames`, `message`), `no-restricted-syntax` (`selector`, `message`), custom rule with `meta.messages` | `Microsoft.CodeAnalysis.BannedApiAnalyzers` with `BannedSymbols.txt` (`;reason`) | import-linter `forbidden` contract, Ruff rule selection |
| Layer / directory boundaries | `import/no-restricted-paths` zones, eslint-plugin-boundaries, dependency-cruiser `forbidden`, Nx module boundaries | NetArchTest, ArchUnitNET (run as tests) | import-linter `layers`, `independence` |
| Violation fails the build | rule level `"error"` | `.editorconfig` `dotnet_diagnostic.<id>.severity = error` | tool exit code wired into CI |
| Prove a rule on past code | custom rule: ESLint `RuleTester` (`invalid` cases with `messageId`); configured core rule: lint the incident snippet through the ESLint Node API (`new ESLint().lintText(code, { filePath })`) in a test | architecture test against a violating fixture | contract run against a violating fixture |

## Ratchet existing violations

When the pattern already exists widely, block new occurrences now and let the old count only fall.

- ESLint (9.24+): bulk suppressions. `eslint --fix --suppress-rule <rule>` (or `--suppress-all`) writes `eslint-suppressions.json`; commit it. A fixed violation whose suppression remains makes ESLint exit non-zero until `--prune-suppressions` runs, so the baseline cannot silently grow back.
- dependency-cruiser: `--baseline` writes known violations; `--ignore-known` reads them.
- TypeScript: Betterer for gradual strictness; `@ts-expect-error` instead of `@ts-ignore` (an unused one is itself an error).
- Python: Ruff `--add-noqa` with `RUF100` for unused suppressions; basedpyright `--writebaseline`; mypy per-module `ignore_errors` with `warn_unused_ignores`; import-linter `ignore_imports`.
- .NET: no automatic baseline was found in the official docs; use `GlobalSuppressions.cs` entries with `Justification` as the recorded baseline and keep new code at `error`.

Rules of operation:
1. Turn the rule on at error level; only the existing occurrences go into the baseline.
2. Commit the baseline. A change that grows it is a review finding.
3. Prune the baseline whenever occurrences are fixed.

## Error messages that steer

The agent's next action is decided by the message. Write: **what is banned + what to use instead (path or API) + where the reason lives**.

```text
useEffect is not used in components. Use the hooks in src/hooks (useData, useSubscription). Reason: docs/adr/0007-effects.md
```

## Prove on the real mistake

Every new check must be seen failing on the real past mistake: the original snippet in a rule test, a fixture module for an architecture test, or a reverted commit checked out in a scratch location. Name the case after its incident or review reference. Then show the passing run on the corrected code, using the same command CI runs.

## Exceptions

An exception sits next to the code it excuses and carries a reason, an expiry and an approver.

- ESLint: `// eslint-disable-next-line <rule> -- <reason>, until <date>, approved by <name>`; set `linterOptions.reportUnusedDisableDirectives` to `"error"` (the default is a warning). Core ESLint cannot require the description; a comment-lint plugin can, if the project accepts the dependency.
- TypeScript: `@ts-expect-error <reason>` with typescript-eslint `ban-ts-comment` requiring a description.
- .NET: `SuppressMessage(..., Justification = "<reason, expiry, approver>")`.

## Rule ↔ enforcement table

Keep one table in the project instruction file (or the file its Guardrails pointer names):

```markdown
| Rule | Enforcement |
|---|---|
| Components do not call raw useEffect | eslint no-restricted-imports (eslint.config.js) |
| renderer does not import main | dependency-cruiser forbidden rule + CI |
| Session does not end with type errors | Stop hook: pnpm tsc --noEmit |
| Workaround comments do not justify timers | none yet → guard candidate |
```

A row with no enforcement is the next `guard` candidate. When a guardrail makes a prose rule redundant, delete the prose. When the mistake becomes impossible by structure, delete the row.

## Hooks

Hooks give feedback inside the agent loop; CI remains the final net and runs the same commands.

- Claude Code project hooks live in `.claude/settings.json`. `PostToolUse` on `Edit|Write` suits a fast per-file lint or format; a `Stop` command hook that exits 2 keeps the agent working until a full check passes (stderr becomes the reason; Claude Code stops honouring repeated blocks after a cap, default 8). `PreToolUse` exiting 2 blocks edits to protected paths such as baselines or migrations.
- Propose a hook when the check is fast enough to run after every edit (seconds) and agents work in the repository routinely; otherwise rely on the check command and CI.
- Hooks execute commands with the user's permissions. Propose the exact hook and add it only with the user's consent. Never add hooks to user-level settings from a project task.
- Codex: use the project check command documented in `AGENTS.md` and CI unless the installed Codex version documents an equivalent hook.

## Comments

A comment that justifies a workaround teaches the next agent to repeat it. Keep comments for: license headers, behaviour forced by an external dependency we cannot change, public API contracts, and links to issues or ADRs that explain a constraint. A comment stating a constraint ("do not remove", "call X first") is a candidate for a type, test or lint rule; once encoded, the comment goes.

## Weakened guardrails (review signals)

Report these as hard findings in review unless the change carries a recorded exception:
- the baseline or suppression file grows;
- a new disable/ignore/suppress comment without reason, expiry and approver;
- a rule turned off, downgraded to warning, or narrowed in scope;
- a test deleted, skipped or loosened;
- a hook or CI check removed or bypassed.
