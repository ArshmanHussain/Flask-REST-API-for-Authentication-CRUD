# Flask-REST-API-for-Authentication-CRUD

## **Overview**

This is a simple REST API built with Flask that allows users to register, log in, and manage their personal tasks. Each user has their own tasks, and all task operations are protected with JWT authentication.

This project was built to practice building a full CRUD API with authentication and to demonstrate how backend APIs work in real-world applications.

---

## **Features**

* User registration and login with secure password hashing
* JWT-based authentication for protected routes
* Create, Read, Update, Delete (CRUD) operations for tasks
* User-specific tasks (one user cannot see another user's tasks)
* Ready to connect with a frontend or mobile app

---

## **Tech Stack**

* Python 3.x
* Flask
* Flask-JWT-Extended
* Flask-SQLAlchemy
* MySQL (can be swapped for SQLite for testing)
* Postman (for API testing)

---

## **Getting Started**

### **Prerequisites**

* Python 3.x installed
* MySQL installed and running
* Postman (or any API testing tool)

### **Installation**

1. Clone the repository:

```bash
git clone https://github.com/ArshmanHussain/Flask-REST-API-for-Authentication-CRUD.git
cd Flask-REST-API-for-Authentication-CRUD
```

2. Create and activate a virtual environment:

```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Set up MySQL and create a database, Update `app.py` with your database credentials:

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql+pymysql://username:password@localhost/database_name'
```

5. Run the app:

```bash
python app.py
```

Your API will now be available at `http://127.0.0.1:5000/`.

---

## **API Endpoints**

### **1. Register a User**

* **URL:** `/register`
* **Method:** `POST`
* **Body (JSON):**

```json
{
  "username": "apiuser",
  "password": "api1214"
}
```

* **Success Response:**

```json
{
  "message": "User registered successfully"
}
```


<img width="989" height="661" alt="SS of Register" src="https://github.com/user-attachments/assets/03c4e7d7-3aca-44a0-83fc-fa59a339a508" />
“Postman request and response for registering a new user.”


### **2. Login**

* **URL:** `/login`
* **Method:** `POST`
* **Body (JSON):**

```json
{
  "username": "apiuser",
  "password": "api1214"
}
```

* **Success Response:**

```json
{
  "access_token": "eyJhbGciOi..."
}
```

> Copy the `access_token` for use in all protected routes.

<img width="991" height="662" alt="SS of Login" src="https://github.com/user-attachments/assets/a16732fd-e7d4-435b-885e-e4f8ac418c8d" />
“Postman request and response for logging in and obtaining the JWT access token (token hidden for security).”


### **3. Test Protected Route**

* **URL:** `/protected`
* **Method:** `GET`
* **Headers:**

```
Authorization: Bearer <your_access_token>
```

* **Success Response:**

```json
{
  "message": "This is a protected route!"
}
```

<img width="985" height="660" alt="SS of protected route" src="https://github.com/user-attachments/assets/e39ad74c-d1a8-4850-9436-70f1785cbbb6" />
“Testing a protected route with JWT authentication to verify access control.”


### **4. Create a Task**

* **URL:** `/tasks`
* **Method:** `POST`
* **Headers:**

```
Authorization: Bearer <your_access_token>
Content-Type: application/json
```

* **Body (JSON):**

```json
{
  "title": "Test Title",
  "description": "This is a Test description"
}
```

* **Success Response:**

```json
{
  "message": "Task created successfully"
}
```

<img width="981" height="660" alt="SS of Task created successfully" src="https://github.com/user-attachments/assets/6312fae0-f496-485d-9466-7c81a016f658" />
“Creating a new task using POST /tasks with title and description.”


### **5. Get Tasks**

* **URL:** `/tasks`
* **Method:** `GET`
* **Headers:**

```
Authorization: Bearer <your_access_token>
```

* **Success Response:**

```json
{
  "tasks": [
    {
      "description": "This is a Test description"
      "id": 1,
      "title": "Test Title",
      
    }
  ]
}
```

<img width="981" height="660" alt="SS of Getting task successfully" src="https://github.com/user-attachments/assets/6ba6dc34-8feb-4633-8f5b-7ca9e536d452" />
“Fetching tasks for the logged-in user using GET /tasks.”


### **7. Update a Task**

* **URL:** `/tasks/<task_id>`
* **Method:** `PUT`
* **Headers:**

```
Authorization: Bearer <your_access_token>
Content-Type: application/json
```

* **Body Example:**

```json
{
  "title": "updated Task",
  "description": "updated description"
}
```

* **Success Response:**

```json
{
  "message": "Task updated successfully"
}
```

<img width="981" height="660" alt="SS of updated task" src="https://github.com/user-attachments/assets/39369d1a-641b-4841-967b-5c665da692c3" />
“Updating an existing task using PUT /tasks/<task_id> with new title or description.”


### **8. Delete a Task**

* **URL:** `/tasks/<task_id>`
* **Method:** `DELETE`
* **Headers:**

```
Authorization: Bearer <your_access_token>
```

* **Success Response:**

```json
{
  "message": "Task deleted successfully"
}
```

<img width="981" height="660" alt="SS of deletion of task" src="https://github.com/user-attachments/assets/63761fed-531d-43b4-8c74-c3f74f9d6778" />
“Deleting a task using DELETE /tasks/<task_id> to remove it from the database.”


## **Notes**

* Always include the JWT token in the `Authorization` header for all protected routes.
* Tasks are user-specific — you cannot access another user's tasks.
* JSON responses are returned for all endpoints, making it easy to integrate with any frontend.

---

## **Conclusion**

This project demonstrates a working backend API with authentication and CRUD functionality. It’s ready to be connected with a frontend.
