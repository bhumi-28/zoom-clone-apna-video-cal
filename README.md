<h1 align="center">Zoom Clone - Apna Video Call</h1>

<p align="center">
	A full-stack real-time video calling application built with React, WebRTC, Socket.IO, Express, and MongoDB.
</p>

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&height=230&text=Zoom%20Clone&fontAlignY=40&desc=Realtime%20Meetings%20%7C%20Auth%20%7C%20History%20%7C%20Chat&descAlignY=62&color=0:0b1020,100:1d4ed8&fontColor=ffffff" alt="Zoom Clone Banner" />
</p>

<p align="center">
	<img src="https://img.shields.io/badge/Frontend-React%2018-61DAFB?logo=react&logoColor=white" alt="React" />
	<img src="https://img.shields.io/badge/Realtime-WebRTC%20%2B%20Socket.IO-0284c7" alt="Realtime" />
	<img src="https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-15803d?logo=nodedotjs&logoColor=white" alt="Node" />
	<img src="https://img.shields.io/badge/Database-MongoDB-166534?logo=mongodb&logoColor=white" alt="MongoDB" />
	<img src="https://img.shields.io/badge/UI-MUI-007FFF?logo=mui&logoColor=white" alt="MUI" />
</p>

---

## Overview

This repository contains a two-app setup:

- frontend: React client for landing page, authentication, meeting room, and history
- backend: Express API and Socket.IO signaling server with MongoDB models

Core capabilities:

- user registration and login
- token-based access for protected pages
- join meetings using a meeting code
- WebRTC-based multi-user video call
- in-room chat with live updates
- meeting history persistence per user

---

## Architecture

```mermaid
flowchart LR
		F[Frontend App<br/>React + React Router + MUI<br/>Port 3000] -->|REST requests| B[Backend API<br/>Express<br/>Port 8000]
		F -->|Socket events| S[Socket.IO Signaling Layer]
		F -->|Peer media streams| W[WebRTC P2P Connections]
		B --> M[(MongoDB)]
		S --> M
```

---

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React 18, React Router, MUI, Axios |
| Realtime | WebRTC, Socket.IO Client |
| Backend | Node.js, Express, Socket.IO |
| Database | MongoDB, Mongoose |
| Security/Auth | bcrypt, crypto token workflow |

---

## Repository Structure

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
|     |  |- user.model.js
|     |  |- meeting.model.js
|     |- routes/
|        |- users.routes.js
|
|- frontend/
	 |- README.md
	 |- src/
	 |  |- pages/
	 |  |- contexts/
	 |  |- utils/
	 |- public/
```

---

## API Endpoints

Base URL: /api/v1/users

| Method | Endpoint | Description |
|---|---|---|
| POST | /register | Register a new user |
| POST | /login | Login and issue token |
| POST | /add_to_activity | Save a meeting code to user history |
| GET | /get_all_activity | Fetch all meeting history for logged-in user |

---

## Socket Events

| Event | Direction | Purpose |
|---|---|---|
| join-call | client to server | Join a room by meeting URL/code |
| user-joined | server to client | Notify room participants about new join |
| signal | client and server | Exchange SDP and ICE for WebRTC |
| chat-message | client and server | Send and receive room chat messages |
| user-left | server to client | Notify room when participant leaves |

---

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm 9 or newer
- MongoDB connection available

### 1. Run Backend

```bash
cd backend
npm install
npm run dev
```

Backend starts at http://localhost:8000

### 2. Run Frontend

```bash
cd frontend
npm install
npm start
```

Frontend starts at http://localhost:3000

---

## Configuration Notes

- Backend MongoDB connection is currently configured directly in backend/app.js.
- Frontend backend target is configured in frontend/src/environment.js using IS_PROD toggle.

---

## Documentation

- Frontend detailed README: [frontend/README.md](frontend/README.md)

---

## Suggested Improvements

- move MongoDB URI to environment variables
- improve token strategy with expiry-based JWT
- add backend validation and centralized error handling
- add automated tests for frontend and backend
- add Docker and CI pipeline

