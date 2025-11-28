# Data Model: LLM Chat Interface for MCPWorks

**Branch**: `001-llm-chat-interface` | **Date**: 2025-11-27

## Overview

This document defines the data entities, relationships, and validation rules for the LLM Chat Interface feature. The model is designed to support browser-based persistence (IndexedDB) and API communication between frontend and backend.

---

## Entities

### Conversation

Represents a chat session between the user and the LLM.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | string (UUID) | Primary key, auto-generated | Unique identifier |
| `title` | string | Max 200 chars, nullable | User-facing conversation title |
| `createdAt` | datetime (ISO 8601) | Required, immutable | Creation timestamp |
| `updatedAt` | datetime (ISO 8601) | Required, auto-updated | Last modification timestamp |
| `messageCount` | integer | >= 0 | Cached count of messages |

**Validation Rules**:
- `id` must be a valid UUID v4
- `title` defaults to first user message truncated to 50 chars if not set
- `updatedAt` must be >= `createdAt`

**State Transitions**: None (conversations are created and deleted, no intermediate states)

---

### Message

Represents a single exchange in a conversation.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | string (UUID) | Primary key, auto-generated | Unique identifier |
| `conversationId` | string (UUID) | Foreign key → Conversation.id | Parent conversation |
| `role` | enum | "user" \| "assistant" | Message author role |
| `content` | string | Required, non-empty | Message text content |
| `timestamp` | datetime (ISO 8601) | Required, auto-set | Message creation time |
| `toolInvocations` | ToolInvocation[] | Optional array | Associated tool calls (assistant only) |
| `isStreaming` | boolean | Default false | True while response is generating |

**Validation Rules**:
- `content` cannot be empty or whitespace-only
- `toolInvocations` only valid when `role` is "assistant"
- Messages are immutable after `isStreaming` becomes false

**Relationships**:
- Conversation 1:N Message (cascade delete)

---

### ToolInvocation

Records an MCP tool call made by the assistant.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | string (UUID) | Primary key, auto-generated | Unique identifier |
| `messageId` | string (UUID) | Foreign key → Message.id | Parent message |
| `toolName` | string | Required, max 100 chars | MCP tool identifier |
| `input` | object (JSON) | Required | Tool input parameters |
| `output` | object (JSON) | Nullable | Tool execution result |
| `status` | enum | "pending" \| "approved" \| "executing" \| "success" \| "error" \| "cancelled" | Execution state |
| `error` | string | Nullable | Error message if status is "error" |
| `startedAt` | datetime (ISO 8601) | Nullable | Execution start time |
| `completedAt` | datetime (ISO 8601) | Nullable | Execution end time |

**Validation Rules**:
- `output` must be null when `status` is "pending", "approved", or "executing"
- `error` must be non-null when `status` is "error"
- `completedAt` must be >= `startedAt` when both are set

**State Transitions**:
```
pending → approved → executing → success
                  ↘           ↘ error
pending → cancelled
approved → cancelled
```

---

### MCPTool

Represents an available MCP tool (read-only, loaded from MCP server).

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `name` | string | Primary key, max 100 chars | Tool identifier |
| `description` | string | Required | Human-readable description |
| `inputSchema` | object (JSON Schema) | Required | Parameter schema |
| `serverName` | string | Required | Source MCP server name |

**Note**: This entity is not persisted; it's loaded dynamically from connected MCP servers.

---

### UserSettings

User preferences stored in browser.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | string | Singleton "settings" | Fixed identifier |
| `toolPermissionMode` | enum | "auto" \| "each" \| "by-type" | Tool approval behavior |
| `trustedTools` | string[] | Tool names | Auto-approved tools (by-type mode) |
| `theme` | enum | "light" \| "dark" \| "system" | UI theme preference |
| `updatedAt` | datetime (ISO 8601) | Auto-updated | Last settings change |

**Validation Rules**:
- `trustedTools` only applies when `toolPermissionMode` is "by-type"
- Tool names in `trustedTools` must match known MCPTool names

---

## Relationships Diagram

```
┌─────────────────┐
│  UserSettings   │ (singleton)
└─────────────────┘

┌─────────────────┐       1:N       ┌─────────────────┐
│  Conversation   │ ──────────────► │     Message     │
│                 │                 │                 │
│ - id            │                 │ - id            │
│ - title         │                 │ - conversationId│
│ - createdAt     │                 │ - role          │
│ - updatedAt     │                 │ - content       │
│ - messageCount  │                 │ - timestamp     │
└─────────────────┘                 │ - isStreaming   │
                                    └────────┬────────┘
                                             │ 1:N (assistant only)
                                             ▼
                                    ┌─────────────────┐
                                    │ ToolInvocation  │
                                    │                 │
                                    │ - id            │
                                    │ - messageId     │
                                    │ - toolName      │
                                    │ - input         │
                                    │ - output        │
                                    │ - status        │
                                    │ - error         │
                                    └─────────────────┘

┌─────────────────┐
│    MCPTool      │ (runtime, not persisted)
│                 │
│ - name          │
│ - description   │
│ - inputSchema   │
│ - serverName    │
└─────────────────┘
```

---

## IndexedDB Schema (Frontend)

```typescript
// Database: mcpworks-runner
// Version: 1

interface DBSchema {
  conversations: {
    key: string; // id
    value: Conversation;
    indexes: {
      'by-updated': Date; // updatedAt
    };
  };
  messages: {
    key: string; // id
    value: Message;
    indexes: {
      'by-conversation': string; // conversationId
      'by-timestamp': [string, Date]; // [conversationId, timestamp]
    };
  };
  settings: {
    key: string; // 'settings'
    value: UserSettings;
  };
}
```

---

## API Request/Response Types

### Chat Request (POST /api/chat)

```typescript
interface ChatRequest {
  conversationId: string;
  message: string;
  context?: Message[]; // Previous messages for context
}
```

### Chat Response (SSE Stream)

```typescript
// Event: token
interface TokenEvent {
  type: 'token';
  content: string;
}

// Event: tool_call
interface ToolCallEvent {
  type: 'tool_call';
  invocation: ToolInvocation;
}

// Event: tool_result
interface ToolResultEvent {
  type: 'tool_result';
  invocationId: string;
  output: object;
  status: 'success' | 'error';
  error?: string;
}

// Event: done
interface DoneEvent {
  type: 'done';
  messageId: string;
}

// Event: error
interface ErrorEvent {
  type: 'error';
  message: string;
  code: string;
}
```

---

## Data Volume Estimates

| Entity | Expected Volume | Size per Record | Total Storage |
|--------|-----------------|-----------------|---------------|
| Conversation | ~50-100 per user | ~500 bytes | ~50KB |
| Message | ~1000-5000 per user | ~2KB avg | ~10MB |
| ToolInvocation | ~100-500 per user | ~1KB | ~500KB |
| UserSettings | 1 (singleton) | ~200 bytes | ~200 bytes |

**Total Expected Storage**: ~10-15MB per active user

**IndexedDB Limit**: Typically 50% of available disk space (effectively unlimited for this use case)
