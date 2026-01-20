# 🎥 Social Media MERN — Viral-Level Full Stack App

A fully-featured social media platform built with **MERN + Socket.IO** inspired by modern apps like Instagram, focusing on **reels, stories, real-time chat, notifications and interactive user engagement**.

Live deployment instructions are included (Bonus 🎁).

---

## 💻 What’s inside this Viral-Level Project?

### 🚀 Core Features
- 🎬 **Reels Feature** — Vertical video feed like Instagram Shorts
- 💬 **Real-Time Chat** with Socket.IO
- 📸 **Stories System** — Auto-expiring in 24 hours
- ❤️ **Like, Comment & Post**
- 🔔 **Live Notifications** (Follow / Like / Comment / Message)
- 🧍‍♂️ **Follow / Unfollow system**
- 👤 **User Profile Page & Activity Feed**
- 📱 **Clean & Fully Responsive UI** (Tailwind CSS)
- 🔐 **JWT Authentication & Refresh Tokens**
- 🗃 **MongoDB Database with Mongoose**
- ☁️ **Cloudinary Uploads (Images + Videos)**
- 🔄 **Real-time status & online presence**
- 🛣 **Protected Backend Routes**
- 🎁 **Bonus: Full Deployment Guide (Cloud + Client + Server)**

---

## 🏗 Tech Stack

### **Frontend**
- React.js
- Tailwind CSS
- Axios
- React Query (optional)
- Zustand / Context API for global state
- Socket.IO Client

### **Backend**
- Node.js + Express.js
- MongoDB + Mongoose
- Socket.IO
- JSON Web Tokens (JWT)
- Cloudinary SDK
- Multer / Direct Upload Streaming

---
## 🧩 System Architecture
Client (React + Tailwind)
|
| Axios REST + WebSockets
|
Backend (Express + Socket.IO)
|
| ORM
|
Database (MongoDB)
|
Optional: Cloudinary (Media Storage)

---

## 🔐 Authentication Flow

- Register → Login → Get Access Token
- Refresh tokens for persistent sessions
- Protected routes for feed, chat and stories

---

## 📁 Folder Structure (Suggested)

📦 Social-Media-MERN
┣ 📂 client
┃ ┣ src/
┃ ┗ package.json
┣ 📂 server
┃ ┣ controllers/
┃ ┣ models/
┃ ┣ routes/
┃ ┣ utils/
┃ ┗ index.js
┗ README.md

---

## ⚙️ Environment Variables (Example)

Create `.env` on backend:

MONGODB_URI=
JWT_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

---
 🏃‍♂️ Run Locally

 Install dependencies

Frontend:

cd client
npm install


Backend:

cd server
npm install
 Start dev servers

Frontend:

npm run dev


Backend:

npm start



