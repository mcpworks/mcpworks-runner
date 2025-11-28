<!--
SYNC IMPACT REPORT
==================
Version change: 0.0.0 → 1.0.0 (Initial release)
Modified principles: N/A (initial creation)
Added sections:
  - I. MCP Integration First
  - II. Test-Driven Development (NON-NEGOTIABLE)
  - III. Local-First Execution
  - Development Workflow
  - Quality Gates
  - Governance
Removed sections: N/A
Templates requiring updates:
  - .specify/templates/plan-template.md ✅ (Constitution Check section already exists)
  - .specify/templates/spec-template.md ✅ (Compatible with TDD principle)
  - .specify/templates/tasks-template.md ✅ (Test-first structure already present)
Follow-up TODOs: None
-->

# MCPWorks Runner Constitution

## Core Principles

### I. MCP Integration First

All features MUST prioritize seamless integration with MCPWorks MCP services. The Runner
exists to provide an accessible interface to MCP tools before users configure them in
Claude Code, Codex, or GitHub Copilot.

**Non-Negotiable Rules:**
- Every user-facing feature MUST connect to at least one MCP service capability
- Tool-calling MUST follow MCP protocol standards exactly
- Integration contracts MUST be defined before implementation begins
- Breaking changes to MCP communication require explicit migration paths

**Rationale:** MCPWorks Runner is a demonstration and onboarding tool for MCPWorks services.
Integration quality directly determines user trust and conversion to the full MCPWorks platform.

### II. Test-Driven Development (NON-NEGOTIABLE)

TDD is mandatory for all code changes. No exceptions. Tests written first, approved,
then made to pass through implementation.

**Non-Negotiable Rules:**
- Tests MUST be written before implementation code
- Tests MUST fail before implementation (Red phase verified)
- Implementation MUST make tests pass without modification (Green phase)
- Refactoring MUST NOT change test behavior (Refactor phase)
- Pull requests without passing tests MUST be rejected

**Red-Green-Refactor Cycle:**
1. Write a failing test that defines expected behavior
2. Write minimal code to make the test pass
3. Refactor while keeping tests green
4. Repeat

**Rationale:** MCPWorks Runner demonstrates professional development practices. TDD ensures
reliability for users evaluating MCPWorks services and prevents regressions in the
integration layer.

### III. Local-First Execution

The Runner MUST operate entirely on local hardware without cloud dependencies for
core functionality. This aligns with the Apache 2.0 "no strings attached" promise.

**Non-Negotiable Rules:**
- Core LLM orchestration MUST run locally via Ollama (Qwen2.5-7B-Instruct or Qwen3:8B)
- User data MUST NOT leave the local machine unless explicitly connecting to MCPWorks services
- The application MUST function with MCP services offline (graceful degradation)
- Resource usage MUST stay within RTX 3090 (24GB VRAM) constraints

**Rationale:** Users evaluating MCPWorks need to trust the platform. Local execution
demonstrates respect for privacy and proves the "true Apache 2.0" licensing claim.

## Development Workflow

### Branch Strategy

- `main`: Production-ready code only
- `feature/<name>`: New capabilities aligned with principles
- `fix/<name>`: Bug fixes with regression tests
- `integration/<mcp-service>`: New MCP service integrations

### Code Review Requirements

All changes MUST be reviewed against:
1. MCP Integration First: Does this enhance or maintain MCP compatibility?
2. TDD Compliance: Are tests present and were they written first?
3. Local-First: Does this introduce cloud dependencies?

## Quality Gates

### Pre-Merge Checklist

- [ ] Tests written before implementation (TDD compliance)
- [ ] All tests passing
- [ ] MCP protocol compliance verified
- [ ] Local execution verified (no new cloud dependencies)
- [ ] Resource usage within RTX 3090 constraints
- [ ] No breaking changes to existing integrations (or migration documented)

### Integration Testing

Focus areas requiring integration tests:
- MCP tool-calling sequences
- Ollama model interactions
- User conversation flows
- Error handling and graceful degradation

## Governance

This Constitution supersedes all other development practices and guidelines. Amendments
require:

1. Written proposal documenting the change and rationale
2. Review period of at least 48 hours
3. Approval from project maintainers
4. Migration plan for any breaking changes
5. Version increment following semantic versioning:
   - MAJOR: Principle removal or redefinition
   - MINOR: New principle or section added
   - PATCH: Clarifications or non-semantic changes

All pull requests and code reviews MUST verify compliance with these principles.
Complexity MUST be justified against Constitution principles.

**Version**: 1.0.0 | **Ratified**: 2025-11-27 | **Last Amended**: 2025-11-27
