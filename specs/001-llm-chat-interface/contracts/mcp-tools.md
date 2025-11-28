# MCP Tool Contract Documentation

**Branch**: `001-llm-chat-interface` | **Date**: 2025-11-27

## Overview

This document defines the contract for MCP tool integration in the LLM Chat Interface. The Runner acts as an MCP client, connecting to MCPWorks MCP servers to provide tool capabilities to the LLM.

---

## MCP Protocol Compliance

The Runner MUST follow the MCP protocol specification exactly (Constitution: "Tool-calling MUST follow MCP protocol standards exactly").

### Supported Transports

| Transport | Use Case | Configuration |
|-----------|----------|---------------|
| stdio | Local MCP servers | Command path + args |
| HTTP/SSE | MCPWorks hosted services | Base URL + API key |

### Protocol Version

- MCP Protocol Version: 2024-11-05 (or latest stable)
- SDK: Official Python MCP SDK

---

## Tool Discovery Contract

### Request: List Tools

The backend requests available tools from connected MCP servers.

**MCP Method**: `tools/list`

**Response Schema**:
```json
{
  "tools": [
    {
      "name": "verify_math",
      "description": "Verify mathematical problems and calculations",
      "inputSchema": {
        "type": "object",
        "properties": {
          "problem": {
            "type": "string",
            "description": "The mathematical problem to verify"
          },
          "show_work": {
            "type": "boolean",
            "default": true
          }
        },
        "required": ["problem"]
      }
    }
  ]
}
```

### Aggregation Rules

When multiple MCP servers are connected:
1. Tools are aggregated from all servers
2. Tool names are prefixed with server name if duplicates exist: `serverName.toolName`
3. Server metadata is preserved in the `serverName` field

---

## Tool Invocation Contract

### Request: Call Tool

**MCP Method**: `tools/call`

**Request Schema**:
```json
{
  "name": "verify_math",
  "arguments": {
    "problem": "What is 2 + 2?",
    "show_work": true
  }
}
```

### Response Schema

**Success**:
```json
{
  "content": [
    {
      "type": "text",
      "text": "The answer is 4.\n\nWork shown:\n2 + 2 = 4"
    }
  ],
  "isError": false
}
```

**Error**:
```json
{
  "content": [
    {
      "type": "text",
      "text": "Error: Invalid mathematical expression"
    }
  ],
  "isError": true
}
```

---

## Permission Mode Integration

The tool invocation flow varies based on the user's configured permission mode.

### Auto-Approve Mode

```
LLM decides to call tool
    ↓
Backend receives tool call request
    ↓
Backend invokes MCP tool immediately
    ↓
Result streamed to frontend
```

### Approve-Each Mode

```
LLM decides to call tool
    ↓
Backend sends tool_call event (status: pending)
    ↓
Frontend displays approval dialog
    ↓
User approves/rejects
    ↓
If approved: Backend invokes MCP tool
If rejected: Backend sends cancelled status
    ↓
Result streamed to frontend
```

### Approve-By-Type Mode

```
LLM decides to call tool
    ↓
Backend checks if tool is in trustedTools list
    ↓
If trusted: Invoke immediately (auto-approve flow)
If not trusted: Request approval (approve-each flow)
```

---

## Error Handling Contract

### MCP Server Unavailable

When an MCP server cannot be reached:

1. Backend marks affected tools as unavailable
2. If LLM attempts to call unavailable tool:
   - Return error event with code `MCP_UNAVAILABLE`
   - Include server name in error details
3. Frontend displays graceful degradation message

**Error Response**:
```json
{
  "type": "error",
  "code": "MCP_UNAVAILABLE",
  "message": "MCP server 'mcpworks-math' is not available",
  "details": {
    "serverName": "mcpworks-math",
    "toolName": "verify_math"
  }
}
```

### Tool Execution Timeout

Default timeout: 30 seconds (configurable)

**Timeout Response**:
```json
{
  "type": "tool_result",
  "invocationId": "uuid",
  "status": "error",
  "error": "Tool execution timed out after 30 seconds"
}
```

### Invalid Tool Parameters

When LLM provides invalid parameters:

1. Validate against tool's `inputSchema`
2. Return validation error before invocation
3. LLM can retry with corrected parameters

**Validation Error Response**:
```json
{
  "type": "tool_result",
  "invocationId": "uuid",
  "status": "error",
  "error": "Invalid parameters: 'problem' is required"
}
```

---

## Expected MCPWorks Tools

The Runner is designed to work with MCPWorks MCP services:

### mcpworks-math

| Tool | Description | Example Input |
|------|-------------|---------------|
| `verify_math` | Verify mathematical problems | `{"problem": "2+2=4"}` |
| `get_math_help` | Get mathematical guidance | `{"question": "How to solve quadratics?"}` |

### mcpworks-text (Future)

| Tool | Description | Example Input |
|------|-------------|---------------|
| `analyze_seo` | SEO analysis | `{"content": "..."}` |
| `check_readability` | Readability scoring | `{"text": "..."}` |
| `extract_entities` | Entity extraction | `{"text": "..."}` |

---

## Configuration Schema

MCP server connections are configured via environment or config file:

```yaml
# mcp-servers.yaml
servers:
  - name: mcpworks-math
    transport: stdio
    command: python
    args: ["-m", "mcpworks_math"]

  - name: mcpworks-proxy
    transport: http
    url: https://gateway.mcpworks.io
    apiKey: ${MCPWORKS_API_KEY}
```

---

## Testing Contract

### Contract Test Requirements

For each MCP tool integration:

1. **Discovery Test**: Verify tool appears in `/api/tools` response
2. **Schema Test**: Verify `inputSchema` matches expected format
3. **Invocation Test**: Verify successful tool call with valid params
4. **Error Test**: Verify error handling for invalid params
5. **Timeout Test**: Verify timeout behavior

### Mock MCP Server

For testing without real MCP servers:

```python
# tests/mocks/mcp_server.py
class MockMCPServer:
    def list_tools(self):
        return [
            {
                "name": "test_tool",
                "description": "Test tool",
                "inputSchema": {...}
            }
        ]

    def call_tool(self, name, arguments):
        if name == "test_tool":
            return {"content": [{"type": "text", "text": "success"}]}
        raise ToolNotFoundError(name)
```
