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
git clone <>
cd <>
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

---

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

**[Insert Screenshot of Login Here]**

---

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

**[Insert Screenshot of Protected Route Here]**

---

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

**[Insert Screenshot of Create Task Here]**

---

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

**[Insert Screenshot of Get All Tasks Here]**

---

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

**[Insert Screenshot of Update Task Here]**

---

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

**[Insert Screenshot of Delete Task Here]**

---

## **Notes**

* Always include the JWT token in the `Authorization` header for all protected routes.
* Tasks are user-specific — you cannot access another user's tasks.
* JSON responses are returned for all endpoints, making it easy to integrate with any frontend.

---

## **Conclusion**

This project demonstrates a working backend API with authentication and CRUD functionality. It’s ready to be connected with a frontend.
