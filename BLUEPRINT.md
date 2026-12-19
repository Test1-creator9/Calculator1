# Synchronized Calculator App Blueprint

## Goal

Build a browser-based calculator where two or more people in the same shared session see calculator input and results update in real time. A participant's digit or operation input is reflected on every connected participant's screen.

## Initial Product Scope

- Provide a shared calculator session that participants can join using a session link or short code.
- Show the current expression, display value, and calculator state consistently to everyone in the session.
- Synchronize digits, decimal points, arithmetic operations, clear, backspace, and equals as they happen.
- Show which participants are currently connected.
- Recover the latest shared state when a participant joins or reconnects.
- Keep each session isolated from other sessions.

## Proposed Technical Approach

- Use a TypeScript web client for the calculator interface and a small server for session coordination.
- Use WebSockets for low-latency, bidirectional updates; the server is the authority for each session's calculator state.
- Represent user actions as validated calculator commands rather than synchronizing arbitrary screen contents.
- Have the server apply each command in arrival order, then broadcast the resulting state to all session participants. This gives simultaneous inputs a predictable ordering without requiring conflict-resolution algorithms.
- Keep the initial implementation in memory for simplicity. Persistence across server restarts is outside the first release unless implementation needs indicate otherwise.
- Select the specific client framework, WebSocket library, and hosting setup after checking project constraints and available deployment requirements.

## Execution Plan

1. **Confirm project setup**
   - Inspect repository constraints and choose the client/server stack.
   - Define the calculator command and shared-state types.
   - Establish how sessions are created, joined, and addressed.
2. **Implement calculator behavior**
   - Add and test the calculator state transitions for digits, decimal, operators, clear, backspace, and equals.
   - Handle invalid or repeated operations consistently and safely.
3. **Implement shared sessions**
   - Add session creation and joining.
   - Validate incoming commands on the server, update the authoritative session state, and broadcast state changes.
   - Send the current state to newly joined and reconnected participants.
   - Track participant presence and remove disconnected clients.
4. **Build the user interface**
   - Create a responsive calculator view with session-sharing controls and participant presence.
   - Route button and keyboard input through the same shared command flow.
   - Display connection status and recover cleanly after a temporary disconnect.
5. **Verify and prepare for use**
   - Add focused unit tests for calculator transitions and integration tests for session synchronization.
   - Verify two or more browser clients receive identical state updates, including after a reconnect.
   - Document local development and deployment steps.

## Acceptance Criteria

- Two or more clients can join the same session and see the same calculator state.
- A command from one client updates every connected client without requiring a refresh.
- A newly joined or reconnected client receives the latest session state.
- Commands from different clients are applied in a single, consistent server-defined order.
- Different sessions do not share calculator state.
- Invalid commands do not corrupt the session state, and clients are informed when the connection is unavailable.

## Decisions to Confirm During Implementation

- Whether sessions are private by default or discoverable, and how session links/codes are generated.
- Whether the first release should retain sessions after a server restart.
- Whether participants need named identities or anonymous presence is sufficient.
- Where and how the app will be deployed.
