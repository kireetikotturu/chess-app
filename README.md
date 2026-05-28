# ♟️ Real-Time Multiplayer Chess Application

## 🚀 Project Overview

This project is a full-stack real-time multiplayer Chess application built using the MERN stack along with Socket.io for real-time communication.

The application allows users to:

* Sign up and log in securely
* Join as a guest
* Create chess rooms
* Join rooms using room codes
* Play chess in real-time
* Watch games as spectators
* Chat with players in real-time
* Track leaderboard rankings
* Maintain game statistics and ratings

This project demonstrates:

* Full-stack development
* Authentication and authorization
* Real-time communication
* State management
* API integration
* Socket programming
* MongoDB database handling
* Deployment workflows

---

# 🛠️ Tech Stack

## Frontend

* React.js
* Redux Toolkit
* React Router DOM
* Axios
* Socket.io Client
* Tailwind CSS
* React Icons
* React Chessboard

## Backend

* Node.js
* Express.js
* Socket.io
* JWT Authentication
* bcrypt
* cookie-parser
* CORS

## Database

* MongoDB Atlas
* Mongoose ODM

## Deployment

* Frontend → Vercel
* Backend → Render
* Database → MongoDB Atlas

---

# 📁 Project Structure

```txt
Chess/
│
├── backend/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── index.js
│   └── package.json
│
└── frontend/
    ├── public/
    └── src/
        ├── api/
        ├── assets/
        ├── components/
        ├── pages/
        ├── slices/
        ├── App.jsx
        ├── main.jsx
        ├── socket.js
        └── store.js
```

---

# 🔥 Core Features

## 1. Authentication System

The application supports:

* User Signup
* User Login
* JWT-based authentication
* Refresh token system
* Guest login
* Protected routes

### Authentication Flow

```txt
User Login
   ↓
Frontend sends credentials
   ↓
Backend verifies credentials
   ↓
JWT Access Token generated
   ↓
Stored in HTTP-only cookie
   ↓
Frontend fetches current user
   ↓
User enters protected routes
```

---

# 🔐 JWT Authentication

## Why JWT?

JWT (JSON Web Token) is used for secure authentication.

### Two Tokens Used

## Access Token

* Short-lived
* Used for API authentication
* Stored in HTTP-only cookies

## Refresh Token

* Long-lived
* Used to generate new access tokens
* Improves security and user experience

---

# 🧠 Redux State Management

Redux Toolkit is used for global state management.

## Auth Slice Stores

```js
{
  user,
  status,
  error,
  isAuthChecked
}
```

### Why Redux?

Redux helps manage:

* Logged-in user state
* Authentication status
* Loading states
* Error handling

without prop drilling.

---

# 🌐 Frontend Architecture

## main.jsx

Entry point of React application.

Responsibilities:

* Mount React app
* Wrap app with Redux Provider
* Enable React Router

---

## App.jsx

Acts as the main routing controller.

Responsibilities:

* Route management
* Protected routes
* Layout handling
* Navbar wrapping
* Initial auth verification

### Routes

| Route            | Purpose     |
| ---------------- | ----------- |
| /login           | Login page  |
| /signup          | Signup page |
| /guest           | Guest login |
| /lobby           | Game lobby  |
| /rooms/:roomCode | Chess room  |
| /leaderboard     | Leaderboard |

---

# 🔒 Protected Routes

ProtectedRoutes component prevents unauthorized users from accessing game pages.

Flow:

```txt
User enters protected route
   ↓
Check Redux auth state
   ↓
If authenticated → allow
Else → redirect to login
```

---

# 👤 Guest User System

The application supports guest users.

Guest data is stored in localStorage:

```js
localStorage.setItem("guest", JSON.stringify(guest))
```

### Benefits

* Faster onboarding
* No signup required
* Better user experience

---

# 🌐 Axios API Layer

A centralized Axios instance is used.

## Features

* Base URL configuration
* Credentials handling
* Automatic token refresh
* Error interception

### Interceptor Flow

```txt
API request fails with 401
   ↓
Interceptor catches error
   ↓
Calls /auth/refresh
   ↓
Gets new access token
   ↓
Retries original request
```

This creates seamless authentication.

---

# ⚡ Real-Time Communication (Socket.io)

Socket.io is the core technology powering multiplayer gameplay.

## Why Socket.io?

Socket.io enables:

* Real-time moves
* Live room updates
* Live chat
* Instant synchronization
* Multiplayer communication

---

# 🔌 Socket Connection Flow

```txt
Frontend connects socket
   ↓
Backend authenticates socket
   ↓
User joins room
   ↓
Realtime events begin
```

---

# 🏠 Lobby System

Users can:

* Create rooms
* Join rooms
* Join as spectators

## Room Creation Flow

```txt
User clicks Create Room
   ↓
Socket emits room:create
   ↓
Backend generates unique room code
   ↓
Room stored in memory
   ↓
User redirected to room
```

---

# 🎮 Room System

Each room contains:

```js
{
  roomCode,
  players,
  spectators,
  game,
  fen,
  clock,
  chat,
  status
}
```

---

# ♟️ Chess Game Logic

The project uses:

```txt
chess.js
```

for chess move validation.

## Why chess.js?

It handles:

* Legal move validation
* Checkmate detection
* Draw detection
* FEN generation
* Turn management

---

# 🧠 FEN Notation

FEN (Forsyth-Edwards Notation) stores complete chess board state.

Example:

```txt
rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR
```

Frontend chessboard renders based on FEN.

