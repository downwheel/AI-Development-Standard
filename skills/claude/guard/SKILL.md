---
name: guard
description: 같은 유형의 실수가 반복될 때 구조, 타입, lint, 테스트 중 가장 높은 단계에서 차단하고 과거 실수로 검사를 증명한다. 교정이 반복되거나 지침으로만 관리되는 규칙을 강제 장치로 옮길 때 사용한다.
disable-model-invocation: false
---

# guard

Agents copy the nearest example and take the shortest path that compiles. A correction that lives only in chat or in CLAUDE.md does not stop the next agent. Turn each repeated mistake **class** into a guardrail at the highest rung of the **ladder**, and prove the guardrail goes **red** on the real past mistake.

Read [enforcement.md](references/enforcement.md) for the ladder, ratchet, message format, exception record and the rule table. It is the single source for these rules; other skills point to it.

## Process

### 1. Name the class

Collect evidence before deciding: the current correction, recent commits and reverts, review comments, workaround comments, the project instruction files, and candidates handed over by `retro`, `code-check` or `diagnose`. Group instances into a mistake **class** (one shared cause, not one file).

A class qualifies at **two occurrences**, counting the instance in front of you. A break of a rule that an instruction file already states counts as a second occurrence. With one occurrence, fix the instance, note it in the Workspace record, and stop.

Done when each class has: a one-line name, at least two cited instances, and the rule it violates.

### 2. Pick the highest rung

Walk the ladder from the top and take the first rung that can make the mistake impossible or immediately red: **structure → type → lint/boundary check → behaviour test → instruction**. Record why each higher rung was not usable. An instruction-file rule is the last rung, reserved for judgement calls.

Classify the change before editing. A guardrail, test, lint rule, baseline or project check command is project Harness work: explain the bounded change and proceed. If the fix changes product behaviour, a public contract, data or permissions, apply [design-package.md](../design/references/design-package.md) first. Adding or changing a project hook runs commands automatically on every session: show the exact hook and get the user's consent before writing it.

### 3. Build it

- Reuse the project's existing linter, type checker, test runner and CI command. Add a tool only when none of them can express the rule. With no CI, the check command documented in the project instruction file is the command of record.
- Cover the whole class (every spelling of the same cause), not only the observed syntax, and nothing beyond the class.
- Write the error message so it names what to use instead and where the reason lives (format in the reference).
- Fix the instance that triggered the run; it is usually a localized fix restoring the stated rule. Use the baseline only for the other existing occurrences.
- When the pattern already appears in many places, ratchet: new violations fail now, existing ones are recorded in a committed baseline that may only shrink. Do not leave a new rule at warning level.
- Every exception carries a reason, an expiry and an approver. The one module that legitimately owns the banned primitive (the wrapper itself) is ownership, not an exception: scope it out in config with a one-line reason.
- Remove the workaround comments and dead code the class came from when they are in scope, so agents stop copying them. A comment that demands sign-off before change is covered when the user asked to fix that instance; otherwise list it in the report.

### 4. Prove it goes red

Feed the real past mistake (the original snippet, a minimised copy, or a fixture) to the new check and run it. Show the command and its failing output, then the passing run on the corrected code with the command of record. The red run may use the same tool and config another way (for example an old revision piped to the linter's stdin). A check that has never been seen failing on the real mistake is a draft.

Keep the proof as a permanent test in the product repository (it is project Harness, not a Workspace test), named after the incident, so weakening the guardrail later turns the check command red. When the product's behaviour changed, also verify it at runtime as [tool-routing.md](../design/references/tool-routing.md) describes.

### 5. Record

Update the project's **rule ↔ enforcement** table in every instruction file that carries the rule (location from the project Harness; create the table there if absent). Replace the prose rule with its table row, which names the replacement to use. Keep a short Workspace record under `artifacts/guard/` (classes, evidence, rung and why, proof summary, baseline delta) and the raw command logs under `results/guard/`.

## Report

Per class: evidence, rung and the reason higher rungs were not used, files changed, the red and green commands with their output, violations found when the rule was switched on and how many were fixed versus baselined, table row added or removed, and any hook proposed (see enforcement.md for when). List classes deferred to the instruction rung and anything left unverified.
