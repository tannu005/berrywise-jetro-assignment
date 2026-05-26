# Berrywise Jetro Assignment - AI Recruitment Pipeline

Welcome to my submission for the Berrywise full-stack engineering role. 

This repository contains an **AI-Powered Recruitment Pipeline** designed to automate candidate evaluation. More importantly, it demonstrates a deep integration with the **Jetro AI-native workspace**, which I used as my core development environment to map out, analyze, and monitor the product architecture.

## 🧰 Jetro Workspace Integration

As an AI-first firm, I understand Berrywise relies heavily on Jetro. I have tailored this project to showcase how Jetro can be utilized *during* the development process to solve real-world engineering problems end-to-end.

When you open this project in Jetro, you will find a highly customized `.jetro` workspace containing:
1. **Interactive Architecture Canvas:** A complete visual layout of the backend services and API routes, mapped directly to the underlying source code.
2. **Live KPI Dashboard:** Custom HTML frames bound to local Python scripts (`refresh_kpis.py`) that stream real-time database metrics (like active jobs and pending candidates) directly onto the canvas.
3. **Candidate Rankings:** A live-updating data table frame displaying real-time AI evaluation scores pulled directly from the local SQLite database.

## 🚀 The Product: AI Recruitment Pipeline

The core product is a full-stack web application designed to help recruiters process, evaluate, and rank candidates automatically.

### Features
- **Role-Based Job Postings:** Recruiters can define job requirements, technical skills, and company culture values.
- **Automated Resume Parsing:** Upload candidate PDFs, which are immediately parsed and prepared for evaluation.
- **AI Evaluation Engine:** Simulates a multi-dimensional AI scoring system that evaluates candidates across 4 vectors: Technical Skills, Experience Alignment, Culture Fit, and Risk Assessment.
- **Real-time WebSockets:** Live UI updates via Socket.IO whenever an AI evaluation finishes in the background.

### Tech Stack
- **Backend:** Node.js, Express, SQLite3, Socket.IO
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, GSAP (Animations)
- **Workspace:** Jetro Extension

## 🛠️ How to Run Locally

Because this application utilizes a local SQLite database and WebSockets, it is designed to be evaluated **locally** (perfect for the Jetro environment).

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start the Application (Frontend + Backend concurrently)**
   ```bash
   npm start
   ```

3. **Access the App**
   Open your browser and navigate to `http://localhost:5173`

*(Note: The database `recruitment.db` will be automatically generated in the backend folder upon your first request).*
