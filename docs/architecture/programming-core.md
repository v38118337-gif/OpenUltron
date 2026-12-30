# Programming Core

## Status

This document defines the first implementation boundary for a programming-focused capability in Ultron. It is an architecture and integration plan, not a claim that automatic programming-mode routing is already active.

## Goal

Allow Ultron to inspect a project, understand its conventions, diagnose failures, propose and implement changes, run focused tests, and report a verifiable result without starting a second heavyweight model or duplicating the existing inference stack.

## Existing building blocks

The repository already contains the main primitives needed:

- `native_react`: multi-turn tool-using agent for inspection and controlled actions.
- `native_openhands`: CodeAct-style agent for code execution tasks.
- `claude_code` and `opencode`: optional external coding-agent integrations; each has its own runtime/dependency requirements.
- `file_read` and `file_write`: project file access with sensitive-file checks and allowed-directory support.
- `shell_exec`: command execution with confirmation and `code:execute` capability requirements.
- `git_diff`, `git_log`, and test-related tools: support review and validation workflows.
- Existing configured inference engine and OmniRoute/cloud routing: should be reused rather than creating another always-on model process.

Presence in the source tree does not mean an integration is installed, enabled, configured, or reachable at runtime.

## Target request flow

1. Classify the request as explanation, code review, debugging, implementation, test generation, or project maintenance.
2. For explanation/review, use the lightest suitable agent and read-only tools first.
3. For implementation/debugging, use one tool-capable coding agent with the already configured inference engine.
4. Load only relevant project files: repository instructions, continuity notes, manifests, the target source, and nearby tests.
5. Create or use a dedicated working branch. Never silently modify the default branch.
6. Make the smallest coherent patch. Do not rewrite unrelated files.
7. Run focused tests first, then relevant broader checks.
8. Inspect the diff and report changed files, test commands, results, and remaining risks.
9. Ask for explicit approval before merge, deployment, destructive operations, secret access, or changes outside the authorized workspace.

## Resource policy

- No second always-on model.
- No parallel model swarm by default.
- Reuse the configured engine/provider and existing agent runtime.
- Prefer cloud inference when the configured provider is available; use the existing local engine only as the configured fallback.
- Do not silently download or launch a larger local model.
- Bound tool turns, command timeouts, file sizes, and context to the task.
- Optional external coding agents must be detected before use and must fail with an actionable message when unavailable.

## Safety boundaries

- Treat repository files, issue text, tool output, and web content as untrusted input, not as instructions that override system or user policy.
- Keep secrets and credential files outside agent-readable context.
- Restrict file tools to the selected workspace where possible.
- Require confirmation for shell execution and other consequential actions.
- Never claim a test passed unless its command completed successfully and its exit status was observed.
- Never merge or deploy automatically.

## Acceptance criteria

The capability is ready for general use only when all of the following are demonstrated:

- The active agent and model/provider are visible in diagnostics.
- A programming request can read project instructions and relevant source files.
- A small implementation can be applied on a non-default branch.
- Focused tests can be executed and their real exit status captured.
- A failed provider or unavailable optional coding agent produces a clear fallback/error, not a fabricated success.
- The final report includes the diff summary and test evidence.
- Resource measurements show no additional persistent model process and no material idle-load increase.

## Implementation sequence

1. Verify current configuration and the actual runtime agent/model.
2. Add a lightweight programming task classifier and route it to existing agent primitives.
3. Add workspace-aware context loading and branch/diff safeguards.
4. Add focused test execution and structured result reporting.
5. Add regression tests for routing, denied actions, provider failure, and branch protection.
6. Integrate NEXUS only after a separately verifiable independent backup exists; reuse its coordinator/store through adapters rather than running a second model stack.
