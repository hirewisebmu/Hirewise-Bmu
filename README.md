# Hirewise

🌟 HireWise – Intelligent Faculty Recruitment & Evaluation System

HireWise is an advanced, AI-assisted faculty recruitment platform designed to transform how universities evaluate, score, and manage faculty applications.
Built with a powerful combination of Node.js, React, Supabase, and ML-driven scoring, this system eliminates manual processing and delivers a streamlined, transparent, and highly efficient hiring workflow.

✨ Key Highlights

🔍 AI-Assisted Evaluation: Automated scoring based on academic background, research output, experience, publications, and more.

📄 Smart Document Handling: Auto-generated reports, document uploads, and structured applicant records.

🧠 ML-Driven Prediction: Uses machine-learning features to predict candidate suitability and rank applicants.

🛠️ Complete Admin Portal: Review applications, filter by department, view reports, check ML predictions, and manage candidate data.

📝 User-Friendly Applicant Portal: Intuitive UI for candidate registration, login, and application submission.

HireWise brings accuracy, speed, and intelligence to the recruitment process—making faculty hiring modern, fair, and data-driven.

🏛️ System Architecture
🖥️ Frontend – Applicant & Admin Panels

Built using React + Vite

Clean, responsive UI

Applicant dashboards

Admin dashboards for ranking & reviewing

File uploads (CV, teaching & research statements, publications)

⚙️ Backend – API & Processing Core

Node.js + Express

Supabase (database + secure storage)

Intelligent scoring engine

ML prediction module

Document generation service (PDF/HTML)

🗄️ Database

Supabase (PostgreSQL)

Secure document bucket

Tables for applications, experience, research info, ML logs, etc.

📂 Project Directory Structure
root/
│
├── server/               # Backend API + ML + scoring engine
│   ├── routes/           # Authentication, documents, ML, applications
│   ├── services/         # Business logic (scoring, ML, report creation)
│   ├── config/           # DB + caching configurations
│   └── server.js         # Main API entry point
│
└── hirewise/             # Frontend React/Vite application
    ├── src/pages/        # User and admin pages
    ├── src/components/   # Reusable UI components
    └── vite.config.js    # Development & build setup

🚀 Getting Started (Run Locally)

Follow these steps to run HireWise on your local system.

1️⃣ Clone the Repository
git clone <your-repository-url>
cd <project-folder>

🖧 2️⃣ Start the Backend (Server)
Navigate to the server folder:
cd server

Install dependencies:
npm install

Start the backend:
npm run dev


🌐 The backend will run at:
http://localhost:5000

🖥️ 3️⃣ Start the Frontend (HireWise UI)

Open a new terminal window:

Navigate to frontend folder:
cd hirewise

Install dependencies:
npm install

Run the development server:
npm run dev


🌐 The frontend will run at:
http://localhost:5173

🔑 Environment Configuration

Create a .env file inside the server folder with:

SUPABASE_URL=
SUPABASE_SERVICE_KEY=
JWT_SECRET=


For the frontend (hirewise/.env if required):

VITE_SUPABASE_URL=
VITE_SUPABASE_KEY=

🧠 Core Functionalities
🔹 1. Automated Application Scoring

The system assigns scores based on:

Educational qualifications

University tier

Research output (Scopus, conference papers)

Teaching & research experience

Publications

Career progression indicators

🔹 2. Machine Learning Predictions

Predicts:

Candidate performance

Suitability category

Confidence level

Feature contribution

🔹 3. Document Management

CV, research statements, teaching statements

Auto-generated detailed applicant reports

Secure storage via Supabase

🔹 4. Admin Review Tools

Candidate ranking lists

Department-level filters

Application preview

ML prediction logs

📞 Support & Contribution

If you wish to extend features, add ML models, or integrate new scoring mechanisms, feel free to contribute or reach out to the maintainers.