---

# ♟️ Move Flow

```txt
Player drags piece
   ↓
Frontend emits game:move
   ↓
Backend validates move using chess.js
   ↓
Board state updated
   ↓
Backend broadcasts game:update
   ↓
All users instantly receive move
```

---

# 👀 Spectator Mode

Spectators can:

* Watch games live
* Receive board updates
* Chat in room

But cannot:

* Make moves

---

# ⏱️ Chess Clock System

Each room contains timers.

Example:

```js
clock: {
  whiteMs,
  blackMs,
  active,
  running
}
```

## Clock Features

* Real-time countdown
* Active player switching
* Timeout detection
* Game ending on timeout

---

# 💬 Real-Time Chat

Users can send messages using Socket.io.

## Chat Flow

```txt
User sends message
   ↓
Frontend emits chat:send
   ↓
Backend validates message
   ↓
Message broadcasted
   ↓
All users receive chat instantly
```

---

# 🏆 Leaderboard System

The leaderboard displays:

* Wins
* Losses
* Games played
* Current streak
* Rating

---

# 📈 ELO Rating System

The application implements a rating system similar to chess ELO.

## Formula

```txt
Expected Score = 1 / (1 + 10^((r2-r1)/400))
```

Ratings update after every match.

---

# 🧠 Backend Architecture

## Express Server

The backend handles:

* APIs
* Authentication
* Socket.io server
* Game logic
* Database communication

---

# 📦 MongoDB Database

MongoDB stores:

* Users
* Game history
* Statistics
* Ratings

---

# 🗂️ Database Models

## User Model

Stores:

```js
{
  name,
  email,
  passwordHash,
  stats
}
```

---

## Game Model

Stores:

```js
{
  roomCode,
  whiteId,
  blackId,
  result,
  reason,
  duration
}
```

---

# 🔐 Security Features

## Password Hashing

Passwords are hashed using bcrypt.

### Why?

Plain passwords should never be stored in database.

---

## HTTP-only Cookies

JWT tokens are stored in HTTP-only cookies.

Benefits:

* Prevents XSS attacks
* More secure authentication

---

# 🌍 Deployment Architecture

```txt
Frontend (Vercel)
        ↓
Backend APIs + Socket.io (Render)
        ↓
MongoDB Atlas Database
```

---

# ☁️ Deployment Process

## Frontend Deployment

* Hosted on Vercel
* Connected with GitHub
* Uses Vite build

## Backend Deployment

* Hosted on Render
* Node.js web service
* Environment variables configured

## Database Deployment

* MongoDB Atlas cloud database

---

# ⚠️ Important Deployment Challenges Solved

## CORS Configuration

Handled frontend-backend communication across domains.

## Socket.io Production Setup

Configured websocket + polling transports.

## Environment Variables

Configured separate local and production environments.

## Cookie Authentication

Configured secure production cookies.

---

# 🧩 Important Concepts Used

| Concept           | Usage                   |
| ----------------- | ----------------------- |
| JWT               | Authentication          |
| Redux Toolkit     | Global state management |
| Socket.io         | Real-time gameplay      |
| React Router      | Routing                 |
| Axios             | API requests            |
| MongoDB           | Database                |
| Mongoose          | ODM                     |
| chess.js          | Chess rules engine      |
| Tailwind CSS      | Styling                 |
| HTTP-only cookies | Secure auth             |

---

# 🧠 What I Learned From This Project

## Frontend

* React architecture
* Component structure
* Redux state management
* Protected routes
* API integration
* Socket.io client handling

## Backend

* Express server setup
* JWT authentication
* Middleware usage
* Socket.io server handling
* Real-time communication
* MongoDB integration

## Full Stack Concepts

* Frontend-backend communication
* Authentication flows
* Real-time systems
* Deployment process
* Production debugging

---

# 🎯 Interview Explanation (Short Version)

“I built a full-stack real-time multiplayer chess application using React, Node.js, Express, MongoDB, Redux Toolkit, and Socket.io. The application supports JWT authentication, protected routes, real-time chess gameplay, spectator mode, chat functionality, timers, and leaderboard rankings. Socket.io was used to synchronize moves instantly between players, while chess.js handled chess rule validation. The project was deployed using Vercel, Render, and MongoDB Atlas.”

---

# 🎯 Key Interview Topics You Can Explain

## Frontend

* React component architecture
* Redux Toolkit
* Protected routing
* Axios interceptors
* State management

## Backend

* REST APIs
* JWT auth
* Refresh token flow
* Middleware
* Socket.io event handling

## Database

* MongoDB collections
* Mongoose models
* Game history storage
* User statistics

## Realtime Systems

* WebSockets
* Socket events
* Multiplayer synchronization
* Chat systems

## Deployment

* Vercel deployment
* Render deployment
* Environment variables
* Production debugging

---

# 🚀 Future Improvements

Possible future enhancements:

* Matchmaking system
* AI chess bot
* Online status indicator
* Game replay system
* Chess puzzles
* Notifications
* Mobile responsiveness improvements
* Friend requests system
* Persistent room storage

---

# 📌 Final Summary

This project is a strong intermediate-level full-stack application that demonstrates:

* MERN stack development
* Real-time multiplayer systems
* Authentication and authorization
* Database management
* Socket.io communication
* Deployment workflows
* State management
* Production debugging skills

It is highly suitable for:

* Resume projects
* Portfolio projects
* Full-stack interviews
* React developer interviews
* MERN stack interviews
