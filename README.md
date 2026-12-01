# VidZo

A browser-based video conferencing app built with the MERN stack, WebRTC and Socket.IO. Share a meeting code, join the same room, and talk over video with screen sharing and in-call chat.

## Features

- **Multi-participant video calls** over peer-to-peer WebRTC connections
- **Camera and microphone controls** to toggle either during a call
- **Screen sharing** on browsers that support `getDisplayMedia`
- **In-call chat** with an unread badge; people who join late receive earlier messages
- **Guest access** from the landing page, with no account needed
- **User accounts** with passwords hashed using bcrypt
- **Meeting history** that stores the codes and dates of meetings a signed-in user joins

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite, React Router, Material UI, Axios |
| Backend | Node.js, Express 5 |
| Real-time | WebRTC, Socket.IO |
| Database | MongoDB with Mongoose |
| Authentication | bcrypt, random session tokens |

## How It Works

WebRTC carries audio and video directly between participants. The server only introduces peers to each other (signaling) and relays chat messages over Socket.IO.

```mermaid
sequenceDiagram
    participant A as Participant A
    participant S as Socket.IO server
    participant B as Participant B (new)

    B->>S: join-call (room URL)
    S-->>A: user-joined
    S-->>B: user-joined (participant list)
    B->>S: signal (SDP offer)
    S->>A: signal (SDP offer)
    A->>S: signal (SDP answer)
    S->>B: signal (SDP answer)
    A-->>B: ICE candidates (relayed by server)
    B-->>A: ICE candidates (relayed by server)
    A<<->>B: Peer-to-peer audio and video
```

## Project Structure

```
VidZo/
├── backend/
│   └── src/
│       ├── app.js              # Express server and database connection
│       ├── controllers/        # Auth, history and socket logic
│       ├── models/             # User and Meeting schemas
│       └── routes/             # REST routes
└── frontend/
    ├── public/                 # Images and icons
    └── src/
        ├── contexts/           # Auth context and API calls
        ├── pages/              # Landing, auth, home, history, meeting room
        ├── styles/             # Meeting room styles
        ├── utils/              # Route guard
        └── environment.js      # Backend URL
```

## Getting Started

### Prerequisites

- Node.js 20.19+ or 22.12+
- npm
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### 1. Clone the repository

```bash
git clone https://github.com/NYvenom/VidZo.git
cd VidZo
```

### 2. Set up the backend

```bash
cd backend
npm install
```

In `backend/src/app.js`, set the string passed to `mongoose.connect()` to your own MongoDB connection string. Then start the server:

```bash
npm start
```

The API runs on `http://localhost:8000` by default. Set the `PORT` environment variable to change it.

### 3. Set up the frontend

In `frontend/src/environment.js`, point the app at your local backend:

```js
let IS_PROD = false;
```

Then, in a second terminal from the project root:

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite (usually `http://localhost:5173`).

## Usage

1. Register and sign in, or choose **Join as Guest** on the landing page.
2. Signed-in users enter a meeting code and click **Join**.
3. Enter a display name in the lobby and click **Connect**.
4. Share the meeting URL with others so they can join the same room.

Browsers only allow camera and microphone access on `localhost` or over HTTPS.

## API Reference

Base path: `/api/v1/users`

| Method | Endpoint | Input | Description |
| --- | --- | --- | --- |
| `POST` | `/register` | `name`, `username`, `password` | Create an account |
| `POST` | `/login` | `username`, `password` | Sign in and receive a token |
| `POST` | `/add_to_activity` | `token`, `meeting_code` | Save a meeting to history |
| `GET` | `/get_all_activity` | `token` (query) | Fetch meeting history |

## Socket Events

| Event | Direction | Purpose |
| --- | --- | --- |
| `join-call` | Client → Server | Join a room |
| `user-joined` | Server → Client | Announce a new participant |
| `signal` | Both | Exchange SDP and ICE data |
| `chat-message` | Both | Send and receive chat messages |
| `user-left` | Server → Client | Remove a disconnected participant |

## Known Limitations

- Calls use a mesh topology, so bandwidth and CPU use grow with each participant. It suits small groups.
- Only a STUN server is configured. Connections may fail on restrictive networks without a TURN server.
- Chat messages are held in server memory and are lost when the server restarts.

## Roadmap

- [ ] Move configuration to environment variables
- [ ] Add a TURN server
- [ ] Add token expiry and authentication middleware
- [ ] Persist chat messages
- [ ] Improve the lobby and mobile layouts

## Author

**Yash** · [@NYvenom](https://github.com/NYvenom)
