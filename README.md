# Manovastra

Manovastra is a full-stack e-commerce web application built for a real clothing business, developed and maintained over approximately 9 months. It handles the complete online storefront experience along with backend business operations.

## Features

- Product catalog with browsing and search
- User authentication and account management
- Order and inventory tracking
- Responsive front-end built with HTML, CSS, and JavaScript
- Django backend with database-driven business logic

## Tech Stack

- **Backend:** Python, Django
- **Database:** MySQL / SQLite
- **Frontend:** HTML, CSS, JavaScript
- **Deployment:** AWS EC2, Gunicorn, Nginx
- **CI/CD:** GitHub Actions (auto-deploy on push to `master`)

## Deployment

This project uses a GitHub Actions workflow (`.github/workflows/deploy.yml`) that automatically deploys to an AWS EC2 instance on every push to `master`:

1. Pulls the latest code on the EC2 instance
2. Activates the Python virtual environment
3. Installs dependencies from `requirements.txt`
4. Runs Django migrations
5. Collects static files
6. Restarts Gunicorn and Nginx services

## Local Setup

```bash
git clone https://github.com/rprabash7/Manovastra.git
cd Manovastra
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Author

Built and maintained by [Prabash](https://github.com/rprabash7) as a freelance full-stack development project.
