# Implementation Plan (Build-While-Learning)

## 1) Backend bootstrap

```bash
mkdir backend && cd backend
npm init -y
npm i express mongoose cors socket.io dotenv
npm i -D nodemon
```

`package.json` scripts:

```json
{
  "scripts": {
    "dev": "nodemon src/server.js",
    "start": "node src/server.js"
  }
}
```

## 2) Backend coding order

1. `src/app.js`
   - create express app
   - configure json parsing + cors
   - register `/api/messages` routes
2. `src/models/Message.js`
3. `src/routes/messages.js`
4. `src/server.js`
   - create HTTP server
   - attach Socket.IO
   - set app locals for io instance

## 3) Frontend bootstrap

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm i axios socket.io-client
```

## 4) Frontend coding order

1. Build static message list UI
2. Wire `GET /api/messages`
3. Wire send message flow
4. Add delete actions
5. Add pin action
6. Add socket listeners and cleanup

## 5) Local run commands

Backend:

```bash
cd backend
npm run dev
```

Frontend:

```bash
cd frontend
npm run dev
```

## 6) Manual test script

1. Send 5 messages
2. Delete one “for me” in tab A (still visible in tab B)
3. Delete one “for everyone” in tab A (placeholder appears in tab B)
4. Pin one message and verify pinned section
5. Refresh page and verify persisted state
6. Open second tab and verify real-time updates

## 7) Commit strategy (for meaningful history)

1. `chore: initialize backend and frontend`
2. `feat(api): add message CRUD and pin endpoints`
3. `feat(realtime): add socket events for create/update`
4. `feat(ui): implement chat layout and actions`
5. `docs: add setup, api docs, and tradeoffs`

## 8) Tradeoffs to mention in README

- No authentication due to 4-hour scope.
- “Delete for me” stored only in client state (per assignment intent).
- Single-room chat model for simplicity.

