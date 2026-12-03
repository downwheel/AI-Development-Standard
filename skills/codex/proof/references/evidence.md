# Evidence reference

Single source for the verification kit contract, the feature map, completion evidence and verification-minded requests. Used by `proof`, `implement`, `integrate`, `diagnose`, `code-check`, `pr-summary` and `design`.

## Command contract

Keep the set small and named by intent. Reuse existing scripts under these names when they already do the job.

| Command | Does | Prints |
|---|---|---|
| `up` / `down` | start from a known clean state (empty data directory, migrations and seed when the app persists data; a fresh process when data lives in memory) until the app is *usable*; record the PID of the actual server process, not a wrapper; stop exactly what `up` started | ready / stopped, URL or PID |
| `doctor` | read-only health check of the running app | OK or FAIL with one-line cause |
| `seed --fixture <name>` | deterministic test data, through the project's fixture loader or its public API; match records by stable keys when ids are generated | fixture applied |
| `login --role <role>` | store an authenticated session for a role, outside Git | storage path |
| `check <feature>` | run the feature's scenario and expected results | pass/fail and a short failure summary |
| `evidence <feature>` | run the same scenario as `check` and capture screenshots, trace, video or response bodies; exit code follows the verdict | file paths only |

Rules:
- Names follow the contract; namespace them (for example `proof:check`) when the project already uses a bare name. The project instruction file's Verification entry records the actual names.
- Short output; details go to files. The results folder comes from an environment variable (for example `PROOF_RESULTS_DIR`) that the agent points at the Workspace `results/`; without it, fall back to a gitignored folder in the repository and print that path.
- Prefer stable handles (ARIA roles and labels, test ids) over brittle selectors.
- Clean up by recorded PID or container, never by process name; never delete evidence on cleanup.
- Credentials come from the environment or an existing session, never from Git, chat or the feature map.
- For repeated checks, project commands and CLIs cost fewer tokens than repeated browser-MCP exploration; keep MCP for exploration and one-off inspection.

## Feature map

One file per feature under the project's feature-map folder (default `docs/features/` unless the project has a documentation convention), plus an index listing the features, their `check` command, omitted commands and the map's status (`draft` or `confirmed`). Scenario code lives with the kit scripts; the map's "Driving it" section names the command. Fixed headings:

```markdown
# <Feature name> (<feature-id>)
## Sub-features
## How to get to it (user POV)
## Driving it
<command(s) or harness steps>
## Expected
<observable results: what the user sees, stored state, responses, console/network expectations>
## Must fail
<inputs or states that must be rejected, and how>
## Gotchas
<seed prerequisites, flaky areas, what is mocked, what is out of scope>
```

Rules:
- Expected and Must fail are acceptance content. Agents do not edit them to make a check pass; changes go through the user or the reviewed design.
- Document what the code cannot tell an agent: expected outcomes and how to reach them. Do not restate route tables or component lists.
- When several entry points exist, proving one convenient path is incomplete; list the others as unproven.
- Run status lives in check results, not in the map; do not write dated pass/fail notes into entries.
- The map drifts. When a check fails because the app legitimately changed, update the entry in `proof` Maintain mode after running the app.

## Completion evidence

A completion claim lists what was run, not what is believed. Use this block in implementation reports, design status and PR bodies:

```markdown
## Evidence
- Scope: <feature ids / behaviour>
- Ran: `<command>` → <result summary> (<environment / target>)
- Artifacts: <paths to screenshots, traces, videos, logs>
- Before / after: <failing run or symptom> → <passing run>
- Guardrails: <baseline or suppression delta, rules added or changed; "none">
- Not verified: <what was not run and why>
```

"Tests pass" or "build succeeded" without the command and its output is a claim, not evidence. Planned checks are reported as planned. A DOM simulation does not verify layout, real browser permissions or native dialogs.

## Writing a verification-minded request

When asking an agent (or a subagent) to do work:

1. State the goal and the **done check**: a pass/fail condition, and the evidence wanted (for example a test that reproduces the bug, then a recording of the fixed screen).
2. Give symptoms, reproduction steps, known facts and real constraints.
3. Leave out your theory of the cause at first; ask the agent to reproduce and explain the cause before fixing. A suggested cause narrows the search.
4. For a correctness review against a spec, ask for findings that affect correctness and skip style; a reviewer told to find problems always finds some. (`code-check` keeps its separate Standards pass.)

## High-risk behaviour

For concurrency, ordering, retries or multi-device flows, state tests rarely reach the bad interleavings. Prefer, in increasing cost:
- a state diagram (Mermaid `stateDiagram-v2`) in the design, reviewed for missing error, cancel, retry and duplicate-event transitions;
- property-based or model-based tests (fast-check `fc.commands`, Hypothesis `RuleBasedStateMachine`, FsCheck);
- a TLA+/PlusCal model checked with TLC, where each counterexample is replayed against the real code before it is believed.
