# 🛡️ DisasterReady Edu — Natural Disaster Preparedness & Response Education System

A full-stack web application designed to educate citizens and students on disaster preparedness, provide interactive **Before / During / After** emergency response protocols, track personalized emergency go-bag supplies, and evaluate readiness through scenario-based assessments.

Built with **React, Node.js, Express, and MySQL**.

---

## ✨ Key Features

- **Role-Based Authentication (JWT & Bcrypt):**
  - **Learners (Citizens / Students):** Access disaster training modules, track personal emergency kit checklists, attempt readiness quizzes, and view localized emergency alerts.
  - **Admins (Disaster Coordinators):** Create/delete disaster modules, add quiz questions, and broadcast or deactivate severity-coded regional alerts.
- **Structured Disaster Protocols (`Before / During / After`):**
  - Categorized guides for **Earthquake, Flood, Cyclone, Fire, and Landslide** hazards stored using MySQL native `JSON` arrays.
  - Interactive step-by-step review checkboxes and print-ready formatting (`@media print`) for offline emergency reference.
- **Interactive Emergency Go-Bag Checklist:**
  - Automatically seeds 8 essential survival items upon user registration via a MySQL transaction.
  - Supports toggling packed status, adding custom supplies, and real-time completion percentage tracking.
- **Server-Side Graded Quizzes & Readiness Index:**
  - Evaluates answers securely on the backend without exposing correct answers to the client.
  - Calculates an **Overall Readiness Index** on the dashboard combining **Quiz Average (60% weight)** and **Emergency Kit Completion (40% weight)**.
- **Live Regional Alert Banner & SOS Directory:**
  - Displays active alerts filtered by user region (`Critical`, `Severe`, `Moderate`, `Low`) alongside one-tap emergency helpline numbers (`112`, `1078`, `101`, `108`).

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, React Router v6, HTML5, CSS3, JavaScript (ES6+), Vite |
| **Backend** | Node.js, Express.js, JSON Web Tokens (JWT), bcryptjs, CORS |
| **Database** | MySQL 8.0 (`mysql2/promise` connection pool) |

---

## 📁 Project Structure

```text
disaster-preparedness-system/
├── backend/
│   ├── config/
│   │   └── db.js                 # MySQL connection pool & startup check
│   ├── middleware/
│   │   └── authMiddleware.js     # JWT verification (protect) & admin guard (adminOnly)
│   ├── routes/
│   │   ├── authRoutes.js         # Registration (with checklist seeding) & Login
│   │   ├── moduleRoutes.js       # CRUD for disaster guides & emergency alerts
│   │   ├── quizRoutes.js         # Quiz questions, server-side grading & history
│   │   └── checklistRoutes.js    # Personalized emergency kit CRUD & toggle
│   ├── .env                      # Environment variables (ignored in Git)
│   ├── package.json
│   └── server.js                 # Express server entry point
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── AlertBanner.jsx   # Live severity-coded regional alert banner
│   │   │   ├── ChecklistCard.jsx # Interactive emergency go-bag tracker
│   │   │   └── Navbar.jsx        # Role-aware navigation bar
│   │   ├── pages/
│   │   │   ├── Login.jsx         # Authentication & role-based registration
│   │   │   ├── Dashboard.jsx     # Readiness Index, modules, history & SOS numbers
│   │   │   ├── ModuleDetail.jsx  # Before / During / After interactive protocol tabs
│   │   │   ├── QuizPage.jsx      # Assessment UI & post-submission answer review
│   │   │   └── AdminPanel.jsx    # Coordinator controls for modules, quizzes & alerts
│   │   ├── App.jsx               # Protected & Admin route definitions
│   │   └── App.css               # Global styles & print media rules
│   └── package.json
└── README.md






Bash
git clone [https://github.com/](https://github.com/)<your-username>/disaster-preparedness-system.git
cd disaster-preparedness-system



SQL
CREATE DATABASE IF NOT EXISTS disaster_edu_db;
USE disaster_edu_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('learner', 'admin') DEFAULT 'learner',
    region VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE disaster_modules (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    category ENUM('Earthquake', 'Flood', 'Cyclone', 'Fire', 'Landslide') NOT NULL,
    before_steps JSON NOT NULL,
    during_steps JSON NOT NULL,
    after_steps JSON NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE quiz_questions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    module_id INT NOT NULL,
    question_text TEXT NOT NULL,
    options JSON NOT NULL,
    correct_option_index INT NOT NULL,
    FOREIGN KEY (module_id) REFERENCES disaster_modules(id) ON DELETE CASCADE
);

CREATE TABLE quiz_attempts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    module_id INT NOT NULL,
    score INT NOT NULL,
    total_questions INT NOT NULL,
    attempted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (module_id) REFERENCES disaster_modules(id) ON DELETE CASCADE
);

CREATE TABLE user_checklists (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    item_name VARCHAR(100) NOT NULL,
    is_packed BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE emergency_alerts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    region VARCHAR(100) NOT NULL,
    severity ENUM('Low', 'Moderate', 'Severe', 'Critical') NOT NULL,
    message TEXT NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);


Setup & Run the Backend---
cd backend
npm install



Create a .env file inside backend/:

Code snippet
PORT=5000
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_root_password
DB_NAME=disaster_edu_db
JWT_SECRET=disaster_prep_edu_secret_key_2026



Express server:--------

Bash
npm run dev


etup & Run the Frontend

Bash
cd frontend
npm install
npm run dev
