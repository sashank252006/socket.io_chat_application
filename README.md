# 💬 FastChat

A real-time full-stack chat application built with the **MERN** stack (MongoDB, Express, React, Node.js) and **Socket.IO** for live messaging. Features include user authentication, image sharing via Cloudinary, and real-time online presence indicators.

---

## 🚀 Tech Stack

| Layer     | Technology                              |
|-----------|-----------------------------------------|
| Frontend  | React 19, Vite, TailwindCSS, Socket.IO Client |
| Backend   | Node.js, Express 5, Socket.IO           |
| Database  | MongoDB Atlas (via Mongoose)            |
| Auth      | JWT (JSON Web Tokens), bcryptjs         |
| Media     | Cloudinary                              |

---

## ✨ Features

- 🔐 User sign up & login with JWT authentication
- 💬 Real-time messaging powered by Socket.IO
- 🟢 Online user presence indicators
- 🖼️ Image sharing via Cloudinary
- 👤 User profile with avatar support
- 📱 Responsive UI

---

## 📁 Project Structure

```
chat app MERN/
├── client/         # React frontend (Vite)
└── server/         # Node.js + Express backend
```

---

## ⚙️ Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v18 or higher)
- [npm](https://www.npmjs.com/)
- A [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) account
- A [Cloudinary](https://cloudinary.com/) account

---

## 🛠️ Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/fastchat.git
cd fastchat
```

---

### 2. Configure the Backend

Navigate to the `server` folder and create a `.env` file:

```bash
cd server
```

Create a `.env` file with the following variables:

```env
PORT=5001
MONGODB_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Install backend dependencies:

```bash
npm install
```

---

### 3. Configure the Frontend

Navigate to the `client` folder and create a `.env` file:

```bash
cd ../client
```

Create a `.env` file:

```env
VITE_BACKEND_URL=http://localhost:5001
```

Install frontend dependencies:

```bash
npm install
```

---

## ▶️ Running the App

You need **two terminals** — one for the backend, one for the frontend.

### Terminal 1 — Start the Backend

```bash
cd server
npm run server
```

> The backend will start on **http://localhost:5001**

### Terminal 2 — Start the Frontend

```bash
cd client
npm run dev
```

> The frontend will start on **http://localhost:5173**

---

## 🌐 API Endpoints

| Method | Endpoint                        | Description              |
|--------|---------------------------------|--------------------------|
| GET    | `/api/status`                   | Health check             |
| POST   | `/api/auth/signup`              | Register a new user      |
| POST   | `/api/auth/login`               | Login                    |
| GET    | `/api/auth/check`               | Check auth status        |
| PUT    | `/api/auth/update-profile`      | Update user profile      |
| GET    | `/api/messages/users`           | Get all users            |
| GET    | `/api/messages/:userId`         | Get messages with a user |
| POST   | `/api/messages/send/:userId`    | Send a message           |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
