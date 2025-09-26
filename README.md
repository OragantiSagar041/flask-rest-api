# 🐍 REST API with Flask

## 🎯 Objective
Build a simple **REST API** to manage user data with CRUD operations.

---

## 🛠 Tools
- Python
- Flask
- Postman / Curl (for testing)

---

## 📂 Endpoints

### 1. **Home**
- **GET** `/`
- Response: `{ "message": "Welcome to User API" }`

### 2. **Get all users**
- **GET** `/users`

### 3. **Get user by ID**
- **GET** `/users/<id>`

### 4. **Create new user**
- **POST** `/users`
- Body (JSON):
```json
{
  "name": "Charlie",
  "email": "charlie@example.com"
}
