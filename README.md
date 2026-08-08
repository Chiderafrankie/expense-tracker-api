# Expense Tracker API

A REST API for tracking personal expenses, built with Django REST Framework, JWT authentication, and PostgreSQL.

## Features
- User authentication via JWT (login, token refresh)
- Full CRUD for expenses (create, list, update, delete)
- Each user can only access their own expenses
- Expense categorization (food, transport, bills, shopping, other)
- Django admin panel for data management

## Tech Stack
- Python / Django
- Django REST Framework
- PostgreSQL
- Simple JWT (djangorestframework-simplejwt)

## Setup
1. Clone the repo and create a virtual environment: python3 -m venv venv && source venv/bin/activate
2. Install dependencies: pip install -r requirements.txt
3. Create a PostgreSQL database and a .env file with DB_NAME, DB_USER, DB_PASSWORD, DB_HOST, DB_PORT
4. Run migrations: python manage.py migrate
5. Create a superuser: python manage.py createsuperuser
6. Start the server: python manage.py runserver

## API Endpoints
- POST /api/token/ — obtain access & refresh tokens
- POST /api/token/refresh/ — refresh an access token
- GET /api/expenses/ — list your expenses
- POST /api/expenses/ — create an expense
- GET /api/expenses/<id>/ — retrieve one expense
- PUT/PATCH /api/expenses/<id>/ — update an expense
- DELETE /api/expenses/<id>/ — delete an expense
