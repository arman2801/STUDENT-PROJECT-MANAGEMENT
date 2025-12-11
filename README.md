# Student Project Management System (SPMS)

A robust web application built with Flask for managing student projects, assignments, and submissions. The system facilitates collaboration and tracking between Students, Supervisors, and Administrators.

## 🚀 Features

- **Role-Based Access Control (RBAC)**: Secure access for Admins, Supervisors, and Students.
- **Task Management**: Supervisors and Admins can assign tasks to students with due dates.
- **Submission System**: Students can submit text and file uploads for their assigned tasks.
- **Dashboards**: deeply integrated dashboards tailored for each user role.
- **Status Tracking**: Track task status (Pending, Submitted, Reviewed).
- **Security**: Password hashing (bcrypt) and CSRF protection.

## 🛠️ Tech Stack

- **Backend**: Python, Flask
- **Database**: SQLite (via Flask-SQLAlchemy)
- **Forms**: Flask-WTF
- **Authentication**: Flask-Login / Session management within routes
- **Frontend**: HTML5, CSS3 (Bootstrap-like structure implied), Jinja2 Templating

## 📦 Installation

Prerequisites: Python 3.8+

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd STUDENT-PROJECT-MANAGEMENT
   ```

2. **Create a Virtual Environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Initialize the Database**
   The application automatically initializes the database and default users on the first run.

## 🏃 Usage

1. **Run the Application**
   ```bash
   python run.py
   ```
   The server will start at `http://127.0.0.1:5000/`.

2. **Login Credentials** (Default)

   | Role       | Email                 | Password         |
   |------------|-----------------------|------------------|
   | **Admin**  | `admin@spms.com`      | `admin123`       |
   | **Supervisor**| `supervisor@spms.com`| `supervisor123`  |

   *Note: Use the Admin account to create Student accounts.*

## 📂 Project Structure

```
STUDENT-PROJECT-MANAGEMENT/
├── app/
│   ├── __init__.py         # App factory, DB initialization
│   ├── models.py           # Database models (User, Task)
│   ├── forms.py            # WTForms definitions
│   ├── *_routes.py         # Route logic per role (admin, auth, student, supervisor)
│   ├── templates/          # HTML templates
│   └── static/             # Static files (CSS, JS)
├── instance/               # Database and uploads (created at runtime)
├── config.py               # Configuration settings
├── run.py                  # Entry point
└── requirements.txt        # Python dependencies
```

## 🛡️ Security Note

This project uses a default `SECRET_KEY` in `config.py`. For production use, please update it to a secure random string.

---
Developed for Student Project Management.