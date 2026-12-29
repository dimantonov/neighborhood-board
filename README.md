# Neighborhood Board 🏘️

**Live demo:** https://neighborhood-board.onrender.com

> Note: hosted on Render's free tier, so the first load after inactivity can take about a minute while the instance wakes up. Google sign-in is not configured in this deployment (credentials are read from environment variables); regular registration/login works.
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

## Authors
- Dimitri Antonov ([@dimantonov](https://github.com/dimantonov))
- Nisim Sharabi ([@nisimsh44-cloud](https://github.com/nisimsh44-cloud))

Team project developed as part of an applied application development course.
