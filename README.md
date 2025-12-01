# Projet Réservations - Django 5.2.8

A Django project for managing reservations with an Artist catalogue.

## 👥 Team Members

| Name | Role |
|------|------|
| **Abdelouahed NEJJAM** | Developer |
| **Mohamed Amine RIDOUANE** | Developer |

## Prerequisites

- Python 3.12+
- MySQL/MariaDB (10.5+)
- Git

## Installation

### 1. Clone and setup virtual environment

```bash
# The virtual environment is already created in .venv
# To activate it (in PowerShell, you may need to run as admin first):
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.\.venv\Scripts\Activate.ps1

# Or use CMD:
.venv\Scripts\activate.bat
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Setup MySQL Database

Start your MySQL server, then create the database:

```sql
CREATE DATABASE reservations;
```

Or via command line:
```bash
mysql -u root -p -e "CREATE DATABASE reservations;"
```

### 4. Configure database connection

Edit `reservations/settings.py` if needed:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'reservations',
        'USER': 'root',
        'PASSWORD': '',  # Add your password if needed
        'HOST': '127.0.0.1',
        'PORT': '3306',
    }
}
```

### 5. Run migrations

```bash
python manage.py migrate
```

### 6. Load initial data (fixtures)

```bash
python manage.py loaddata ArtistFixtures.json
```

### 7. Run the development server

```bash
python manage.py runserver
```

## URLs

- **Artist List**: http://localhost:8000/catalogue/artist/
- **Artist Detail**: http://localhost:8000/catalogue/artist/1
- **Add Artist**: http://localhost:8000/catalogue/artist/create
- **Edit Artist**: http://localhost:8000/catalogue/artist/edit/1
- **Admin Panel**: http://localhost:8000/admin/

## Project Structure

```
prid/
├── catalogue/              # Main application
│   ├── models/            # Data models (Artist)
│   ├── views/             # View functions (CRUD)
│   ├── forms/             # Form classes
│   ├── templates/         # HTML templates
│   │   ├── layouts/       # Base templates
│   │   └── artist/        # Artist templates
│   ├── fixtures/          # Initial data
│   └── migrations/        # Database migrations
├── reservations/          # Project configuration
│   ├── settings.py        # Django settings
│   └── urls.py           # Main URL routing
├── manage.py
└── requirements.txt
```

## Features (Chapters 1 & 2)

- ✅ Django 5.2.8 project setup
- ✅ MySQL database configuration
- ✅ Artist model with CRUD operations
- ✅ Flash messages (notifications)
- ✅ Template inheritance
- ✅ Form validation

