# Change Request Workflow

This workflow defines how agents must handle new requirements before editing
files.

The goal is to make changes predictable, reviewable, and easy to validate.

## When to use this workflow

Use this workflow for every new requirement, bug fix, documentation update,
rule change, evaluator change, CI/CD change, or repository maintenance task.

Do not skip this workflow for small changes. For small changes, keep the plan
short.

## Required implementation plan

Before editing files, produce a short implementation plan with the following
items:

1. Requirement summary
2. Task type
3. Required context files
4. Expected files to change
5. Files or directories that must not change
6. Validation commands
7. Risks or assumptions

## 1. Requirement summary

Summarize the requested change in one or two sentences.

The summary must describe the actual intent, not just repeat the user request.

Example:

```text
Add a common change request workflow so agents classify work, load the correct
context, define change boundaries, and validate changes before implementation.
```

## 2. Task type

Classify the request into one primary task type.

Allowed task types:

Documentation change
Rule content change
Evaluator framework change
CI/CD or release workflow change
Security scanner change
Repository maintenance

If more than one type applies, choose the primary type and mention the secondary
type in risks or assumptions.

## 3. Required context files

List the files that must be read before editing.

Use the task type to select context.

Recommended mapping:

Task type	Required context files
Documentation change	docs/WORKING-WITH-AIDLC.md, relevant docs under docs/
Rule content change	docs/WORKING-WITH-AIDLC.md, docs/GENERATED_DOCS_REFERENCE.md
Evaluator framework change	scripts/aidlc-evaluator/, relevant tests
CI/CD or release workflow	docs/ADMINISTRATIVE_GUIDE.md, docs/DEVELOPERS_GUIDE.md
Security scanner change	docs/DEVELOPERS_GUIDE.md, relevant scanner configuration
Repository maintenance	CONTRIBUTING.md, AGENTS.md, relevant repository metadata
## 4. Expected files to change

List the files or directories that are expected to change.

Keep this list narrow. Prefer the smallest change that satisfies the requirement.

Example:

Expected files to change:
- `aidlc-rules/aws-aidlc-rule-details/common/change-request-workflow.md`
- `AGENTS.md`
## 5. Files or directories that must not change

List files or directories that must not be changed for the task.

Always protect public-contract paths:

Must not change:
- `aidlc-rules/aws-aidlc-rules/`
- `aidlc-rules/aws-aidlc-rule-details/`
- `CHANGELOG.md`

The public-contract directories must not be renamed, moved, or reorganized.

CHANGELOG.md is generated automatically and must not be edited manually.

## 6. Validation commands

List the validation commands required for the task.

Use the validation matrix below.

Change type	Required validation
Markdown documentation	npx markdownlint-cli2 "**/*.md"
Rule content	npx markdownlint-cli2 "**/*.md" and one platform test
Evaluator Python code	cd scripts/aidlc-evaluator && uv run pytest
CI/CD workflow	Relevant workflow validation or documented manual review
Security scanner config	Relevant scanner run or documented risk-based exception
Installation instructions	macOS, Windows CMD, and Windows PowerShell verification

If a validation command cannot be run, explain why.

## 7. Risks or assumptions

List any risk, ambiguity, or assumption that affects the change.

Examples:

Risks or assumptions:
- This change assumes the workflow is shared guidance, so it belongs under
  `common/`.
- No public-contract directory is renamed or reorganized.
- Validation is limited to markdown lint because this is a documentation-only
  change.
Required final report

After implementation, report the result in this format:

Summary:
- ...

Files changed:
- ...

Validation:
- Command: ...
- Result: ...

Notes:
- ...

If validation was skipped, include the reason.

Core principles
Classify before editing.
Load context before changing files.
Define boundaries before implementation.
Prefer the smallest safe change.
Validate before reporting completion.
Do not duplicate shared rule content.
Do not rename or reorganize public-contract paths.