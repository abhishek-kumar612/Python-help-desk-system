# 🛠️ Help Desk System (Flask)

A simple Help Desk System built with **Flask** where:

- **Users** can register/login and create support tickets.
- **Admins** can manage tickets, mark them as read, and users get notified when their tickets are updated.

The project uses **SQLite3** as the database and includes migrations via **Flask-Migrate**.

---

## 🚀 Features

- User authentication (login/logout)
- Create and manage tickets
- Admin dashboard to view and update tickets
- Mark tickets as read/resolved
- SQLite3 database (lightweight, no external setup needed)

---

## 📦 Requirements

- Python 3.11+
- Flask==3.1.2
- Flask-SQLAlchemy==3.1.1
- SQLAlchemy==2.0.32
- Werkzeug==3.1.3
- Flask-Migrate==3.1.0

---

## ⚙️ Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/abhishek-kumar612/Python-help-desk-system.git
   cd Python-help-desk-system
   flask db init
   flask db migrate -m "Initial migration."
   flask db upgrade
   pip install -r requirements.txt
   python run.py
By default, the app runs at:
👉 http://localhost:5000