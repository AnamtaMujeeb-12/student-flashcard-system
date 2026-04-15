# 🎓 Student Flashcard System

A full-stack student flashcard system built with Node.js and Express, featuring JWT-based authentication and image uploads using Multer, with data stored using the file system and displayed as flashcards on the frontend.

---

## 🚀 Features

- 🔐 JWT Authentication (secure routes)
- 📸 Image Upload using Multer
- 📂 File System Storage (JSON-based)
- 🧾 REST API (CRUD operations)
- 🎴 Dynamic Flashcard UI (frontend)

---

## 🛠️ Tech Stack

- Backend: Node.js, Express.js
- Authentication: JSON Web Token (JWT)
- File Upload: Multer
- Storage: File System (`students.json`)
- Frontend: HTML, CSS, JavaScript

---

## 📁 Project Structure
Student_profile_card/
│
├── middleware/
│ └── auth.js
├── uploads/ (ignored in Git)
├── server.js
├── students.json
├── index.html
├── package.json
└── .gitignore


---

## ⚙️ Installation & Setup
1. Clone the repository:
```bash
git clone <your-repo-link>
cd student-flashcard-system

2. Install dependencies:
npm install

3. Start the server:
node server.js

4. Open frontend:
Open index.html in browser

## 📌 Note
This project demonstrates backend concepts such as authentication, file handling, and API design.