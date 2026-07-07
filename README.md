# Cognix - AI-Powered Interview Preparation Platform

Cognix is a modern, full-stack web application designed to help developers ace their technical interviews. Built using the MERN stack (MongoDB, Express, React, Node.js) and powered by the Google Gemini API, Cognix generates highly tailored, role-specific interview questions, detailed answers, and deep conceptual explanations to match the user's target job and experience level.

## 🚀 Key Features

*   **🔒 Secure Authentication:** Stateless JWT-based authentication for user registration and logins with secure password hashing via `bcryptjs`.
*   **🎯 Role-Specific Sessions:** Customize interview sessions by specifying target role, years of experience, and key topics of interest.
*   **🧠 AI-Powered Question & Answer Generation:** Real-time generation of advanced technical questions and code-embedded model answers tailored to your parameters.
*   **💡 Dynamic Concept Explanations:** Deep-dive explanations on any question with a single click, summarizing core topics for easy comprehension.
*   **📌 Pin & Prioritize:** Mark critical questions for immediate attention and organize your personal revision list.
*   **📝 Interactive Personal Notes:** Add and persist custom notes on questions for targeted study sessions.
*   **🖼️ Profile Management:** Customize user profiles, featuring local image uploading filtered securely via Multer.
*   **📱 Modern Responsive UI:** A clutter-free, responsive accordion-based user experience built with React, Vite, and Tailwind CSS.

---

## 🛠️ Technology Stack

*   **Frontend:** React.js, Vite, Tailwind CSS, React Router, Framer Motion, Axios, Lucide Icons, React Syntax Highlighter.
*   **Backend:** Node.js, Express.js, Multer (local file storage).
*   **Database & ODM:** MongoDB, Mongoose.
*   **Authentication & Security:** JSON Web Tokens (JWT), `bcryptjs` password hashing.
*   **AI Engine:** Google Gemini API (`gemini-2.0-flash-lite` via `@google/genai` and `@google/generative-ai`).

---

## 📸 User Interface Screenshots

### 1. Landing Page
![Landing Page](./InterviewPrepAI_Screenshots/MainPage.png)

### 2. Sign Up & Authentication
![Sign Up](./InterviewPrepAI_Screenshots/Signup.png)
![Login](./InterviewPrepAI_Screenshots/Login.png)

### 3. User Dashboard
![Dashboard](./InterviewPrepAI_Screenshots/Dashboard.png)

### 4. Custom Mock Interview Session Setup
![Session Creation](./InterviewPrepAI_Screenshots/SessionCreation.png)

### 5. Interactive Q&A & Concept Breakdowns
![AI Q&A](./InterviewPrepAI_Screenshots/AIGeneratedQ%26A.png)

---

## 📦 Directory Structure

```
Cognix/
├── backend/                  # Express API Server
│   ├── config/               # Database Connection Settings
│   ├── controllers/          # Business logic handlers (AI, Auth, Session, Questions)
│   ├── middlewares/          # JWT authorization and Multer file upload filters
│   ├── models/               # Mongoose Schemas (User, Session, Question)
│   ├── routes/               # Express REST Endpoint Mappings
│   ├── utils/                # Prompts for Google Gemini model calls
│   └── uploads/              # Local storage folder for profile images
│
└── frontend/
    └── interview-prep-ai/    # React SPA client
        ├── public/           # Static asset assets
        └── src/
            ├── assets/       # Branding and local images
            ├── components/   # Modular layouts (Navbar, Cards, Modals)
            ├── context/      # Context providers (User auth states)
            ├── pages/        # Core views (Landing, Dashboard, InterviewPrep)
            └── utils/        # API Paths and static copy data
```

---

## ⚙️ Installation & Setup Guide

Ensure you have **Node.js** and **MongoDB** installed.

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/Cognix.git
cd Cognix
```

### 2. Backend Setup
1. Navigate to the `backend/` directory:
   ```bash
   cd backend
   ```
2. Install the server-side dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the root of the `backend/` folder and populate it with the following:
   ```env
   PORT=8000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_signing_key
   GEMINI_API_KEY=your_google_gemini_api_key
   ```
4. Start the backend development server:
   ```bash
   npm run dev
   ```
   *The backend will be running at `http://localhost:8000` (or the PORT defined in `.env`).*

### 3. Frontend Setup
1. Navigate to the frontend app directory:
   ```bash
   cd ../frontend/interview-prep-ai
   ```
2. Install the client-side dependencies:
   ```bash
   npm install
   ```
3. **Configure API URL:** Open `src/utils/apiPaths.js` and set the `BASE_URL` to your local running backend port:
   ```javascript
   export const BASE_URL = "http://localhost:8000"; // Local backend development server
   ```
4. Start the Vite React development server:
   ```bash
   npm run dev
   ```
   *Open `http://localhost:5173` in your browser.*

---

## 🔌 API Documentation

### 🔑 Authentication (`/api/auth`)
*   `POST /register` - Register a new user account.
*   `POST /login` - Authenticate credentials and return JWT.
*   `GET /profile` - Retrieve authenticated user info (Private).
*   `POST /upload-image` - Upload profile image locally (Private).

### 🗂️ Interview Sessions (`/api/sessions`)
*   `POST /create` - Save a generated session and linked questions (Private).
*   `GET /my-sessions` - Retrieve all sessions created by the user (Private).
*   `GET /:id` - Get a detailed session record populated with questions (Private).
*   `DELETE /:id` - Cascade-delete a session and its questions (Private).

### ❓ Question Management (`/api/questions`)
*   `POST /add` - Add manually/extra questions to an active session (Private).
*   `POST /:id/pin` - Toggle the pin status for revision prioritization (Private).
*   `POST /:id/note` - Update or add personal study notes to a question (Private).

### 🤖 Generative AI (`/api/ai`)
*   `POST /generate-questions` - Call Google Gemini to build mock questions & answers (Private).
*   `POST /generate-explanation` - Call Google Gemini to explain a chosen question conceptually (Private).

---

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.
