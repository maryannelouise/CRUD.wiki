# API Endpoints Documentation

## Create User
- **URL:** `create.php`
- **Method:** POST
- **Request Body (JSON):**
  ```json
  {
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com",
    "age": 30,
    "birthdate": "1992-01-01"
  }
  ```
- **Success Response:**
  - **Code:** 200 OK
  - **Content:**
    ```json
    {
      "message": "User created successfully",
      "id": "60d5f4832f8fb814b56fa181"
    }
    ```
- **Error Response:**
  - **Code:** 400 Bad Request
  - **Content:**
    ```json
    {
      "error": "All fields are required: first_name, last_name, email, age, birthdate"
    }
    ```

## Read Users
- **URL:** `read.php`
- **Method:** GET
- **Success Response:**
  - **Code:** 200 OK
  - **Content:** Array of user objects with fields including `_id`, `first_name`, `last_name`, `email`, `age`, `birthdate`, and `created_at`.
- **Error Response:**
  - **Code:** 500 Internal Server Error
  - **Content:**
    ```json
    {
      "error": "Failed to fetch users",
      "details": "Error message"
    }
    ```

## Update User
- **URL:** `update.php`
- **Method:** PUT
- **Request Body (JSON):**
  ```json
  {
    "id": "60d5f4832f8fb814b56fa181",
    "first_name": "Jane",
    "last_name": "Doe",
    "email": "jane.doe@example.com",
    "age": 31,
    "birthdate": "1991-12-31"
  }
  ```
- **Success Response:**
  - **Code:** 200 OK
  - **Content:**
    ```json
    {
      "message": "User updated successfully"
    }
    ```
- **Error Response:**
  - **Code:** 400 Bad Request
  - **Content:**
    ```json
    {
      "error": "All fields are required: id, first_name, last_name, email, age, birthdate"
    }
    ```
  - **Code:** 500 Internal Server Error
  - **Content:**
    ```json
    {
      "error": "Failed to update user",
      "details": "Error message"
    }
    ```

## Delete User
- **URL:** `delete.php`
- **Method:** DELETE
- **Request Body (JSON):**
  ```json
  {
    "id": "60d5f4832f8fb814b56fa181"
  }
  ```
- **Success Response:**
  - **Code:** 200 OK
  - **Content:**
    ```json
    {
      "message": "User deleted successfully"
    }
    ```
- **Error Response:**
  - **Code:** 400 Bad Request
  - **Content:**
    ```json
    {
      "error": "ID is required"
    }
    ```
  - **Code:** 500 Internal Server Error
  - **Content:**
    ```json
    {
      "error": "Failed to delete user",
      "details": "Error message"
    }
