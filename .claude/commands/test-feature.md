---

description: Generate and execute tests for a Cashlio feature. Pass the spec name as argument, e.g. /test-feature 03-login-and-logout
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
--------------------------------------------------

Run the Cashlio testing pipeline for the feature specified in `$ARGUMENTS`.

If no argument is provided, stop immediately and say:

"Please provide a spec name. Usage: /test-feature <spec-name>"

If `.claude/specs/$ARGUMENTS.md` does not exist, stop immediately and say:

"Spec file not found at .claude/specs/$ARGUMENTS.md"

---

## Step 1 — Generate Tests

Invoke the **test-writer** subagent with the following context:

### Context

* Spec file:
  `.claude/specs/$ARGUMENTS.md`

* Project rules:
  `CLAUDE.md`

* Project structure:

  * `app/`
  * `components/`
  * `lib/`
  * `sql/`

### Instruction

Read:

* `CLAUDE.md`
* `.claude/specs/$ARGUMENTS.md`

Generate:

1. Executable test files
2. Supporting test-plan documentation

Tests must:

* Be derived from the specification
* Not be derived from implementation details
* Cover happy paths
* Cover validation failures
* Cover edge cases
* Cover regression scenarios
* Cover all Definition of Done items

Save executable tests using the project's testing structure.

Also create:

`.claude/tests/$ARGUMENTS-test-plan.md`

Wait for **test-writer** to fully complete before proceeding.

If test generation fails, stop immediately and report the reason.

---

## Step 2 — Execute Tests

Once **test-writer** has completed successfully, invoke the **test-runner** subagent with the following context:

### Context

* Feature:
  `$ARGUMENTS`

* Spec:
  `.claude/specs/$ARGUMENTS.md`

* Test Plan:
  `.claude/tests/$ARGUMENTS-test-plan.md`

### Instruction

1. Locate the generated test files.
2. Execute only the tests relevant to this feature.
3. Do not run the entire test suite unless required.
4. Analyze all failures.
5. Produce a structured execution report.

Wait for **test-runner** to complete before proceeding.

---

## Handoff Rules

* Do NOT start Step 2 until Step 1 completes successfully.
* Do NOT modify application code.
* Do NOT modify database schema.
* Do NOT generate new tests during Step 2.
* Do NOT perform security review.
* Do NOT perform architecture review.
* Do NOT attempt to automatically fix failing tests.

---

## Final Output

After both subagents complete, produce a combined report:

# Testing Pipeline Report — $ARGUMENTS

## Step 1 — Test Generation

* Test files created
* Number of tests generated
* Test plan created:
  `.claude/tests/$ARGUMENTS-test-plan.md`

## Step 2 — Test Execution

Include the complete test-runner report:

* Tests executed
* Pass/fail summary
* Failure analysis
* Warnings
* Execution verdict

## Final Verdict

One of:

✅ Ready for quality review

❌ Tests failing — fixes required

⚠ Test generation completed but execution failed

## ⚠ Test generation failed
