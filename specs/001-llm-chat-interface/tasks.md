# Tasks: LLM Chat Interface for MCPWorks

**Input**: Design documents from `/specs/001-llm-chat-interface/`
**Prerequisites**: plan.md (required), spec.md (required), data-model.md, contracts/api.yaml, research.md

**Tests**: TDD is REQUIRED per Constitution (Principle II). Tests MUST be written before implementation and MUST fail before implementation code is written.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Backend**: `backend/src/`, `backend/tests/`
- **Frontend**: `frontend/src/`, `frontend/tests/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure for both frontend and backend

- [ ] T001 Create backend directory structure per plan.md in backend/
- [ ] T002 [P] Create frontend directory structure per plan.md in frontend/
- [ ] T003 Initialize Python project with pyproject.toml in backend/pyproject.toml
- [ ] T004 [P] Initialize Next.js 15 project with package.json in frontend/package.json
- [ ] T005 [P] Create backend requirements.txt with FastAPI, httpx, mcp, pydantic, pytest in backend/requirements.txt
- [ ] T006 [P] Configure TypeScript with tsconfig.json in frontend/tsconfig.json
- [ ] T007 [P] Configure TailwindCSS in frontend/tailwind.config.ts
- [ ] T008 [P] Configure Vitest for frontend testing in frontend/vitest.config.ts
- [ ] T009 [P] Configure pytest for backend testing in backend/pytest.ini
- [ ] T010 Create shared TypeScript types from data-model.md in frontend/src/types/index.ts
- [ ] T011 [P] Create shared Pydantic models base in backend/src/models/__init__.py

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**CRITICAL**: No user story work can begin until this phase is complete

### Backend Foundation

- [ ] T012 Write contract test for GET /api/health endpoint in backend/tests/contract/test_health.py
- [ ] T013 Create FastAPI application entry point in backend/src/main.py
- [ ] T014 Implement health check endpoint in backend/src/api/routes.py
- [ ] T015 Write unit test for Ollama client connection in backend/tests/unit/test_ollama.py
- [ ] T016 Implement Ollama client service in backend/src/services/ollama.py
- [ ] T017 [P] Create SSE streaming utilities in backend/src/api/streaming.py
- [ ] T018 [P] Create error response models in backend/src/models/errors.py

### Frontend Foundation

- [ ] T019 Write test for API client health check in frontend/tests/hooks/api.test.ts
- [ ] T020 Create backend API client service in frontend/src/services/api.ts
- [ ] T021 Create root layout component in frontend/src/app/layout.tsx
- [ ] T022 [P] Create shared UI components (Button, Input, Loading) in frontend/src/components/ui/

**Checkpoint**: Foundation ready - user story implementation can now begin

---

## Phase 3: User Story 1 - Basic Chat Conversation (Priority: P1)

**Goal**: User can open the web interface and have a streaming conversation with the local LLM

**Independent Test**: Open interface, send message, receive coherent streaming response

### Tests for User Story 1 (TDD Required)

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T023 [P] [US1] Write contract test for POST /api/chat streaming endpoint in backend/tests/contract/test_chat.py
- [ ] T024 [P] [US1] Write integration test for Ollama streaming in backend/tests/integration/test_ollama_streaming.py
- [ ] T025 [P] [US1] Write unit test for chat orchestration service in backend/tests/unit/test_chat_service.py
- [ ] T026 [P] [US1] Write component test for MessageInput in frontend/tests/components/MessageInput.test.tsx
- [ ] T027 [P] [US1] Write component test for MessageList in frontend/tests/components/MessageList.test.tsx
- [ ] T028 [P] [US1] Write hook test for useChat streaming in frontend/tests/hooks/useChat.test.ts

### Backend Implementation for User Story 1

- [ ] T029 [US1] Create Message model in backend/src/models/conversation.py
- [ ] T030 [US1] Create Conversation model in backend/src/models/conversation.py
- [ ] T031 [US1] Implement chat orchestration service in backend/src/services/chat.py
- [ ] T032 [US1] Implement POST /api/chat streaming endpoint in backend/src/api/routes.py
- [ ] T033 [US1] Add conversation context handling to chat service in backend/src/services/chat.py

### Frontend Implementation for User Story 1

- [ ] T034 [US1] Create Message type definitions in frontend/src/types/index.ts
- [ ] T035 [US1] Create Conversation type definitions in frontend/src/types/index.ts
- [ ] T036 [US1] Implement useChat hook with SSE streaming in frontend/src/hooks/useChat.ts
- [ ] T037 [US1] Create MessageInput component in frontend/src/components/chat/MessageInput.tsx
- [ ] T038 [US1] Create MessageList component in frontend/src/components/chat/MessageList.tsx
- [ ] T039 [US1] Create ChatWindow component in frontend/src/components/chat/ChatWindow.tsx
- [ ] T040 [US1] Create main chat page in frontend/src/app/page.tsx
- [ ] T041 [US1] Add loading state indicator during response generation in frontend/src/components/chat/ChatWindow.tsx
- [ ] T042 [US1] Add error handling for Ollama unavailable in frontend/src/components/chat/ChatWindow.tsx

**Checkpoint**: User Story 1 complete - basic chat with streaming works independently

---

## Phase 4: User Story 2 - MCP Tool Discovery and Invocation (Priority: P2)

**Goal**: User can discover available MCP tools and invoke them through the chat interface

**Independent Test**: Ask "What tools are available?", request tool use, see formatted results

### Tests for User Story 2 (TDD Required)

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T043 [P] [US2] Write contract test for GET /api/tools endpoint in backend/tests/contract/test_tools.py
- [ ] T044 [P] [US2] Write contract test for POST /api/tools/{toolName}/invoke in backend/tests/contract/test_tools.py
- [ ] T045 [P] [US2] Write integration test for MCP client connection in backend/tests/integration/test_mcp_client.py
- [ ] T046 [P] [US2] Write unit test for tool invocation service in backend/tests/unit/test_mcp_service.py
- [ ] T047 [P] [US2] Write component test for ToolResult display in frontend/tests/components/ToolResult.test.tsx
- [ ] T048 [P] [US2] Write hook test for tool permission handling in frontend/tests/hooks/useSettings.test.ts

### Backend Implementation for User Story 2

- [ ] T049 [US2] Create MCPTool model in backend/src/models/tool.py
- [ ] T050 [US2] Create ToolInvocation model in backend/src/models/tool.py
- [ ] T051 [US2] Implement MCP client service with SDK in backend/src/services/mcp_client.py
- [ ] T052 [US2] Implement GET /api/tools endpoint in backend/src/api/routes.py
- [ ] T053 [US2] Implement POST /api/tools/{toolName}/invoke endpoint in backend/src/api/routes.py
- [ ] T054 [US2] Integrate tool calling into chat service in backend/src/services/chat.py
- [ ] T055 [US2] Add tool_call and tool_result SSE events in backend/src/api/streaming.py
- [ ] T056 [US2] Handle MCP service unavailability gracefully in backend/src/services/mcp_client.py

### Frontend Implementation for User Story 2

- [ ] T057 [US2] Create ToolInvocation type definitions in frontend/src/types/index.ts
- [ ] T058 [US2] Create MCPTool type definitions in frontend/src/types/index.ts
- [ ] T059 [US2] Create ToolResult component for displaying tool outputs in frontend/src/components/chat/ToolResult.tsx
- [ ] T060 [US2] Add tool invocation handling to useChat hook in frontend/src/hooks/useChat.ts
- [ ] T061 [US2] Create useSettings hook for permission modes in frontend/src/hooks/useSettings.ts
- [ ] T062 [US2] Create ToolApprovalDialog component in frontend/src/components/chat/ToolApprovalDialog.tsx
- [ ] T063 [US2] Integrate ToolResult into MessageList in frontend/src/components/chat/MessageList.tsx
- [ ] T064 [US2] Add MCP unavailable graceful degradation message in frontend/src/components/chat/ChatWindow.tsx

**Checkpoint**: User Story 2 complete - MCP tools work independently with US1

---

## Phase 5: User Story 3 - Conversation Management (Priority: P3)

**Goal**: User can create, view, switch between, and delete conversations

**Independent Test**: Create multiple conversations, switch between them, verify context isolation

### Tests for User Story 3 (TDD Required)

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T065 [P] [US3] Write unit test for IndexedDB storage service in frontend/tests/services/storage.test.ts
- [ ] T066 [P] [US3] Write hook test for useConversations in frontend/tests/hooks/useConversations.test.ts
- [ ] T067 [P] [US3] Write component test for ConversationList in frontend/tests/components/ConversationList.test.tsx
- [ ] T068 [P] [US3] Write component test for SettingsPanel in frontend/tests/components/SettingsPanel.test.tsx

### Frontend Implementation for User Story 3

- [ ] T069 [US3] Create UserSettings type definitions in frontend/src/types/index.ts
- [ ] T070 [US3] Implement IndexedDB storage service in frontend/src/services/storage.ts
- [ ] T071 [US3] Implement useConversations hook in frontend/src/hooks/useConversations.ts
- [ ] T072 [US3] Create ConversationList sidebar component in frontend/src/components/sidebar/ConversationList.tsx
- [ ] T073 [US3] Create SettingsPanel component in frontend/src/components/sidebar/SettingsPanel.tsx
- [ ] T074 [US3] Add "New Conversation" functionality in frontend/src/components/sidebar/ConversationList.tsx
- [ ] T075 [US3] Add conversation switching logic in frontend/src/hooks/useConversations.ts
- [ ] T076 [US3] Add conversation deletion with confirmation in frontend/src/components/sidebar/ConversationList.tsx
- [ ] T077 [US3] Persist settings to IndexedDB in frontend/src/hooks/useSettings.ts
- [ ] T078 [US3] Update main page layout with sidebar in frontend/src/app/page.tsx
- [ ] T079 [US3] Auto-generate conversation title from first message in frontend/src/hooks/useConversations.ts

**Checkpoint**: User Story 3 complete - all user stories independently functional

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T080 [P] Write contract test for POST /api/chat/cancel endpoint in backend/tests/contract/test_cancel.py
- [ ] T081 Implement POST /api/chat/cancel endpoint in backend/src/api/routes.py
- [ ] T082 [P] Add cancel button during generation in frontend/src/components/chat/ChatWindow.tsx
- [ ] T083 [P] Add message queueing when response is generating in frontend/src/hooks/useChat.ts
- [ ] T084 [P] Add context window limit warning in frontend/src/hooks/useChat.ts
- [ ] T085 [P] Add theme support (light/dark/system) in frontend/src/app/layout.tsx
- [ ] T086 Code cleanup and remove any TODO comments
- [ ] T087 [P] Run quickstart.md validation end-to-end
- [ ] T088 Performance testing: verify <5s message latency in backend/tests/integration/test_performance.py
- [ ] T089 [P] Performance testing: verify <100ms streaming delay in frontend/tests/hooks/useChat.test.ts

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3-5)**: All depend on Foundational phase completion
  - User stories can proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Phase 6)**: Depends on all user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - Enhances US1 but independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - Enhances US1/US2 but independently testable

### Within Each User Story

- Tests MUST be written and FAIL before implementation (TDD - Constitution requirement)
- Backend models before services
- Services before API endpoints
- Frontend types before hooks
- Hooks before components
- Components before page integration

### Parallel Opportunities

**Phase 1 (Setup)**:
```
T001 ←→ T002 (backend/frontend structure)
T003 ←→ T004 ←→ T005 ←→ T006 ←→ T007 ←→ T008 ←→ T009 (all config files)
T010 ←→ T011 (types/models base)
```

**Phase 2 (Foundational)**:
```
T017 ←→ T018 (SSE utilities, error models)
T019 ←→ T022 (frontend API test, UI components)
```

**Phase 3 (US1 Tests)**:
```
T023 ←→ T024 ←→ T025 (all backend tests)
T026 ←→ T027 ←→ T028 (all frontend tests)
```

**Phase 4 (US2 Tests)**:
```
T043 ←→ T044 ←→ T045 ←→ T046 (all backend tests)
T047 ←→ T048 (all frontend tests)
```

**Phase 5 (US3 Tests)**:
```
T065 ←→ T066 ←→ T067 ←→ T068 (all tests parallel)
```

---

## Parallel Example: User Story 1 Tests

```bash
# Launch all backend tests for US1 together:
pytest backend/tests/contract/test_chat.py -v
pytest backend/tests/integration/test_ollama_streaming.py -v
pytest backend/tests/unit/test_chat_service.py -v

# Launch all frontend tests for US1 together:
npm run test -- frontend/tests/components/MessageInput.test.tsx
npm run test -- frontend/tests/components/MessageList.test.tsx
npm run test -- frontend/tests/hooks/useChat.test.ts
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1 (tests first, then implementation)
4. **STOP and VALIDATE**: Test US1 independently - can chat with LLM?
5. Deploy/demo if ready - this is a functional MVP

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo (MCP tools!)
4. Add User Story 3 → Test independently → Deploy/Demo (Full feature!)
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1 (backend + frontend)
   - Developer B: User Story 2 (after US1 backend models exist)
   - Developer C: User Story 3 (independent)
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies on incomplete tasks
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- **TDD is mandatory**: Verify tests fail before implementing (Constitution Principle II)
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
