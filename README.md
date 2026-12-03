# 🎥 Video Conferencing Application

A full-stack Zoom-style video conferencing platform built using the **MERN stack**, featuring secure authentication and real-time peer-to-peer video communication powered by **WebRTC**.

> Users can sign up, log in, create or join meetings using a meeting code, and communicate through high-quality video and audio calls directly between browsers.

---

## 🚀 Live Demo

🌐 **Application:** https://video-call-t88x.onrender.com

> **Note:** The application is hosted on Render's free tier. The backend may take **30–50 seconds** to wake up on the first request.

---

## 📂 GitHub Repository

https://github.com/venkat-labs/Video-Call

---

# ✨ Features

- 🔐 User Authentication (JWT)
- 👤 User Registration & Login
- 🎥 Real-time Video & Audio Calling
- 🤝 Join Meetings Using Meeting Codes
- ⚡ Peer-to-Peer Media Streaming using WebRTC
- 📡 Socket.io Signaling Server
- 📝 Meeting History Storage
- 💾 MongoDB Database Integration
- 📱 Responsive User Interface

---

# 🛠 Tech Stack

### Frontend
- React.js
- React Router
- CSS

### Backend
- Node.js
- Express.js

### Real-Time Communication
- WebRTC
- Socket.io

### Database
- MongoDB
- Mongoose

### Authentication
- JWT (JSON Web Tokens)
- bcrypt

---

# 🏗 Architecture

```
                +------------------+
                |   React Client   |
                +--------+---------+
                         |
                    HTTP / REST
                         |
                +--------v---------+
                | Express Backend  |
                +--------+---------+
                         |
                    MongoDB
                         |
          Stores Users & Meeting History

-------------------------------------------------

       Socket.io Signaling Server
                |
     Exchange SDP & ICE Candidates
                |
      Browser A <---- WebRTC ----> Browser B
             (Peer-to-Peer Media)
```

### How it Works

Unlike traditional streaming platforms, the backend **does not transmit video or audio**.

The communication flow is:

1. User logs in.
2. User creates or joins a meeting.
3. Socket.io exchanges signaling information between participants.
4. Browsers exchange:
   - Session Description Protocol (SDP)
   - ICE Candidates
5. A direct WebRTC peer-to-peer connection is established.
6. Audio and video streams travel directly between browsers.

The server simply helps peers discover each other and establish the connection before stepping aside.

---

# 📂 Project Structure

```
Video-Call/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── socket/
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

# ⚙ Installation

## Clone the repository

```bash
git clone https://github.com/venkat-labs/Video-Call.git

cd Video-Call
```

---

## Backend Setup

```bash
cd backend

npm install
```

Create a `.env` file:

```env
PORT=5000

MONGO_URI=your_mongodb_connection

JWT_SECRET=your_secret_key
```

Run the backend:

```bash
npm start
```

---

## Frontend Setup

```bash
cd frontend

npm install

npm start
```

The application will start on:

```
http://localhost:3000
```

---

# 📚 What I Learned

Building this project gave me practical experience with:

- Full-stack application development
- Designing REST APIs using Express.js
- JWT-based authentication
- MongoDB data modeling
- Real-time communication using Socket.io
- WebRTC signaling
- ICE Candidate exchange
- SDP Offer/Answer negotiation
- Peer-to-peer networking concepts
- Managing React application state
- Deploying full-stack applications

The biggest takeaway was understanding **how WebRTC actually works**.

Many people assume the server streams the video. In reality, the server only facilitates the initial connection by exchanging signaling information. Once the connection is established, the browsers communicate directly, resulting in lower latency and reduced server bandwidth usage.

---

# 🔮 Future Improvements

- Screen Sharing
- Group Video Calls
- Chat During Meetings
- File Sharing
- Meeting Recording
- Virtual Backgrounds
- Waiting Room
- Host Controls
- Mute All Participants
- Mobile Optimization

---

# 👨‍💻 Author

**Venkatesh Murugan**

Final-year Electronics & Communication Engineering student passionate about:

- Full-Stack Development
- MERN Stack
- DevOps
- Software Engineering

📌 Open to Software Engineering opportunities.

GitHub: https://github.com/venkat-labs

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!

It helps others discover the project and motivates further development.
