# 💬 Group Chat

> A real-time group chat application built with **Node.js**, **Express**, and **Socket.io**. Multiple users can join a shared chatroom and exchange messages instantly with no page refresh required.

---

## ✨ Features

- ⚡ **Real-time messaging** — Instant message delivery using WebSockets via Socket.io
- 👥 **Multi-user support** — Multiple users can connect and chat simultaneously
- 🌐 **Browser-based** — No installation needed for users, runs directly in the browser
- 🔔 **Join/Leave notifications** — Users are notified when someone enters or exits the chat
- 🎨 **Clean UI** — Simple and responsive interface with HTML & CSS

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Server Framework | Express.js |
| Real-time Communication | Socket.io |
| Frontend | HTML, CSS, JavaScript |
| CI/CD | CircleCI |

---

## 📁 Project Structure

```
Group-Chat/
├── .circleci/          # CircleCI CI/CD configuration
├── public/             # Static assets served to the client
├── server.js           # Express + Socket.io server
├── code.js             # Server-side logic
├── scrip.js            # Client-side socket script
├── index.html          # Main chat UI
├── style.css           # Stylesheet
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) v14 or higher
- npm (comes with Node.js)

---

### 1. Clone the Repository

```bash
git clone https://github.com/RehanKhan1704/Group-Chat.git
cd Group-Chat
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Start the Server

```bash
node server.js
```

### 4. Open in Browser

Visit `http://localhost:3000` in your browser. Open multiple tabs to simulate multiple users chatting in real time.

---

## ⚙️ How It Works

```
Browser (User A)           Browser (User B)
      │                          │
      │── emit('message') ──►    │
      │                    Socket.io Server (Node.js)
      │                          │
      │◄── broadcast to all ─────│
      │                          │
   Receives msg            Receives msg
```

- Each client connects to the server via a WebSocket
- When a user sends a message, the server broadcasts it to **all connected clients** instantly
- Socket.io handles connection management, reconnections, and event-based communication

---

## 🔄 CI/CD

This project uses **CircleCI** for continuous integration. The pipeline is configured via `.circleci/config.yml` and runs automatically on every push.

---

## 👤 Author

**Khan Rehan Majibullah**
- GitHub: [@RehanKhan1704](https://github.com/RehanKhan1704)

---

## 📜 References

- [Socket.io Documentation](https://socket.io/docs/v4/)
- [Express.js Documentation](https://expressjs.com/)
- [Node.js Documentation](https://nodejs.org/en/docs/)
- [CircleCI Documentation](https://circleci.com/docs/)
