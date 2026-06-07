# User Management API

## About the Project

This project is a simple User Management API built using Django and Django REST Framework.

The API allows users to:

* Add a new user
* View all users
* View a specific user
* Update user details
* Delete a user

This project was created using Django REST Framework.

---

# Technologies Used

* Python
* Django
* Django REST Framework
* SQLite Database

---

# Project Structure

myapi/
        manage.py
        myapi/
    
    users/
        models.py
        serializers.py
        views.py
        urls.py


---

# API Endpoints

### 1. Get All Users / Create User

http://127.0.0.1:8000/api/users/

Methods:

* GET
* POST

### 2. Get Single User / Update User / Delete User

http://127.0.0.1:8000/api/users/1/

Methods:

* GET
* PUT
* DELETE

---

# How to Run the Project

### Step 1: Start the Django project 

django-admin startproject myapi
cd myapi
python manage.py startapp users

### Step 2: Create the files

models.py

### Step 4: Create Database Tables

```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 5: Create files 

seriaizers.py
views.py
urls.py

### Step 6: Connect the urls to projects

### Step 7: Register app

### Step 8: Test the url and runserver
Server URL:


http://127.0.0.1:8000/

# Testing the API

## Create a User

**POST**

Request Body:

```json
{
    "name": "Rishi",
    "email": "rishi@example.com",
    "age": 21
}
```

---

## Get All Users

**GET**

```http
/api/users/
```

---

## Get User by ID

**GET**

```http
/api/users/1/
```

---

## Update User

**PUT**

```http
/api/users/1/
```

Request Body:

```json
{
    "name": "Rishi Chopra",
    "email": "rishi@example.com",
    "age": 22
}
```

---

## Delete User

**DELETE**

```http
/api/users/1/
```

---

# What I Learned

* Creating models in Django
* Using serializers in Django REST Framework
* Using Generic Views
* Creating REST APIs
* Performing CRUD operations
* Managing database migrations

---

# Conclusion
This fully done by me and No external help is taken based on the course I had done this project.

I had stuck at the Generic view concept si I had taken help from Google Otherwise I had done by myself 

I had learned so much how to connect and adjust the files.
