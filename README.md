# 🐾 Cookie — Animal Care Platform

A full-stack web application designed to streamline animal care services with modern technologies, AI integration, and scalable architecture.

---

## 🎥 Demo & Walkthrough

* **Walkthrough Video:**
  https://drive.google.com/file/d/1CwwSdzwHvaB_cGlb8uFPqjcZvkcoIJB1/view?usp=sharing

---

## 🚀 Tech Stack

| Layer              | Technology         |
| ------------------ | ------------------ |
| **Frontend**       | Vite + React       |
| **Backend**        | Node.js + Express  |
| **Database**       | MongoDB            |
| **Authentication** | JWT + Google OAuth |
| **Cloud Storage**  | AWS S3             |
| **AI Integration** | OpenAI             |
| **Maps**           | Google Maps API    |

---

## 📁 Project Structure

```
root/
├── backend/
└── frontend/
```

---

## ⚙️ Backend Setup

### 1. Install Dependencies

```bash
cd backend
npm install
```

### 2. Configure Environment Variables

Create a `.env` file inside the `backend/` directory:

```
# Server Configuration
PORT=
NODE_ENV=
CLIENT_URL=

# Database
MONGODB_URI=

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# JWT
JWT_SECRET=
JWT_EXPIRES_IN=

# AWS S3
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_S3_BUCKET=

# AI Integration
AI_PROVIDER=openai
OPENAI_API_KEY=

# Google Maps
GOOGLE_MAPS_API_KEY=
```

### 3. Run Backend

```bash
npm run dev
```

---

## 🎨 Frontend Setup

### 1. Install Dependencies

```bash
cd frontend
npm install
```

### 2. Configure Environment Variables

Create a `.env` file inside the `frontend/` directory:

```
VITE_API_BASE_URL=
VITE_GOOGLE_MAPS_API_KEY=
VITE_GOOGLE_OAUTH_CLIENT_ID=
```

### 3. Run Frontend

```bash
npm run dev
```

The application will be available at:
👉 http://localhost:5173

---

## ✨ Features

* 🔐 Secure JWT-based authentication
* 🌐 Google OAuth login
* 🤖 AI-powered features using OpenAI
* 📦 File uploads via AWS S3
* 📍 Location integration using Google Maps
* 🧱 Scalable and modular architecture

---

## ⚠️ Important Notes

* Ensure MongoDB is running (local or MongoDB Atlas)
* Configure Google OAuth redirect URIs correctly
* Do **not** commit `.env` files to version control
* Rotate API keys immediately if exposed

---

## 🧠 Future Improvements

* Docker containerization
* CI/CD pipeline integration
* Role-based access control (RBAC)
* Real-time notifications

---

## 📌 Final Note

This project demonstrates a production-ready full-stack architecture integrating authentication, cloud storage, AI services, and geolocation features.

---
