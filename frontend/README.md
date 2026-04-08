<h1 align="center">Apna Video Call</h1>

<p align="center">
	Real-time video meetings with chat, meeting history, authentication, and a Node.js + MongoDB backend.
</p>

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&height=230&text=Apna%20Video%20Call&fontAlignY=40&desc=React%20%7C%20WebRTC%20%7C%20Socket.IO%20%7C%20Express%20%7C%20MongoDB&descAlignY=62&color=0:0f172a,100:1d4ed8&fontColor=ffffff" alt="Apna Video Call Banner" />
</p>

<p align="center">
	<img src="https://img.shields.io/badge/Frontend-React%2018-61DAFB?logo=react&logoColor=white" alt="React" />
	<img src="https://img.shields.io/badge/Realtime-WebRTC%20%2B%20Socket.IO-0ea5e9" alt="Realtime" />
	<img src="https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-16a34a?logo=nodedotjs&logoColor=white" alt="Node and Express" />
	<img src="https://img.shields.io/badge/Database-MongoDB-15803d?logo=mongodb&logoColor=white" alt="MongoDB" />
	<img src="https://img.shields.io/badge/UI-MUI-007FFF?logo=mui&logoColor=white" alt="MUI" />
</p>

---

## Overview

This project is a Zoom-like video calling application with:

- secure authentication (register/login)
- protected home page
- meeting code based room join
- multi-user video conferencing with WebRTC
- realtime room signaling and chat over Socket.IO
- meeting history saved to MongoDB

The application is split into two parts:

- frontend: React app for landing, auth, home, history, and meeting room UI
- backend: Express API + Socket.IO signaling server + MongoDB persistence

---

## Architecture

```mermaid
flowchart LR
		A[Frontend App<br/>React + React Router + MUI] -->|REST API| B[Backend API<br/>Express]
		A -->|Socket.IO signaling| C[Socket Server<br/>Socket.IO]
		A -->|P2P media streams| D[WebRTC Peers]
		B --> E[(MongoDB)]
		C --> E
```

---

## Feature Highlights

### Authentication

- Sign up with name, username, and password
- Login stores token in localStorage
- Protected routes redirect unauthenticated users to auth page

### Video Meeting Experience

- Join room by meeting code
- Camera and mic toggle controls
- Screen share support
- End call control
- Multi-user room rendering

### Chat and Collaboration

- In-meeting chat panel
- Realtime chat updates via Socket.IO
- Unread message badge counter

### Activity History

- Stores joined meeting codes per user
- Displays meeting history with date

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, React Router, MUI, Axios |
| Realtime | WebRTC, Socket.IO Client |
| Backend | Node.js, Express, Socket.IO |
| Database | MongoDB, Mongoose |
| Auth/Data | bcrypt, crypto, token-based session |

---

## Project Structure

```text
Zoom/
|- backend/
|  |- app.js
|  |- package.json
|  |- src/
|     |- controllers/
|     |  |- socketManager.js
|     |  |- user.controller.js
|     |- models/
|     |  |- meeting.model.js
|     |  |- user.model.js
|     |- routes/
|        |- users.routes.js
|
|- frontend/
	 |- public/
	 |- src/
	 |  |- contexts/
	 |  |  |- AuthContext.jsx
	 |  |- pages/
	 |  |  |- landing.jsx
	 |  |  |- authentication.jsx
	 |  |  |- home.jsx
	 |  |  |- history.jsx
	 |  |  |- VideoMeet.jsx
	 |  |- utils/
	 |     |- withAuth.jsx
	 |- README.md
```

---

## API Endpoints

Base path: `/api/v1/users`

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/register` | Create a new user account |
| POST | `/login` | Authenticate user and issue token |
| POST | `/add_to_activity` | Save joined meeting code to history |
| GET | `/get_all_activity` | Fetch user meeting history |

---

## Socket Events

| Event | Direction | Description |
|---|---|---|
| `join-call` | client -> server | Join a meeting room by URL/code |
| `user-joined` | server -> client | Notify room users about new participant |
| `signal` | bidirectional | Exchange WebRTC SDP/ICE data |
| `chat-message` | bidirectional | Broadcast room chat messages |
| `user-left` | server -> client | Notify room users when participant leaves |

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm 9+
- MongoDB database (local or Atlas)

### 1) Start Backend

```bash
cd backend
npm install
node app.js
```

Default backend port is `8000`.

### 2) Start Frontend

```bash
cd frontend
npm install
npm start
```

Default frontend port is `3000`.

---

## Configuration

Frontend server target is controlled in `src/environment.js`.

You can switch between production and local backend by changing:

```js
let IS_PROD = true;
```

- `true` uses deployed backend URL
- `false` uses local backend URL

---

## User Flow

1. Open landing page
2. Register or login
3. Enter meeting code in home page
4. Join meeting room
5. Toggle camera/mic/screen share and use chat
6. View meeting history from history page

---

## Troubleshooting

- If video/audio is blocked: allow camera and microphone permissions in browser settings.
- If socket connection fails: verify backend is running and CORS/network allows access.
- If history is empty: ensure user is logged in and token exists in localStorage.
- If local API calls fail: set `IS_PROD = false` and run backend locally.

---

## Future Improvements

- Move secrets and DB URL to environment variables
- Add JWT with expiry and refresh flow
- Add room access controls and host permissions
- Add unit/integration tests for frontend and backend
- Add Docker setup and CI workflow

---

## Author

Built as a full-stack video conferencing project using React, WebRTC, Socket.IO, Express, and MongoDB.

