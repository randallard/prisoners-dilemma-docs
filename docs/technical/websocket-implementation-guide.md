---
layout: page
title: WebSocket Implementation Guide
nav_order: 5
permalink: /docs/technical/websocket-implementation-guide/
---

Excellent approach! That makes perfect sense for a real-time game experience. Here's a comprehensive plan for implementing this WebSocket-first architecture:

## Implementation Plan: WebSocket-First Connection System

### 1. **Connection Flow Architecture**

**Initial Connection Creation (REST + WebSocket):**
1. User clicks "Create Connection" 
2. REST call to `POST /connections` with player_id
3. Receive connection data with `link_id`
4. Immediately establish WebSocket connection to `ws://64.181.233.1/friends/ws?player_id={playerId}`
5. WebSocket listens for when friend joins via the link

**Joining via Link (REST + WebSocket):**
1. User opens app with `?connection={link_id}` parameter
2. REST call to `POST /connections/link/{link_id}/join` with player_id
3. On successful join, establish WebSocket connection
4. Both players now have active WebSocket connections

### 2. **Service Architecture Refactoring**

**Split `ConnectionApiService` into two services:**

**`ConnectionRestService`:**
- Only handles initial connection creation and joining
- Methods:
  - `createConnection(playerId: string): Promise<Result<ConnectionData, ApiError>>`
  - `joinConnectionByLink(linkId: string, playerId: string): Promise<Result<ConnectionData, ApiError>>`

**`ConnectionWebSocketService`:**
- Manages WebSocket lifecycle and real-time communication
- Auto-connects after successful REST operations
- Methods:
  - `connect(playerId: string): Promise<Result<boolean, ApiError>>`
  - `sendMessage(connectionId: string, content: string): void`
  - `disconnect(): void`
  - Event handlers for real-time updates

### 3. **WebSocket Message Format Updates**

Based on the friends-connect WebSocket handler, messages should follow this format:

```typescript
interface WsMessage {
  event_type: string;
  payload: any;
}

// Outgoing message types:
// - join_connection: { connection_id: string }
// - send_message: { content: string }

// Incoming event types (from server):
// - user_connected
// - user_disconnected
// - join_connection
// - new_message
```

### 4. **Connection State Management**

**LocalStorage Structure:**
```typescript
{
  playerId: string;
  activeConnections: Array<{
    connectionId: string;
    linkId: string;
    friendName: string;
    status: 'pending' | 'active';
    createdAt: number;
  }>;
}
```

**On Page Load:**
1. Check localStorage for playerId and activeConnections
2. For each connection with status 'active', establish WebSocket
3. For pending connections where user initiated, establish WebSocket to listen for acceptance

### 5. **Component Integration**

**Game App Component:**
1. On mount: Check for connection in URL params
2. If connection param exists: 
   - Show "join connection" UI
   - On confirm: Call REST join, then establish WebSocket
3. If no param: Check localStorage for existing connections
4. Auto-establish WebSocket for any active connections

**Connection Manager Component:**
1. "Create Connection" button calls REST service
2. On success: Store in localStorage, establish WebSocket
3. Show real-time status updates when friend joins
4. Transition from "pending" to "active" in UI

### 6. **Error Handling & Reconnection**

**WebSocket Lifecycle:**
1. On connection error/close: Implement exponential backoff reconnection
2. Max reconnection attempts: 5
3. On final failure: Show "offline mode" UI
4. Queue messages locally during disconnection
5. Flush message queue on reconnection

### 7. **Testing Strategy**

**Integration Tests:**
1. Create a mock friends-connect server for testing
2. Test full flow: Create connection → Share link → Join → Real-time messaging
3. Test reconnection scenarios
4. Test offline message queueing

**Unit Tests:**
1. Mock REST endpoints with simple fetch mocks
2. Continue using MockWebSocket for WebSocket testing
3. Test state management separately from network operations

### 8. **Implementation Order**

1. **Phase 1:** Create `ConnectionRestService` with create/join methods
2. **Phase 2:** Refactor `ConnectionApiService` to `ConnectionWebSocketService` 
3. **Phase 3:** Update components to use both services
4. **Phase 4:** Implement auto-reconnection logic
5. **Phase 5:** Add integration tests with mock server

### 9. **Key Implementation Notes**

- Keep the Result pattern for error handling
- Maintain backward compatibility with existing ConnectionService (localStorage)
- WebSocket should supplement, not replace, localStorage for offline support
- Consider implementing a connection status indicator (green/red dot) in UI
- Add connection timeout (30 seconds) for WebSocket with heartbeat/ping-pong

This approach gives you real-time features where they matter most while maintaining reliability through REST for critical operations. The WebSocket connection persists throughout the session for instant updates on friend connections and messages.