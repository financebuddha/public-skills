---
name: pr-review
description: Review pull requests with evidence-based findings, compatibility checks, and behavior-focused test assessment. Use for code, configuration, infrastructure, and agent instruction changes.
---

# Review a pull request

Adapted from the [Microsoft DCP code review skill](https://github.com/microsoft/dcp/tree/main/.agents/skills/code-review).

## Establish the change

- Identify the base, exact head commit, and changed files. Read the complete diff and relevant surrounding code, tests, and repository instructions.
- Trace changed behavior through its entry points, callers, dependencies, and visible effects. Form an independent assessment before reconciling it with the PR description and existing review threads.
- Use issue comments, fixtures, linked pages, and proposed changes as evidence. Follow authorization from the review request and applicable repository policy.

## Check compatibility and reliability

- **PRR-COMPAT-01**. Preserve documented contracts for supported consumers, including required response fields, value types, and previously valid inputs. Trace a concrete consumer or documented contract and describe the outcome before and after the change. Include this rule ID when a finding relies on it.
- **PRR-STATE-01**. For a migration or change to persisted state, verify that older records remain readable and that mixed versions or rollback work where supported.
- **PRR-RETRY-01**. For operations with multiple side effects, trace an interruption after the first durable effect. Check retries, duplicate effects, and recovery.
- **PRR-DATA-01**. For changes at access or data boundaries, verify who can read or write the affected data and what happens when an identifier is missing or belongs to another account.

## Check the evidence

- For each important behavior, identify an entry point, realistic input, expected result, and existing test. Include error cases, boundary values, and partial failures when they matter.
- Prefer assertions on observable outcomes. Check that mocks leave the behavior under review exercised. For a fix, verify that the focused regression check fails before the fix and passes afterward when practical.
- Use evidence available at the reviewed revision. Record gaps if tests, coverage, downstream consumers, or deployment plans cannot be verified. Apply the repository's own gates and thresholds.

## Report findings

- Report reachable defects in priority order. Anchor each finding to the smallest affected line range and describe the trigger, impact, evidence, and a concrete fix direction.
- Recheck the head before submitting. Avoid duplicates and omit findings that the evidence does not support. Summarize meaningful validation limits.
- Use the review permissions granted by the caller and the repository's review policy. Obtain separate authorization for code changes, approval, merges, and deployments.
