# Real-Time Chat App — Deep Understanding Build Guide

This repository contains a **mentor-style implementation guide** for building the Adverayze full-stack assignment in a way you can explain confidently in an interview.

## What to build
A chat application with:
- Send and receive messages
- Delete for me (client-only)
- Delete for everyone (persisted)
- Pin messages
- Real-time updates

Recommended stack:
- Frontend: React + Vite
- Backend: Node.js + Express + Socket.IO
- Database: MongoDB (Atlas)

---

## 4-hour execution plan

### Hour 1 — Backend core
1. Initialize Node backend
2. Add Express, Mongoose, CORS, Socket.IO
3. Create message schema
4. Build REST APIs
5. Add basic validation and error handling

### Hour 2 — Frontend core
1. Initialize React app with Vite
2. Build chat list + input bar
3. Load messages from API
4. Send messages via API

### Hour 3 — Assignment features
1. Delete for me (frontend state only)
2. Delete for everyone (backend DB update)
3. Pin/unpin message
4. Add Socket.IO real-time updates

### Hour 4 — Polish + deploy + docs
1. Basic UX polish
2. Deploy backend + frontend
3. Write complete README
4. Verify all required flows manually

---

## Suggested project structure

```txt
full-stack/
  backend/
    src/
      models/Message.js
      routes/messages.js
      services/messageService.js
      socket.js
      app.js
      server.js
    .env
    package.json
  frontend/
    src/
      components/ChatWindow.jsx
      components/MessageItem.jsx
      components/MessageInput.jsx
      api/messages.js
      socket.js
      App.jsx
    .env
    package.json
  README.md
  docs/
    IMPLEMENTATION_PLAN.md
```

---

## Data model (what interviewers care about)

```js
{
  _id: ObjectId,
  content: String,
  timestamp: Date,
  isDeleted: Boolean,
  isPinned: Boolean
}
```

Why this design:
- `content`: displayed message text
- `timestamp`: required by assignment
- `isDeleted`: supports “delete for everyone” without hard delete
- `isPinned`: supports pin filtering/highlighting

---

## API contract

### 1) Send message
- `POST /api/messages`
- Request body:
```json
{ "content": "hello" }
```
- Behavior:
  - Validate content (non-empty, max length)
  - Save message
  - Return created record
  - Emit socket event `message:created`

### 2) Fetch messages
- `GET /api/messages`
- Returns list sorted by timestamp ascending

### 3) Delete message
- `DELETE /api/messages/:id?scope=me|everyone`
- `scope=me`: frontend-only removal (no DB write)
- `scope=everyone`: backend sets:
  - `isDeleted = true`
  - `content = "This message was deleted"`
  - emit `message:updated`

### 4) Pin / unpin message
- `PATCH /api/messages/:id/pin`
- Request body:
```json
{ "isPinned": true }
```
- Emit `message:updated`

---

## Real-time flow (Socket.IO)

### Connection
- Frontend opens socket once app loads
- Backend listens for client connections

### Event strategy
- Prefer server-generated events after DB write:
  - `message:created`
  - `message:updated`
- Client updates local state based on these events

This avoids race conditions where clients display data not yet persisted.

---

## Frontend state strategy

Use a single source of truth:
- `messages` array in top-level `App`
- Derive pinned list:
  - `const pinned = messages.filter(m => m.isPinned && !m.isDeleted)`

UI rules:
- If `isDeleted`, render muted placeholder text
- Show pin indicator for pinned messages
- Show actions: delete for me, delete for everyone, pin/unpin

---

## Validation and edge cases

Implement these to score higher:
- Block empty messages
- Trim whitespace
- Enforce max length (e.g., 500 chars)
- Handle invalid IDs with 400
- Return 404 when message not found
- Prevent pinning a deleted message (optional but good)
- Show toast/error when API fails

---

## Deployment checklist

### Backend (Render/Railway)
- Set env vars:
  - `MONGODB_URI`
  - `PORT`
  - `FRONTEND_ORIGIN`
- Ensure CORS only allows deployed frontend URL

### Frontend (Vercel/Netlify)
- Set `VITE_API_BASE_URL`
- Set `VITE_SOCKET_URL`
- Confirm HTTPS endpoint usage

### Final verification
- Open app in two browser tabs
- Send message in tab A appears in tab B
- Pin/unpin syncs in both tabs
- Delete for everyone syncs in both tabs
- Refresh page persists data

---

## Interview-ready explanation snippets

- **Why soft delete for everyone?**
  “Soft delete keeps timeline consistency across users and avoids missing-message confusion.”

- **Why server emits after DB save?**
  “Ensures clients receive the persisted source-of-truth object, reducing divergence.”

- **Why React state in one place?**
  “Centralized state keeps updates predictable for create/update/delete events.”

