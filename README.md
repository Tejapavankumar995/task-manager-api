# Task Manager API

A clean, well-documented **CRUD REST API** built with **Python, FastAPI, SQLAlchemy, SQLite, and Pydantic**.

## Live Demo
Coming soon — deploy on Render or Railway.

## Features
- Create, read, update, and delete tasks
- Input validation via Pydantic models
- Auto-generated interactive API docs at `/docs`
- SQLite persistence
- Health check endpoint

## Tech Stack
| Layer | Technology |
|-------|------------|
| Framework | FastAPI |
| ORM / DB | SQLAlchemy, SQLite |
| Validation | Pydantic |
| Language | Python 3.9+ |

## Getting Started

### Prerequisites
- Python 3.9+

### Run locally
```bash
# 1. Clone the repo
git clone <your-repo-url>
cd task-manager-api

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate      # Windows
# source venv/bin/activate # macOS/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the server
uvicorn main:app --reload
```

Open your browser to:
- API docs (Swagger UI): `http://localhost:8000/docs`
- Alternative docs (ReDoc): `http://localhost:8000/redoc`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |
| POST | `/tasks/` | Create a task |
| GET | `/tasks/` | List all tasks |
| GET | `/tasks/{id}` | Get a task by ID |
| PUT | `/tasks/{id}` | Update a task |
| DELETE | `/tasks/{id}` | Delete a task |

### Example POST body
```json
{
  "title": "Submit internship application",
  "description": "Apply to EduVitae winter program",
  "completed": false
}
```

## Project Structure
```
task-manager-api/
├── main.py          # FastAPI app, models, routes
├── requirements.txt # Python dependencies
└── README.md
```

## Author
Yashwanth Gurla — Backend Development · Python · SQL
