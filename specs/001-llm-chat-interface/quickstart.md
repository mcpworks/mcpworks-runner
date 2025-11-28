# Quickstart: MCPWorks Runner

**Branch**: `001-llm-chat-interface` | **Date**: 2025-11-27

Get the MCPWorks Runner chat interface running locally in under 5 minutes.

---

## Prerequisites

Before starting, ensure you have:

- [ ] **Node.js 20+** installed (`node --version`)
- [ ] **Python 3.11+** installed (`python3 --version`)
- [ ] **Ollama** installed and running (`ollama --version`)
- [ ] **RTX 3090** or equivalent GPU with 24GB VRAM (for local LLM inference)

---

## Step 1: Install Ollama Model

Pull the Qwen2.5-7B-Instruct model with Q4_K_M quantization:

```bash
ollama pull qwen2.5:7b-instruct-q4_k_m
```

Verify the model is available:

```bash
ollama list
# Should show: qwen2.5:7b-instruct-q4_k_m
```

---

## Step 2: Clone and Setup

```bash
# Clone the repository
git clone https://github.com/mcpworks/mcpworks-runner.git
cd mcpworks-runner

# Install backend dependencies
cd backend
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Install frontend dependencies
cd ../frontend
npm install
```

---

## Step 3: Configure MCP Servers (Optional)

To use MCPWorks MCP tools, create a configuration file:

```bash
# backend/.env
MCPWORKS_API_KEY=your_api_key_here  # Get from mcpworks.io
```

For local MCP servers (e.g., mcpworks-math):

```bash
# Install mcpworks-math locally
pip install mcpworks-math
```

---

## Step 4: Start the Application

Open two terminal windows:

**Terminal 1 - Backend**:
```bash
cd backend
source venv/bin/activate
uvicorn src.main:app --reload --port 8000
```

**Terminal 2 - Frontend**:
```bash
cd frontend
npm run dev
```

---

## Step 5: Open the Chat Interface

Open your browser to: **http://localhost:3000**

You should see:
- A chat input field at the bottom
- An empty conversation area
- A sidebar for conversation management

---

## First Chat Test

1. Type: "Hello! Can you introduce yourself?"
2. Press Enter or click Send
3. Watch the response stream in real-time

If everything is working, you'll see a response from Qwen2.5.

---

## Test MCP Tools (Optional)

If you have MCPWorks MCP services configured:

1. Type: "What tools do you have available?"
2. The assistant will list available MCP tools
3. Try: "Can you verify that 2 + 2 = 4?"
4. The assistant will use the `verify_math` tool

---

## Troubleshooting

### "Ollama not available" error

1. Check Ollama is running: `ollama serve`
2. Verify model is pulled: `ollama list`
3. Check Ollama is accessible: `curl http://localhost:11434/api/tags`

### "MCP service unavailable" error

1. Basic chat works without MCP - this is expected
2. To enable MCP: configure `MCPWORKS_API_KEY` in `.env`
3. Or install local MCP servers: `pip install mcpworks-math`

### Slow responses

1. First response may be slow (model loading)
2. Ensure GPU is being used: check Ollama logs
3. Reduce context window if hitting memory limits

### Frontend not loading

1. Check backend is running on port 8000
2. Verify no CORS errors in browser console
3. Try: `npm run build && npm run start`

---

## Configuration Options

### Backend (backend/.env)

```bash
# Ollama configuration
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=qwen2.5:7b-instruct-q4_k_m

# MCP configuration
MCPWORKS_API_KEY=your_key  # Optional
MCP_TIMEOUT=30             # Tool execution timeout (seconds)

# Server configuration
HOST=0.0.0.0
PORT=8000
```

### Frontend (frontend/.env.local)

```bash
# API configuration
NEXT_PUBLIC_API_URL=http://localhost:8000

# Feature flags
NEXT_PUBLIC_ENABLE_TOOLS=true
```

---

## Next Steps

- **Explore MCP Tools**: Ask the assistant what tools are available
- **Configure Permissions**: Open Settings to change tool approval mode
- **Manage Conversations**: Use the sidebar to create/switch conversations
- **Export Conversations**: Right-click a conversation to export as JSON

---

## Development Commands

```bash
# Backend
cd backend
pytest tests/ -v              # Run tests
mypy src/                     # Type checking
uvicorn src.main:app --reload # Dev server

# Frontend
cd frontend
npm run dev                   # Dev server
npm run test                  # Run tests
npm run lint                  # Linting
npm run build                 # Production build
```

---

## Getting Help

- **Issues**: https://github.com/mcpworks/mcpworks-runner/issues
- **Documentation**: https://docs.mcpworks.io/runner
- **MCP Protocol**: https://modelcontextprotocol.io
