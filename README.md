# Chat App

A real-time chat application built with Node.js, Express, and Socket.IO. Users can join rooms, send messages, and share their location.

## Features
- Real-time messaging with Socket.IO
- Room-based chat (join any room by name)
- Profanity filtering (bad-words)
- Share live location (Google Maps link)
- Sidebar with live room user list
- Timestamps on messages

## Tech Stack
- Node.js, Express.js
- Socket.IO
- Mustache (client-side templating)
- Moment (time formatting)
- Qs (query string parsing)
- bad-words (profanity filter)

## Project Structure
```
chat-app/
├─ public/
│  ├─ index.html          # Join screen
│  ├─ chat.html           # Chat UI
│  ├─ css/
│  ├─ img/
│  └─ js/
│     └─ chat.js          # Client-side socket code
├─ src/
│  ├─ index.js            # Server and socket wiring
│  └─ utils/
│     ├─ messages.js      # Message helpers
│     └─ users.js         # Room users helpers
└─ package.json
```

## Setup
1) Install dependencies
```bash
npm install
```

2) Start the server (development)
```bash
npm run dev
```
Or start normally:
```bash
npm start
```

3) Open the app
- Navigate to http://localhost:3000
- Enter a display name and room, then Join

## Workflow
- Client loads `index.html` and submits username/room to `chat.html`
- Client (`public/js/chat.js`) connects to Socket.IO and emits `join`
- Server (`src/index.js`):
  - Validates and registers the user in the room
  - Emits a welcome message to the new user
  - Broadcasts join/leave messages to the room
  - Emits `roomData` with current users in the room
- Messaging:
  - Client emits `sendMessage`; server validates (profanity) and broadcasts
  - Client emits `sendLocation`; server broadcasts a Google Maps link
- UI updates via Mustache templates and autoscroll logic

## Socket Events
Client → Server
- `join` { username, room }
- `sendMessage` message
- `sendLocation` { latitude, longitude }

Server → Client
- `message` { username, text, createdAt }
- `locationMessage` { username, url, createdAt }
- `roomData` { room, users }

## Environment
- Server listens on `process.env.PORT` or 3000 by default
- No external API keys required

## Scripts
- `npm start` → start server
- `npm run dev` → start with nodemon (auto-restart)
