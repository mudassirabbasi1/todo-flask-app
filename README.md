# TaskFlow Pro

TaskFlow Pro is a Flask-based task management application that demonstrates a clean CRUD workflow with persistent storage, server-rendered templates, and responsive UI styling.

## Highlights

- Create, update, complete, and delete tasks.
- Persist task state with SQLite and SQLAlchemy.
- Use Flask routes and Jinja templates for a simple full-stack architecture.
- Keep the interface responsive for desktop and mobile screens.

## Tech Stack

- Python
- Flask
- SQLAlchemy
- SQLite
- HTML, CSS, Jinja2

## Run Locally

```bash
git clone https://github.com/mudassirabbasi1/TaskFlow-Pro.git
cd TaskFlow-Pro
python -m venv .venv
.venv\Scripts\activate
pip install flask flask-sqlalchemy
python app.py
```

Open `http://127.0.0.1:5000` in your browser.

## Project Focus

This project is intentionally compact. It is useful as a reference for Flask routing, ORM-backed CRUD behavior, template rendering, and basic product-style UI polish.
