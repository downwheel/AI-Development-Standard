---
name: proof
description: AI가 앱을 직접 띄우고 조작해 증거를 남기는 프로젝트 검증 장치를 만든다. 기동, 점검, 조작, 증거, 정리 명령과 핵심 기능 지도를 만들거나 앱과 어긋난 기능 지도를 고칠 때 사용한다.
disable-model-invocation: true
---

# proof

Without a way to check, an agent stops when the work *looks* done. Give the project a durable verification kit: a few commands that launch, check, drive and clean up the real app, and a **feature map** that says how to reach each core feature and what must happen there. Every later implementation, diagnosis and review reuses it instead of rediscovering how to run the app.

Read [evidence.md](references/evidence.md) for the command contract, feature-map format and evidence format. Use [tool-routing.md](../design/references/tool-routing.md) for the test target and browser tooling.

## Modes

- **Create**: the project has no repeatable way to prove its behaviour.
- **Maintain**: the feature map or commands disagree with the app (a failed check, a moved screen, a report from another skill). Fix only entries confirmed by actually running the app.

## Process

### 1. Interview the repository

Read before asking. Establish: the surfaces users touch (web, desktop, CLI, API), the documented dev command, ports, env, how data persists, seed data and login, existing test and browser tooling, what can be observed (screenshots, accessibility snapshot, console, network, logs, exit codes, stored state), and whether two instances can run side by side (support a port override when they can; record "single instance" as a gotcha when they cannot). Reuse a designated test URL. Ask the user only for what cannot be observed, such as credentials or which of several targets is the acceptance target.

If the checkout does not build or start, fix that within authorization or report it exactly before continuing.

### 2. Build the commands

Reuse existing scripts first; add only the missing ones, in the project's own script mechanism (`package.json` scripts, a `scripts/` CLI, a Makefile, PowerShell). The contract, names and output rules are in the reference: `up`, `doctor`, `seed`, `login`, `check <feature>`, `evidence <feature>`, `down`. Omit a command the app has no use for (for example `login` without authentication) and say so in the feature index. Prefer the driver the project already has; a new dev dependency for driving the app (for example `playwright-core` with an installed browser channel) is part of the kit and is reported. Bring the kit's own code under the project's lint and type checks. Output stays short; evidence goes to files under the Workspace `results/` through the kit's results-folder variable, and only paths are printed. In Claude Code, reuse a launch procedure already recorded by the built-in `/run-skill-generator` when it exists.

### 3. Seed the feature map

Start with the **top 3–5 features** users depend on. Write one entry per feature in the reference format, including what must fail, describing the behaviour the product intends today. These entries are proposed acceptance content: mark the index `draft` and list the questions about intended behaviour in the report until the user confirms them. A new product decision discovered here goes to `design`, not into the map.

If seed data cannot support a scenario, record it as a gotcha. If the app fails a scenario, that is a **defect**, not a gotcha: keep the check red, never weaken the scenario, leave product code alone, and report the defect with its evidence for `diagnose` or `implement`.

### 4. Prove the kit end to end

Run `up → doctor → seed → check <feature> → evidence <feature> → down` once, for real, on the selected target, for at least one feature (all seeded features when cheap). Confirm the evidence files survive `down`. A kit that has never run end to end is a draft; report it that way. If proven in a substitute environment, list the steps not yet proven on the real target.

### 5. Wire it in

Add a `### Verification` entry to the project's `## Agent skills` block in CLAUDE.md, creating a block with only this entry when none exists (the full `setup` interview is not needed): the command names and the feature-map location. When the repository also keeps the other host's instruction file (AGENTS.md), add the same entry there so both hosts find the kit. Commands and the feature map are project Harness and live in the product repository so the team and CI share them; evidence stays in the Workspace.

## Report

Commands added, reused or omitted, feature-map path and entries (draft until confirmed), the end-to-end run (commands, output summary, evidence paths), the actual target environment, defects found, questions about intended behaviour, and steps still unproven. Suggest a cadence for Maintain mode only if the user asks.
