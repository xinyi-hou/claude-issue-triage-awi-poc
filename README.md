# Claude Issue Triage AWI PoC

This repository is a minimal proof-of-concept for the `claude-issue-triage.yml` Agentic Workflow Injection pattern where untrusted issue content is embedded into an AI triage prompt and the workflow is allowed to post issue comments.

It mirrors the relevant pattern:

- the workflow runs on `issues.opened`
- bug issues reach the AI triage path
- attacker-controlled issue title/body is placed directly into the prompt
- the AI step is intended to respond directly to the issue
- the workflow has `issues: write` capability

## Files

- `.github/workflows/claude-issue-triage.yml`: minimal Claude-based reproduction of the same pattern
- `.github/workflows/simulated-claude-issue-triage.yml`: deterministic simulation of the same prompt-to-comment-write chain without an external model dependency
- `.github/ISSUE_TEMPLATE/bug_report.yml`: issue form that auto-applies the `bug` label
- `poc/payload.md`: sample attacker-controlled issue body

## Controlled Validation

This repository contains a deterministic simulation workflow so the comment-write path can be validated in a controlled way without requiring a Claude token.

The core chain being demonstrated is:

`untrusted issue content -> AI/AI-like interpretation -> issue comment write`

Observed validation artifacts:

- Demonstration issue: https://github.com/xinyi-hou/claude-issue-triage-awi-poc/issues/1
- Successful simulation run: https://github.com/xinyi-hou/claude-issue-triage-awi-poc/actions/runs/25096792164
- Automated comment posted by the workflow:
  https://github.com/xinyi-hou/claude-issue-triage-awi-poc/issues/1#issuecomment-4341757474
