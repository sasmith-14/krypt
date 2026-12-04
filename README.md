# Krypt

**Real-time messaging backend: REST for accounts and history, Socket.io for live delivery, MongoDB for storage.**

Node.js · Express · Socket.io · MongoDB (Mongoose) · JWT · bcrypt

## Architecture

```mermaid
flowchart LR
    C[Client] -- "REST + Bearer JWT" --> MW
    subgraph Express
      MW[CORS → JSON → mongo-sanitize → xss-clean] --> RL[Rate limiter<br/>/api/auth only]
      RL --> A[Auth routes]
      MW --> J[JWT middleware] --> M[Message routes]
    end
    A & M --> DB[(MongoDB)]
    C -- "joinRoom / sendMessage" --> S[Socket.io server] -- receiveMessage --> C
```

- **REST** handles registration, login, the user list and conversation history.
- **Socket.io** fans messages out to everyone in a conversation room. Messages are persisted through `POST /api/messages/send`.
- **Every request** goes through the same middleware chain before any route runs: CORS allow-list → body parsing → operator stripping → XSS sanitizing.

## Threat model

| Threat | Mitigation | Where |
|---|---|---|
| Credential brute force | 10 requests / 15 min per IP on `/api/auth/*` | `src/middleware/rateLimiter.js` |
| Stolen database → plaintext passwords | bcrypt, cost factor 10 | `src/routes/auth.js` |
| NoSQL operator injection (`{"$gt": ""}`) | `express-mongo-sanitize` strips `$` and `.` keys | `src/app.js` |
| Stored XSS via message bodies | `xss-clean` sanitizes request input | `src/app.js` |
| Reading other users' conversations | JWT required. Queries are scoped to the token's user id | `src/routes/messages.routes.js` |
| Browser requests from other origins | CORS allow-list (client origin only) | `src/app.js`, `server.js` |
| Error detail leakage | Generic 500 messages. No stack traces in responses | all routes |

## API

| Method | Endpoint | Auth | Body / params | Returns |
|---|---|---|---|---|
| `POST` | `/api/auth/register` | none | `username`, `email`, `password` (6+ chars) | `201` |
| `POST` | `/api/auth/login` | none | `email`, `password` | `token` (7-day JWT), `userId`, `username` |
| `GET` | `/api/auth/users` | JWT | none | all users except the caller (`_id`, `username`) |
| `POST` | `/api/messages/send` | JWT | `receiver`, `message` | the stored message |
| `GET` | `/api/messages/:userId` | JWT | other user's id | conversation, both directions |

Authenticated requests send `Authorization: Bearer <token>`.

**Socket events:** `joinRoom(roomId)` subscribes to a room. `sendMessage({ roomId, ... })` broadcasts `receiveMessage` to that room.

## Quickstart

Requires Node.js 18+ and a MongoDB connection string (local or Atlas).

```sh
git clone https://github.com/sasmith-14/krypt.git
cd krypt
npm install
cp .env.example .env    # set MONGO_URI and JWT_SECRET
npm run dev             # http://localhost:3000
```

```sh
curl -s localhost:3000/api/auth/register -H 'content-type: application/json' \
  -d '{"username":"ada","email":"ada@example.com","password":"correct-horse"}'
curl -s localhost:3000/api/auth/login -H 'content-type: application/json' \
  -d '{"email":"ada@example.com","password":"correct-horse"}'
```

The React client in `client/` is a work in progress.

## Layout

```
server.js                  HTTP server + Socket.io
src/app.js                 Express app and middleware chain
src/routes/                auth.js, messages.routes.js
src/middleware/            JWT verification, rate limiter
src/models/                User, Message (Mongoose)
src/db/db.js               MongoDB connection
client/                    React client (WIP)
```

## License

[MIT](LICENSE)
