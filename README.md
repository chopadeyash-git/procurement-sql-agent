# Procurement Intelligence SQL Agent

An AI-powered natural language interface for querying and analyzing procurement data using FastAPI, PostgreSQL, Google Gemini, and a responsive web frontend.

## 🚀 Features

- **Natural Language SQL Generation**: Translate natural language queries into safe SQL queries using Google Gemini API.
- **SQL Guardrails**: Built-in guardrails to ensure generated SQL is read-only and safe.
- **FastAPI Backend**: High-performance backend API with CORS support and database health checks.
- **Web Frontend**: Interactive user interface to execute queries and visualize procurement insights.

## 📁 Repository Structure

```
procurement-sql-agent/
├── backend/
│   ├── routes/              # API route definitions
│   ├── database.py          # SQLAlchemy database configuration
│   ├── guardrails.py        # SQL validation & security guardrails
│   ├── sql_agent.py         # AI Agent logic using Gemini API
│   ├── main.py              # FastAPI application entry point
│   ├── requirements.txt     # Python dependencies
│   └── .env.example         # Environment variables template
└── frontend/
    ├── index.html           # Main UI template
    ├── style.css            # Custom CSS styling
    └── script.js            # Frontend logic and API integration
```

## 🛠️ Setup & Installation

### Prerequisites

- Python 3.9+
- PostgreSQL
- Google Gemini API Key

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure environment variables:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` with your PostgreSQL database URL and Gemini API Key.

5. Run the FastAPI server:
   ```bash
   uvicorn main:app --reload
   ```

### Frontend Setup

Open `frontend/index.html` in your browser, or serve it using a simple HTTP server:

```bash
cd frontend
python -m http.server 8000
```

## 📄 License

MIT
