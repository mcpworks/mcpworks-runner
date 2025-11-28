# Implementation Plan: LLM Chat Interface for MCPWorks

**Branch**: `001-llm-chat-interface` | **Date**: 2025-11-27 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-llm-chat-interface/spec.md`

## Summary

Build a web-based LLM chat interface that allows users to interact with MCPWorks MCP services through a local Qwen2.5-7B-Instruct model via Ollama. The interface provides real-time streaming responses, MCP tool discovery and invocation with configurable permission modes, and conversation management with browser-based persistence.

**Technical Approach**: Web application with React/Next.js frontend and FastAPI backend, using SSE for streaming and the Python MCP SDK for tool integration.

## Technical Context

**Language/Version**: TypeScript 5.x (frontend), Python 3.11+ (backend)
**Primary Dependencies**: Next.js 15, React 19, FastAPI, MCP SDK (Python), httpx
**Storage**: Browser IndexedDB (conversations), in-memory (backend state)
**Testing**: Vitest (frontend), pytest (backend)
**Target Platform**: Linux/macOS/Windows localhost (browser-based)
**Project Type**: Web application (frontend + backend)
**Performance Goals**: <5s message submission latency, <100ms token streaming delay, 2+ hour stable sessions
**Constraints**: 24GB VRAM limit (RTX 3090), localhost-only, Apache 2.0 compatible dependencies
**Scale/Scope**: Single-user local application, ~10 screens, <50K LOC

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. MCP Integration First

| Rule | Status | Evidence |
|------|--------|----------|
| Every user-facing feature MUST connect to at least one MCP service capability | ✅ PASS | US2 (MCP Tool Discovery) is P2 priority; chat interface demonstrates MCP tools |
| Tool-calling MUST follow MCP protocol standards exactly | ✅ PASS | Using official Python MCP SDK for tool invocation |
| Integration contracts MUST be defined before implementation begins | ✅ PASS | contracts/ directory created in Phase 1 |
| Breaking changes to MCP communication require explicit migration paths | ✅ PASS | N/A for initial implementation |

### II. Test-Driven Development (NON-NEGOTIABLE)

| Rule | Status | Evidence |
|------|--------|----------|
| Tests MUST be written before implementation code | ✅ ENFORCED | Task structure requires test tasks before implementation |
| Tests MUST fail before implementation (Red phase verified) | ✅ ENFORCED | TDD workflow in tasks.md |
| Implementation MUST make tests pass without modification (Green phase) | ✅ ENFORCED | TDD workflow in tasks.md |
| Pull requests without passing tests MUST be rejected | ✅ ENFORCED | Quality gate in constitution |

### III. Local-First Execution

| Rule | Status | Evidence |
|------|--------|----------|
| Core LLM orchestration MUST run locally via Ollama | ✅ PASS | Ollama at localhost:11434 with Qwen2.5-7B-Instruct |
| User data MUST NOT leave the local machine unless explicitly connecting to MCPWorks services | ✅ PASS | IndexedDB browser storage; MCP calls are opt-in |
| Application MUST function with MCP services offline (graceful degradation) | ✅ PASS | Edge case defined: basic chat continues without MCP |
| Resource usage MUST stay within RTX 3090 (24GB VRAM) constraints | ✅ PASS | Q4_K_M quantization uses ~4-5GB VRAM |

**Constitution Check Result**: ✅ ALL GATES PASS

## Project Structure

### Documentation (this feature)

```text
specs/001-llm-chat-interface/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   ├── api.yaml         # OpenAPI spec for backend
│   └── mcp-tools.md     # MCP tool contract documentation
├── checklists/          # Quality checklists
│   └── requirements.md  # Spec quality checklist
└── tasks.md             # Phase 2 output (/speckit.tasks command)
```

### Source Code (repository root)

```text
backend/
├── src/
│   ├── main.py              # FastAPI application entry
│   ├── models/
│   │   ├── conversation.py  # Conversation/Message models
│   │   └── tool.py          # MCP tool models
│   ├── services/
│   │   ├── ollama.py        # Ollama client with streaming
│   │   ├── mcp_client.py    # MCP SDK wrapper
│   │   └── chat.py          # Chat orchestration service
│   └── api/
│       ├── routes.py        # API route definitions
│       └── streaming.py     # SSE streaming utilities
├── tests/
│   ├── contract/            # API contract tests
│   ├── integration/         # Ollama/MCP integration tests
│   └── unit/                # Unit tests
├── requirements.txt
└── pyproject.toml

frontend/
├── src/
│   ├── app/                 # Next.js app router
│   │   ├── page.tsx         # Main chat page
│   │   ├── layout.tsx       # Root layout
│   │   └── api/             # API routes (proxy if needed)
│   ├── components/
│   │   ├── chat/
│   │   │   ├── ChatWindow.tsx
│   │   │   ├── MessageList.tsx
│   │   │   ├── MessageInput.tsx
│   │   │   └── ToolResult.tsx
│   │   ├── sidebar/
│   │   │   ├── ConversationList.tsx
│   │   │   └── SettingsPanel.tsx
│   │   └── ui/              # Shared UI components
│   ├── hooks/
│   │   ├── useChat.ts       # Chat state management
│   │   ├── useConversations.ts
│   │   └── useSettings.ts
│   ├── services/
│   │   ├── api.ts           # Backend API client
│   │   └── storage.ts       # IndexedDB wrapper
│   └── types/
│       └── index.ts         # TypeScript definitions
├── tests/
│   ├── components/          # Component tests
│   └── hooks/               # Hook tests
├── package.json
├── tsconfig.json
└── tailwind.config.ts
```

**Structure Decision**: Web application structure selected because the feature requires a browser-based frontend (FR-001) with a backend proxy layer for Ollama and MCP communication. Frontend and backend are co-located in the same repository but deployed as separate processes.

## Complexity Tracking

> No constitution violations requiring justification.

| Aspect | Decision | Rationale |
|--------|----------|-----------|
| Two-process architecture | Frontend + Backend | Required: Browser cannot directly call Ollama (CORS) or MCP servers (stdio) |
| IndexedDB over localStorage | IndexedDB | Handles larger conversation histories; async API better for performance |
| FastAPI over Node.js | Python backend | MCP SDK is more mature in Python; aligns with MCPWorks ecosystem |
