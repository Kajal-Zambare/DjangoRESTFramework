Django REST Framework Project

Project Description

This project demonstrates the fundamentals of Django REST Framework (DRF) for building RESTful APIs.

The project includes API development using serializers, API views, CRUD operations, pagination, filtering, and ordering.

Technologies Used

- Python
- Django
- Django REST Framework
- SQLite
- Postman
- Git & GitHub

Features

- REST API development
- Product API
- ModelSerializer
- CRUD operations
- APIView
- GET, POST, PUT, PATCH and DELETE requests
- Pagination
- Filtering
- Ordering
- Database integration
- API testing using Postman

API Operations

GET

Retrieve the list of products or details of a specific product.

POST

Create a new product.

PUT / PATCH

Update an existing product.

DELETE

Delete a product.

Pagination

The API uses pagination to display a limited number of products per page.

For example, if the page size is 5:

/api/products/?page=1

/api/products/?page=2

Filtering

Products can be filtered using query parameters.

Example:

/api/products/?category=Electronics

Ordering

Products can be ordered using query parameters.

Example:

/api/products/?ordering=price

For descending order:

/api/products/?ordering=-price

How to Run

Clone the repository:

git clone https://github.com/Kajal-Zambare/DjangoRESTFramework.git

Create a virtual environment:

python -m venv .venv

Activate virtual environment on Windows:

.venv\Scripts\activate

Install dependencies:

python -m pip install -r requirements.txt

Run migrations:

python manage.py migrate

Start the development server:

python manage.py runserver

Open in browser:

http://127.0.0.1:8000/

API Testing

Postman is used to test the REST APIs, including GET, POST, PUT, PATCH and DELETE requests.

Purpose

This project was created to gain practical experience with Django REST Framework, REST APIs, serializers, CRUD operations, pagination, filtering, ordering, and API testing.