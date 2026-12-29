# Neighborhood Board 🏘️
Web application for neighborhood community board – posting and viewing local ads.

## Features
- Public viewing of posts
- User registration and login (bcrypt password hashing)
- Post creation, editing, and deletion
- Admin management of posts and users
- Secure input handling (SQL Injection & XSS prevention)

## Tech Stack
- Backend: Python (Flask)
- Database: PostgreSQL / SQLite
- Frontend: HTML, CSS, JS
- Version Control: GitHub + Jira integration


## Run locally
```bash
cd backend
python -m venv venv
pip install -r requirements.txt
set GOOGLE_CLIENT_ID=your-client-id
set GOOGLE_CLIENT_SECRET=your-client-secret
python app.py
```
Previously deployed on AWS.
