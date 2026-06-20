# 💬 Connectify – Realtime Chat Application

A modern, full-stack realtime messaging platform built with the **MERN Stack** and **Socket.io**, enabling instant communication, user authentication, profile management, image sharing, and online presence tracking.

---

## ✨ Features

### 🔐 Authentication & Security

* JWT-based authentication
* Secure password hashing using BcryptJS
* Protected routes and middleware
* Persistent login sessions

### 💬 Realtime Messaging

* Instant one-to-one messaging
* Live message delivery with Socket.io
* Online/offline user status
* Real-time conversation updates

### 👤 User Management

* User registration and login
* Profile image upload
* Update user information
* Dynamic user sidebar

### 📸 Media Support

* Cloudinary image storage
* Profile picture uploads
* Multer-based file handling

### 🎨 Modern UI/UX

* Responsive design for all devices
* Tailwind CSS styling
* Emoji picker integration
* Clean and intuitive interface

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Vite
* Redux Toolkit
* React Router DOM
* Tailwind CSS
* Socket.io Client
* Emoji Picker React

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* Socket.io
* JWT Authentication
* BcryptJS
* Multer
* Cloudinary

---

## 📁 Project Structure

```bash
Realtime-Chat-App/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── socket/
│   └── index.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── customHooks/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   └── vite.config.js
│
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

* Node.js (v16+)
* npm (v8+)
* MongoDB Atlas Account
* Cloudinary Account

---

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/realtime-chat-app.git

cd realtime-chat-app
```

---

### 2️⃣ Install Dependencies

Install frontend and backend dependencies together:

```bash
npm run install-all
```

---



### 4️⃣ Start Development Server

```bash
npm run dev
```

Frontend:

```bash
http://localhost:5173
```

Backend:

```bash
http://localhost:8000
```

---

## 📡 API Endpoints

### Authentication

| Method | Endpoint         | Description   |
| ------ | ---------------- | ------------- |
| POST   | /api/auth/signup | Register User |
| POST   | /api/auth/login  | Login User    |
| POST   | /api/auth/logout | Logout User   |

### Users

| Method | Endpoint                | Description         |
| ------ | ----------------------- | ------------------- |
| GET    | /api/user/sidebarUsers  | Fetch Sidebar Users |
| PUT    | /api/user/updateProfile | Update Profile      |

### Messages

| Method | Endpoint              | Description        |
| ------ | --------------------- | ------------------ |
| GET    | /api/message/:id      | Fetch Conversation |
| POST   | /api/message/send/:id | Send Message       |

---

## 🔒 MongoDB Atlas Setup

If you encounter a database connection error:

1. Open MongoDB Atlas Dashboard.
2. Navigate to **Security → Network Access**.
3. Add your current IP address.
4. Alternatively, allow access from anywhere:

```text
0.0.0.0/0
```

5. Wait a few minutes for changes to become active.

---

## 📈 Future Enhancements

* Group Chats
* Message Reactions
* Read Receipts
* Voice Messages
* Video Calling
* Push Notifications
* Message Search
* Dark Mode

---

## 👨‍💻 Author

**Abhishek Verma**

* Full Stack Developer
* MERN Stack Enthusiast
* DSA & Problem Solving

---

## ⭐ Support

If you found this project helpful:

⭐ Star the repository

🍴 Fork the repository

📢 Share with others
