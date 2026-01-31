# 🍽️ Recipe Finder

A full-stack **Recipe Finder** web application that allows users to search recipes, register/login securely, and explore food ideas using a modern tech stack.

---

## 🚀 Features

- 🔍 Search recipes
- 👤 User registration & login
- 🔐 Secure authentication using JWT
- 🗄️ MySQL database integration
- ⚡ Fast frontend with Vite + React
- 🎨 Responsive UI with Tailwind CSS

---

## 🛠️ Tech Stack

### Frontend
- React
- Vite
- TypeScript
- Tailwind CSS

### Backend
- Node.js
- Express.js
- MySQL
- JWT Authentication
- bcrypt

---

## 📂 Project Structure

recipe_finder/
│
├── backend/
│ ├── server.js # Express server entry point
│ ├── db/
│ │ └── db.js # MySQL connection
│ ├── routes/
│ │ └── auth.js # Auth routes (register/login)
│ ├── controllers/
│ │ └── authController.js # Auth logic
│ ├── middleware/
│ │ └── authMiddleware.js # JWT verification
│ ├── .env.example # Environment variables sample
│ ├── package.json
│ └── package-lock.json
│
├── src/ # Frontend source
│ ├── components/
│ ├── pages/
│ ├── services/ # API calls
│ ├── App.tsx
│ └── main.tsx
│
├── public/
├── index.html
├── package.json
├── package-lock.json
├── tailwind.config.js
├── vite.config.ts
├── .gitignore
└── README.md



---

## ⚙️ Setup Instructions (Local)

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/recipe_finder.git
cd recipe_finder
2️⃣ MySQL Database Setup
sql
Copy code
CREATE DATABASE recipe_finder;
USE recipe_finder;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
3️⃣ Backend Setup

cd backend
npm install
Create .env file:

env

DB_HOST=localhost
DB_USER=root
DB_PASS=your_password
DB_NAME=recipe_finder
JWT_SECRET=your_jwt_secret
Run backend:


node server.js
Backend runs on:


http://localhost:5000
4️⃣ Frontend Setup
Open a new terminal:


npm install
npm run dev
Frontend runs on:


http://localhost:5173
🔐 Authentication Flow
Passwords are hashed using bcrypt

JWT is generated on login

Protected routes verify JWT token

