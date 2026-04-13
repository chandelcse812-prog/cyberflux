# AI-Powered Corporate Credit Intelligence Platform

An MVP web application for an AI-Powered Corporate Credit Intelligence Platform. The platform allows users to upload financial documents (PDF/CSV/text), extracts the text, and leverages the OpenAI API to evaluate credit risk, generate insights, and produce an explainable credit report.

## Folder Structure

```
Cyberflux 3.0/
├── backend/                  # Node.js + Express + Multer backend
│   ├── .env                  # Environment variables (OpenAI API key)
│   ├── package.json          # Backend dependencies
│   ├── server.js             # Main API application logic (Uploads, Parsing, AI Call)
│   └── uploads/              # Temporary file storage for uploaded documents
├── frontend/                 # React + Vite + Tailwind CSS frontend
│   ├── package.json          # Frontend dependencies
│   ├── public/               # Static assets
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   │   ├── Dashboard.jsx     # Displays analysis results with charts
│   │   │   ├── Navbar.jsx        # Top navigation bar
│   │   │   └── UploadSection.jsx # Drag-and-drop file upload logic
│   │   ├── App.jsx           # Main application shell and state management
│   │   ├── App.css           # Additional specific CSS styling
│   │   ├── index.css         # Tailwind directives and global styles
│   │   └── main.jsx          # React DOM mounting
└── README.md                 # Project instructions
```

## Setup & Run Instructions

This project runs as two separate parts: a backend server and a frontend development server.

### 1. Backend Setup
1. CD into the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Add your OpenAI API key to the `.env` file!
   ```bash
   # In backend/.env
   PORT=5000
   OPENAI_API_KEY="sk-your-real-api-key-here"
   ```
4. Start the server (it will run on http://localhost:5000):
   ```bash
   node server.js
   ```

### 2. Frontend Setup
1. Open a **new terminal tab** and CD into the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
4. Open the frontend in your browser (usually http://localhost:5173).

## Features Implemented
* Modern, responsive fintech UI using Tailwind CSS and glassmorphism.
* Drag-and-drop file upload feature using `react-dropzone`.
* Express API accepting multi-part file uploads using `multer`.
* Automatic `pdf-parse` extraction to extract text content.
* Integrated OpenAI API calls configured to enforce JSON structured outputs.
* Interactive `Chart.js` components (Doughnut score chart and Bar charts).
* Clean state and loading management with a mock "Demo Data" fallback if an API key is not ready.
