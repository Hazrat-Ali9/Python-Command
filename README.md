# 🐍 Python Command — The Ultimate Python Developer Cheat Sheet

### 🤡 Essential Python, Django, Virtual Environment, Package Management, Automation, and Game Development Commands


**Python-Command** is a practical and continuously expandable collection of essential Python commands, package installation instructions, development workflows, Django commands, virtual environment management, automation tools, and game development libraries.

This repository is designed as a quick-reference guide for Python beginners, students, backend developers, Django developers, automation engineers, and software engineers.

Whether you are setting up your first Python project, creating a Django application, managing dependencies, integrating payment services, or developing Python games, this repository provides useful commands with explanations and examples.

> **Learn the command. Understand the workflow. Build with Python.**

---

## 📚 Table of Contents

- [Introduction](#-introduction)
- [Python Installation and Version](#-python-installation-and-version)
- [Python Basic Commands](#-python-basic-commands)
- [Pip Package Management](#-pip-package-management)
- [Virtual Environment](#-virtual-environment-management)
- [Django Installation and Commands](#-django-commands)
- [Django Project and Application](#-django-project-and-application-commands)
- [Django Database and Migration](#-django-database-and-migration-commands)
- [Django Admin Commands](#-django-admin-commands)
- [Django Static and Media Files](#-django-static-and-media-files)
- [Popular Python Packages](#-popular-python-packages)
- [Payment Integration](#-payment-integration)
- [Python Game Development](#-python-game-development-commands)
- [Automation and GUI Commands](#-automation-and-gui-commands)
- [OpenCV and Computer Vision](#-opencv-and-computer-vision)
- [Python Project Management](#-python-project-management)
- [Git and GitHub Commands](#-git-and-github-commands)
- [Troubleshooting](#-common-python-and-django-errors)
- [Useful Development Workflows](#-useful-development-workflows)
- [Quick Command Reference](#-quick-command-reference)
- [Recommended Resources](#-recommended-resources)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🎯 Introduction

Python provides a powerful ecosystem for:

- Backend Development
- Web Development
- API Development
- Artificial Intelligence
- Machine Learning
- Data Science
- Automation
- Web Scraping
- Game Development
- Computer Vision
- Desktop Applications
- Scientific Computing

However, developers frequently need to remember installation commands, environment configurations, framework commands, package management operations, and debugging instructions.

This repository brings frequently used commands together in one organized place.

### Repository Goals

- Provide practical Python command references.
- Simplify Python environment setup.
- Make Django development easier.
- Document commonly used Python libraries.
- Explain package installation and management.
- Support Windows, Linux, and macOS users.
- Help developers troubleshoot common errors.
- Improve development productivity.

---

## 🐍 Python Installation and Version

### Check Python Version

```bash
python --version
```

Alternative commands:

```bash
python -V
py --version
python3 --version
```

### Check Python Installation Path

Windows:

```bash
where python
```

Linux/macOS:

```bash
which python
which python3
```

### Check Python Executable

```bash
python -c "import sys; print(sys.executable)"
```

### Open Python Interactive Shell

```bash
python
```

Exit:

```python
exit()
```

### Run a Python File

```bash
python main.py
```

Windows alternative:

```bash
py main.py
```

Linux/macOS alternative:

```bash
python3 main.py
```

---

## ⚙️ Python Basic Commands

### Display Python Help

```bash
python --help
```

### Execute Python Code Directly

```bash
python -c "print('Hello, Python!')"
```

### Compile Python Files

```bash
python -m compileall .
```

### Check Installed Python Modules

```bash
python -m pip list
```

### Display Python Module Information

```bash
python -m pip show django
```

### Check Python Environment

```bash
python -c "import sys; print(sys.version)"
```

---

## 📦 Pip Package Management

Pip is Python's standard package installer.

### Check Pip Version

```bash
python -m pip --version
```

### Upgrade Pip

```bash
python -m pip install --upgrade pip
```

### Install a Package

```bash
python -m pip install package_name
```

Example:

```bash
python -m pip install django
```

### Install a Specific Version

```bash
python -m pip install django==5.2
```

### Upgrade a Package

```bash
python -m pip install --upgrade django
```

### Uninstall a Package

```bash
python -m pip uninstall django
```

### List Installed Packages

```bash
python -m pip list
```

### Display Package Details

```bash
python -m pip show django
```

### Save Dependencies

```bash
python -m pip freeze > requirements.txt
```

### Install Dependencies from a File

```bash
python -m pip install -r requirements.txt
```

### Check Dependency Conflicts

```bash
python -m pip check
```

### Download Packages Without Installing

```bash
python -m pip download django
```

**Best Practice:** Prefer `python -m pip` over a standalone `pip` command. This helps ensure that packages are installed into the Python interpreter you intend to use.

---

## 🌱 Virtual Environment Management

A virtual environment isolates project dependencies from other Python projects.

### Install Virtualenv

```bash
python -m pip install virtualenv
```

### Check Virtualenv Version

```bash
virtualenv --version
```

### Create a Virtual Environment with venv

Recommended built-in approach:

```bash
python -m venv my_env
```

### Create a Virtual Environment with virtualenv

```bash
virtualenv my_env
```

### Activate Virtual Environment

**Windows — Command Prompt:**

```cmd
my_env\Scripts\activate.bat
```

**Windows — PowerShell:**

```powershell
.\my_env\Scripts\Activate.ps1
```

**Linux/macOS — Bash or Zsh:**

```bash
source my_env/bin/activate
```

**Git Bash on Windows:**

```bash
source my_env/Scripts/activate
```

### Deactivate Virtual Environment

```bash
deactivate
```

### Verify Active Python Interpreter

```bash
python -c "import sys; print(sys.executable)"
```

### Remove a Virtual Environment

First deactivate it, then delete the `my_env` directory.

Windows:

```cmd
rmdir /s /q my_env
```

Linux/macOS:

```bash
rm -rf my_env
```

**Important:** Never commit your virtual environment folder to GitHub. Add it to `.gitignore`.

---

## 🌐 Django Commands

Django is a high-level Python web framework for building secure, maintainable web applications.

### Install Django

```bash
python -m pip install django
```

### Check Django Version

```bash
python -m django --version
```

### Display Django Help

```bash
django-admin help
```

### Create a Django Project

```bash
django-admin startproject first_project
```

Alternative:

```bash
python -m django startproject first_project
```

### Navigate into Project

```bash
cd first_project
```

### Start Development Server

```bash
python manage.py runserver
```

Alternative on Windows:

```bash
py manage.py runserver
```

### Start Server on a Custom Port

```bash
python manage.py runserver 8080
```

### Start Server on All Network Interfaces

```bash
python manage.py runserver 0.0.0.0:8000
```

Only expose the development server on trusted networks. This is not a production deployment configuration.

### Stop Development Server

Press:

```text
CTRL + C
```

---

## 🧩 Django Project and Application Commands

### Create a Django Application

```bash
python manage.py startapp app_name
```

Example:

```bash
python manage.py startapp users
```

### Show Available Django Commands

```bash
python manage.py help
```

### Check Django Project Configuration

```bash
python manage.py check
```

### Check for Deployment Issues

```bash
python manage.py check --deploy
```

### Display Project URL Configuration

```bash
python manage.py show_urls
```

This last command requires a suitable third-party URL-inspection package; it is not a built-in Django management command.

---

## 🗄️ Django Database and Migration Commands

Migrations track and apply changes to Django model definitions and database schemas.

### Create Migration Files

```bash
python manage.py makemigrations
```

### Create Migrations for a Specific App

```bash
python manage.py makemigrations app_name
```

### Apply Migrations

```bash
python manage.py migrate
```

### View Migration Status

```bash
python manage.py showmigrations
```

### Display SQL for a Migration

```bash
python manage.py sqlmigrate app_name 0001
```

### Check Migration Changes

```bash
python manage.py makemigrations --check --dry-run
```

### Squash Migrations

```bash
python manage.py squashmigrations app_name 0001 0005
```

Use migration squashing carefully and follow Django's migration guidance, particularly when multiple environments or deployed applications already depend on those migrations.

---

## 👨‍💻 Django Admin Commands

### Create Superuser

```bash
python manage.py createsuperuser
```

### Change User Password

```bash
python manage.py changepassword username
```

### Open Django Shell

```bash
python manage.py shell
```

### Create a Database Backup

For SQLite, a database backup can be made by copying the database file while the application is in a safe state.

Django also provides data export:

```bash
python manage.py dumpdata > data.json
```

### Load Database Data

```bash
python manage.py loaddata data.json
```

---

## 🖼️ Django Static and Media Files

### Install Pillow

Pillow provides image processing support and is commonly required for Django's `ImageField`.

```bash
python -m pip install Pillow
```

### Install Django AutoSlug

```bash
python -m pip install django-autoslug
```

### Collect Static Files

```bash
python manage.py collectstatic
```

### Configure Static and Media Files

Example settings:

```python
STATIC_URL = "static/"

MEDIA_URL = "media/"
MEDIA_ROOT = BASE_DIR / "media"
```

For production, configure an appropriate static/media storage backend and web server or object storage service.

---

## 📚 Popular Python Packages

### Web Development

```bash
python -m pip install django
python -m pip install djangorestframework
python -m pip install flask
python -m pip install fastapi
python -m pip install uvicorn
```

### Database Integration

```bash
python -m pip install psycopg
python -m pip install mysqlclient
python -m pip install pymongo
python -m pip install sqlalchemy
```

### Image Processing

```bash
python -m pip install Pillow
```

### Data Science

```bash
python -m pip install numpy
python -m pip install pandas
python -m pip install matplotlib
python -m pip install seaborn
```

### Machine Learning

```bash
python -m pip install scikit-learn
python -m pip install tensorflow
python -m pip install torch
```

### API and HTTP Requests

```bash
python -m pip install requests
python -m pip install httpx
```

### Environment Configuration

```bash
python -m pip install python-dotenv
```

### Useful Developer Tools

```bash
python -m pip install pytest
python -m pip install black
python -m pip install ruff
python -m pip install mypy
```

Install only the libraries needed for your project. Some packages may require platform-specific dependencies or compatible Python versions.

---

## 💳 Payment Integration

### SSLCommerz Python Library

Install:

```bash
python -m pip install sslcommerz-lib
```

Use the package's official documentation to verify supported versions and integration methods before implementing a payment workflow.

### Payment Integration Checklist

- Configure sandbox credentials.
- Store credentials in environment variables.
- Never expose secret keys in frontend code.
- Validate payment callbacks on the server.
- Verify transactions with the payment provider.
- Handle successful, failed, and cancelled payments.
- Implement idempotency for payment processing.
- Record transaction references securely.
- Use HTTPS in production.

Example environment variables:

```env
SSLCOMMERZ_STORE_ID=your_store_id
SSLCOMMERZ_STORE_PASSWORD=your_store_password
SSLCOMMERZ_IS_SANDBOX=true
```

Never commit real payment credentials to GitHub.

---

## 🎮 Python Game Development Commands

### Install Pygame

```bash
python -m pip install pygame
```

### Install Pygame for the Current User

```bash
python -m pip install --user pygame
```

Use this outside a virtual environment when appropriate. Inside a virtual environment, install normally.

### Install a Pre-release Version

```bash
python -m pip install --pre pygame
```

Pre-release versions may contain bugs. Use stable releases for normal development.

### Check Pygame Installation

```bash
python -m pip show pygame
```

### Pygame Example

```python
import pygame

pygame.init()

screen = pygame.display.set_mode((800, 600))
pygame.display.set_caption("My First Python Game")

clock = pygame.time.Clock()
running = True

while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    screen.fill((30, 30, 30))

    pygame.display.flip()
    clock.tick(60)

pygame.quit()
```

Run:

```bash
python main.py
```

---

## 🤖 Automation and GUI Commands

### Install PyAutoGUI

```bash
python -m pip install pyautogui
```

### Check PyAutoGUI

```bash
python -c "import pyautogui; print(pyautogui.size())"
```

### Basic Automation Example

```python
import pyautogui

screen_width, screen_height = pyautogui.size()

print("Screen:", screen_width, screen_height)

pyautogui.moveTo(
    screen_width // 2,
    screen_height // 2,
    duration=1
)
```

**Safety:** GUI automation can click, type, and interact with real applications. Test scripts carefully and avoid automating sensitive actions without safeguards.

---

## 👁️ OpenCV and Computer Vision

### Install OpenCV

```bash
python -m pip install opencv-python
```

### Install OpenCV with Contrib Modules

```bash
python -m pip install opencv-contrib-python
```

**Correction:** The correct package name is `opencv-contrib-python`, not `opencv-contrib-python` with a missing space after `install`.

Do not install multiple OpenCV wheel variants into the same environment because they share the `cv2` namespace.

### Verify Installation

```bash
python -c "import cv2; print(cv2.__version__)"
```

### OpenCV Image Example

```python
import cv2

image = cv2.imread("image.jpg")

if image is None:
    raise FileNotFoundError("Image could not be loaded")

cv2.imshow("Python OpenCV", image)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

---

## 🗂️ Python Project Management

### Generate requirements.txt

```bash
python -m pip freeze > requirements.txt
```

### Install Project Dependencies

```bash
python -m pip install -r requirements.txt
```

### Create .gitignore

```gitignore
# Python
__pycache__/
*.py[cod]
*.pyo

# Virtual environments
venv/
env/
my_env/

# Environment variables
.env

# Django
db.sqlite3
media/

# Testing
.pytest_cache/
.coverage
htmlcov/

# IDE
.vscode/
.idea/

# Operating system
.DS_Store
Thumbs.db
```

### Suggested Django Project Structure

```text
django_project/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── users/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   └── tests.py
│
├── templates/
├── static/
├── media/
├── manage.py
├── requirements.txt
├── .env.example
└── .gitignore
```

---

## 🌿 Git and GitHub Commands

### Initialize Git

```bash
git init
```

### Check Status

```bash
git status
```

### Add Files

```bash
git add .
```

### Commit Changes

```bash
git commit -m "Add Python commands"
```

### Add Remote Repository

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

### Push to GitHub

```bash
git push -u origin main
```

### Pull Latest Changes

```bash
git pull origin main
```

### Create a Branch

```bash
git switch -c feature/new-commands
```

### Switch Branch

```bash
git switch main
```

---

## 🛠️ Common Python and Django Errors

### 1. Python Is Not Recognized

Check:

```bash
python --version
```

Windows alternative:

```bash
py --version
```

If Python is not found, install Python and configure the PATH environment variable.

### 2. No Module Named Django

Install Django in the active environment:

```bash
python -m pip install django
```

Verify:

```bash
python -m django --version
```

### 3. No Module Named PIL

Install Pillow:

```bash
python -m pip install Pillow
```

Import it using:

```python
from PIL import Image
```

### 4. Virtual Environment Activation Is Blocked in PowerShell

Use:

```powershell
.\my_env\Scripts\Activate.ps1
```

If PowerShell blocks activation, review your execution policy and organizational security settings. Do not weaken system-wide security policies just to activate an environment.

### 5. Port 8000 Is Already in Use

Start Django on another port:

```bash
python manage.py runserver 8001
```

### 6. Django Migration Error

Check:

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py showmigrations
```

Inspect the migration history and database state before attempting to repair a production migration.

### 7. Pip Command Is Not Working

Use:

```bash
python -m ensurepip --upgrade
python -m pip install --upgrade pip
```

### 8. Package Version Information

Check:

```bash
python -m pip show package_name
```

Check all packages:

```bash
python -m pip list
```

---

## 🚀 Useful Development Workflows

### Workflow 1: Create a New Python Project

```bash
mkdir my_python_project

cd my_python_project

python -m venv venv
```

Activate:

```powershell
# Windows PowerShell
.\venv\Scripts\Activate.ps1
```

```bash
# Linux/macOS
source venv/bin/activate
```

Install dependencies:

```bash
python -m pip install --upgrade pip
```

Create Python file:

```bash
python main.py
```

### Workflow 2: Create a New Django Project

```bash
python -m venv venv
```

Activate the environment, then:

```bash
python -m pip install --upgrade pip

python -m pip install django

django-admin startproject config .

python manage.py migrate

python manage.py createsuperuser

python manage.py runserver
```

### Workflow 3: Create a Django Application

```bash
python manage.py startapp users

python manage.py makemigrations

python manage.py migrate

python manage.py runserver
```

Remember to add the application to `INSTALLED_APPS` before using its models and other app integrations.

### Workflow 4: Save Project Dependencies

```bash
python -m pip freeze > requirements.txt
```

On another machine:

```bash
python -m pip install -r requirements.txt
```

---

## ⚡ Quick Command Reference

| Task | Command |
|---|---|
| Check Python version | `python --version` |
| Check Django version | `python -m django --version` |
| Check pip | `python -m pip --version` |
| Install Django | `python -m pip install django` |
| Install virtualenv | `python -m pip install virtualenv` |
| Create venv | `python -m venv venv` |
| Activate on Windows | `venv\Scripts\activate` |
| Activate on Linux/macOS | `source venv/bin/activate` |
| Deactivate environment | `deactivate` |
| Create Django project | `django-admin startproject config` |
| Create Django app | `python manage.py startapp app_name` |
| Run Django server | `python manage.py runserver` |
| Create migrations | `python manage.py makemigrations` |
| Apply migrations | `python manage.py migrate` |
| Create superuser | `python manage.py createsuperuser` |
| Open Django shell | `python manage.py shell` |
| Install Pillow | `python -m pip install Pillow` |
| Install Pygame | `python -m pip install pygame` |
| Install PyAutoGUI | `python -m pip install pyautogui` |
| Install OpenCV | `python -m pip install opencv-python` |
| List packages | `python -m pip list` |
| Export dependencies | `python -m pip freeze > requirements.txt` |
| Install dependencies | `python -m pip install -r requirements.txt` |

---

## 📚 Recommended Resources

### Python

- [Official Python Website](https://www.python.org/)
- [Python Documentation](https://docs.python.org/3/)
- [Python Package Index — PyPI](https://pypi.org/)
- [Python Packaging User Guide](https://packaging.python.org/)

### Django

- [Official Django Website](https://www.djangoproject.com/)
- [Django Documentation](https://docs.djangoproject.com/)
- [Django Installation Guide](https://docs.djangoproject.com/en/stable/topics/install/)
- [Django REST Framework](https://www.django-rest-framework.org/)

### Python Libraries

- [Pygame](https://www.pygame.org/docs/)
- [PyAutoGUI](https://pyautogui.readthedocs.io/)
- [OpenCV](https://docs.opencv.org/)
- [Pillow](https://pillow.readthedocs.io/)
- [NumPy](https://numpy.org/doc/)

### Development Tools

- [Git Documentation](https://git-scm.com/doc)
- [Visual Studio Code](https://code.visualstudio.com/)
- [PyCharm](https://www.jetbrains.com/pycharm/)

---

## 🤝 Contributing

Contributions are welcome! Help make this command reference more useful for the Python developer community.

### How to Contribute

1. Fork this repository.
2. Clone your fork.
3. Create a new branch.
4. Add useful commands or corrections.
5. Verify commands on the appropriate operating system.
6. Commit your changes.
7. Open a Pull Request.

```bash
git clone https://github.com/Hazrat-Ali9/Python-Command.git

cd Python-Command

git switch -c feature/add-python-commands

git add .

git commit -m "docs: add useful Python commands"

git push -u origin feature/add-python-commands
```

### Contribution Guidelines

- Provide correct and tested commands.
- Include Windows, Linux, or macOS instructions where relevant.
- Explain what each command does.
- Avoid outdated package installation instructions.
- Mention version requirements when applicable.
- Never include passwords, tokens, or private credentials.
- Prefer official documentation for technical references.

---

## 👨‍💻 Author

**Hazrat Ali**

Software Engineer | Full-Stack Developer | Python Developer | AI/ML Researcher

- **GitHub:** [@Hazrat-Ali9](https://github.com/Hazrat-Ali9)
- **Portfolio:** [hazratali.dev](https://hazratali.dev/)
- **LinkedIn:** [Hazrat Ali](https://www.linkedin.com/in/hazratali9/)

---

## ⭐ Support the Project

If this repository helps you with Python development:

- Give it a ⭐ Star.
- Fork it and keep your own command collection.
- Share it with fellow developers.
- Contribute new commands and improvements.

**One repository. Essential commands. Better Python development.**

---
