# Research: LLM Chat Interface for MCPWorks

**Branch**: `001-llm-chat-interface` | **Date**: 2025-11-27

## Overview

This document captures technology decisions and research findings for the LLM Chat Interface feature.

---

## Decision 1: Frontend Framework

**Decision**: Next.js 15 with React 19 and TypeScript

**Rationale**:
- React has the largest ecosystem (39.5% developer usage in 2024 Stack Overflow survey)
- Vercel AI SDK provides mature streaming abstractions specifically designed for LLM applications
- Next.js App Router offers built-in SSR/streaming support
- TypeScript provides type safety across frontend/backend boundaries
- MIT license is Apache 2.0 compatible

**Alternatives Considered**:

| Alternative | Why Rejected |
|-------------|--------------|
| Svelte/SvelteKit | Smaller ecosystem, fewer LLM-specific libraries |
| Vue 3 | Less mature streaming support for LLM use cases |
| Plain React (Vite) | Missing SSR capabilities, more manual setup |
| Fork Open WebUI | BSD license (not Apache 2.0), heavy dependency footprint |

---

## Decision 2: Backend Framework

**Decision**: FastAPI (Python 3.11+)

**Rationale**:
- Official MCP SDK is Python-first with the most mature implementation
- Native async support for concurrent Ollama/MCP requests
- StreamingResponse built-in for SSE
- Aligns with MCPWorks ecosystem (other MCP servers are Python)
- MIT license is Apache 2.0 compatible

**Alternatives Considered**:

| Alternative | Why Rejected |
|-------------|--------------|
| Node.js/Fastify | MCP SDK less mature in Node.js |
| Go/Gin | No official MCP SDK |
| Rust/Axum | Development speed priority over performance |

---

## Decision 3: Streaming Protocol

**Decision**: Server-Sent Events (SSE)

**Rationale**:
- One-way communication (server → client) is sufficient for chat streaming
- Simpler than WebSocket (no handshake, auto-reconnect built-in)
- Works with standard HTTP infrastructure (proxies, load balancers)
- Native browser EventSource API (zero dependencies client-side)
- Ollama API uses SSE natively

**Alternatives Considered**:

| Alternative | Why Rejected |
|-------------|--------------|
| WebSocket | Overkill for one-way streaming; more complex |
| Long Polling | Higher latency, more resource-intensive |
| gRPC-Web | Requires additional tooling, browser compatibility issues |

---

## Decision 4: Conversation Storage

**Decision**: Browser IndexedDB

**Rationale**:
- Clarification decision from spec: "Browser storage only (localStorage/IndexedDB)"
- IndexedDB handles larger data than localStorage (conversations can be large)
- Async API prevents UI blocking on storage operations
- No server-side persistence required (local-first principle)
- Works offline completely

**Alternatives Considered**:

| Alternative | Why Rejected |
|-------------|--------------|
| localStorage | 5MB limit too restrictive for conversation history |
| Server-side SQLite | Violates local-first principle; adds complexity |
| Server-side PostgreSQL | Overkill for single-user local app |

---

## Decision 5: MCP Integration Approach

**Decision**: Python MCP SDK with FastAPI wrapper

**Rationale**:
- Official SDK ensures protocol compliance (Constitution: "follow MCP protocol standards exactly")
- Handles stdio transport for local MCP servers
- Handles HTTP transport for remote MCPWorks services
- Provides tool schema discovery and invocation APIs

**Implementation Pattern**:
```
Browser → FastAPI → MCP SDK → MCP Server (stdio/HTTP)
                  ↘ Ollama API (HTTP)
```

---

## Decision 6: Tool Permission System

**Decision**: Three-mode permission system (Auto, Each, By-Type)

**Rationale**:
- Clarification decision from spec: "Configurable per-user setting with permission modes similar to Claude Code"
- Provides flexibility for different user trust levels
- Auto-approve mode for demo/evaluation scenarios
- Approve-each mode for cautious users
- By-type mode balances security and convenience

**Modes**:
| Mode | Behavior |
|------|----------|
| Auto-approve | All tool calls execute immediately |
| Approve each | User confirms every tool call before execution |
| Approve by type | User sets trust level per tool type; trusted tools auto-execute |

---

## Decision 7: LLM Model Configuration

**Decision**: Qwen2.5-7B-Instruct with Q4_K_M quantization via Ollama

**Rationale**:
- Spec requirement: "Qwen2.5-7B-Instruct or Qwen3:8B with Q4_K_M quantization"
- Q4_K_M uses ~4-5GB VRAM (well within 24GB RTX 3090 constraint)
- Strong tool-calling performance for instruction-following
- Apache 2.0 license (no restrictions)
- 60-80 tokens/second inference on RTX 3090

**Ollama Configuration**:
```
Model: qwen2.5:7b-instruct-q4_k_m
Context: 32K tokens (with KV-cache quantization)
Temperature: 0.7 (default)
```

---

## Decision 8: Testing Strategy

**Decision**: Vitest (frontend) + pytest (backend)

**Rationale**:
- Constitution requires TDD with test-first development
- Vitest: Fast, Vite-native, excellent React Testing Library integration
- pytest: Standard Python testing, good async support, fixtures
- Both support mocking for external services (Ollama, MCP)

**Test Layers**:
| Layer | Tool | Focus |
|-------|------|-------|
| Frontend Unit | Vitest | Components, hooks, utilities |
| Frontend Integration | Vitest + MSW | API interactions |
| Backend Unit | pytest | Services, models |
| Backend Contract | pytest + httpx | API contracts |
| Backend Integration | pytest | Ollama/MCP integration |

---

## Key Dependencies

### Frontend (package.json)

```json
{
  "dependencies": {
    "next": "^15.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "@ai-sdk/react": "^0.0.x",
    "idb": "^8.0.0",
    "zustand": "^4.4.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "vitest": "^1.0.0",
    "@testing-library/react": "^14.0.0",
    "tailwindcss": "^3.3.0"
  }
}
```

### Backend (requirements.txt)

```
fastapi==0.109.0
uvicorn[standard]==0.27.0
httpx==0.26.0
pydantic==2.6.0
mcp==0.1.0
python-dotenv==1.0.0
pytest==8.0.0
pytest-asyncio==0.23.0
```

---

## Performance Expectations

| Metric | Target | Basis |
|--------|--------|-------|
| Message submission latency | <5s | Network + API overhead |
| Token streaming delay | <100ms | SSE + Ollama overhead |
| Conversation load time | <3s | IndexedDB read performance |
| New conversation start | <2s | State reset + UI render |
| Session stability | 2+ hours | Memory management |
| VRAM usage | <6GB | Q4_K_M quantization |

---

## Risk Assessment

| Risk | Mitigation |
|------|------------|
| Ollama API changes | Pin Ollama version; contract tests |
| MCP SDK breaking changes | Pin version; integration tests |
| Browser storage limits | Monitor usage; implement cleanup |
| VRAM exhaustion | Context window limits; user warnings |
| Tool execution timeouts | Configurable timeouts; cancel support |
