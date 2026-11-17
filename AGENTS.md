# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Purpose
- Workshop template for learning how to use the **🧭 Spec-Driven Development (`sdd`)** custom mode and the SDD skills (from `review_and_sdd_custom_ibm_bob_configuration_template`) to generate a simple application.
- The seed prompt `initial-prompts/01-initial-prompt-for-sdd.md` is deliberately detailed. Do **not** ask clarification questions for it; record open points as assumptions in the specs and generate the specs and the application directly.

## Current state
- The template contains no application code, so there are no build, lint, or test commands yet. Do not assume a stack.
- The seed prompt generates the app into `helloworldapp/` (`specs/`, `code/`, `tests/`, `automations/`). The commands to build, run, and test it are documented in the generated `helloworldapp/README.md` and `helloworldapp/specs/quickstart.md`.
- `helloworldapp/` and `task-history/` are git-ignored. Only `task-history/README.md` is tracked.
- `initial-prompts/` is listed in `.bobignore`. The user pastes the seed prompt into the chat.

## Configuration
- **No MCP server is used.** `.bob/mcp.json` is intentionally empty. The `sdd` mode's priority step "use MCP tools" does not apply here.
- `.bob/settings.json` registers the `Stop` hook `node .bob/hooks/export-task-history.mjs`. It exports each task to `task-history/` and needs `node` and `python3`.
- Skills are in `.bob/skills/`: `sdd-sdlc-discovery-gap-analysis`, `sdd-requirements-management`, `sdd-requirements-traceability`, `sdd-mermaid-diagram-readability`, `sdd-twelve-factor-compliance`, and `ai-regulatory-compliance`.

## Human oversight
- A human reviews and accepts all AI-generated specs, code, and tests in the workshop. The task exports in `task-history/` are the audit trail for this.
- Task exports can contain complete conversations. Never commit them, and never quote them in generated documents.
