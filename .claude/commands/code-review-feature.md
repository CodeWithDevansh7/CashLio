---

description: Runs parallel security and quality review for a specific Cashlio feature. Pass the spec name as argument e.g. /code-review-feature 03-login-and-logout
allowed-tools: Read, Glob, Grep, Bash(git diff), Bash(git diff --staged)
------------------------------------------------------------------------

Run the full code review pipeline for the feature specified in `$ARGUMENTS`.

If no argument is provided, stop immediately and say:

"Please provide a spec name. Usage: /code-review-feature <spec-name>"

If `.claude/specs/$ARGUMENTS.md` does not exist, stop immediately and say:

"Spec file not found at .claude/specs/$ARGUMENTS.md"

---

## Pre-flight Check

Before invoking any subagents:

1. Run:

```bash
git diff
```

2. Run:

```bash
git diff --staged
```

3. Combine both outputs into a single diff.

If both diffs are empty, stop immediately and say:

"No changes detected. Implement the feature before running code review."

---

## Step 1 — Parallel Review

Invoke both subagents simultaneously using the same diff and feature context.

### security-reviewer

Provide:

* Combined diff
* `CLAUDE.md`
* `.claude/specs/$ARGUMENTS.md`
* Corresponding implementation plan from `.claude/plans/`

Instruction:

Review only the changed code for:

* Authentication
* Authorization
* SQL injection
* Input validation
* Secrets management
* Sensitive data exposure
* Cookie and session security
* Server/client boundary security

Do not comment on:

* Architecture
* Maintainability
* Code organization
* TypeScript quality
* Reusability

---

### quality-reviewer

Provide:

* Combined diff
* `CLAUDE.md`
* `.claude/specs/$ARGUMENTS.md`
* Corresponding implementation plan from `.claude/plans/`

Instruction:

Review only the changed code for:

* Specification compliance
* Architecture
* Maintainability
* TypeScript quality
* Next.js conventions
* Reuse and duplication
* CLAUDE.md compliance

Do not comment on:

* Authentication security
* Authorization
* Cookies
* Sessions
* Secrets
* SQL injection
* XSS
* CSRF

---

Both reviewers must run in parallel.

Do not wait for one review to finish before starting the other.

---

## Step 2 — Unified Report

Once both reviewers complete:

1. Collect findings from both reviews.
2. De-duplicate overlapping findings.
3. Merge related findings when appropriate.
4. Produce a unified review report.

Structure:

# Code Review Report — $ARGUMENTS

## Security Findings

[security-reviewer output]

## Quality Findings

[quality-reviewer output]

## Combined Action Plan

Ordered checklist of recommended changes:

1. Critical security findings
2. High-risk security findings
3. Missing specification requirements
4. Architectural concerns
5. Maintainability improvements
6. Low-priority improvements

## Overall Verdict

One of:

✅ APPROVED — ready to commit

⚠ APPROVED WITH SUGGESTIONS — safe to continue, improvements recommended

❌ CHANGES REQUESTED — address findings before proceeding

---

## Step 3 — Ask For Approval

After presenting the report, ask:

"Do you want me to implement the recommended changes?"

Wait for explicit user approval before modifying any files.

Do not make changes automatically.

---

## Rules

* Do NOT modify files before approval.
* Do NOT skip the pre-flight diff check.
* Do NOT proceed if the spec file is missing.
* Do NOT proceed if both diffs are empty.
* Do NOT start one reviewer after the other; both must run in parallel.
* Do NOT present a partial review as complete.
* If either reviewer fails, report the failure and stop.
* Review only changed code, not the entire repository.

---
