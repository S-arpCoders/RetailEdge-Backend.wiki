

# **Users**  
**Base URL**  
`http://<service-host>/users`  

## **Endpoints**  

### **1. Add a New User**  
- **Endpoint:** `POST /users/add`  
- **Description:** Adds a new user to the system.  
- **Request Body:**  
  ```json
  {
    "name": "John Doe",
    "surname": "Doe",
    "email": "john.doe@example.com",
    "password": "securepassword",
    "phone_no": "1234567890"
  }
  ```
- **Response:**  
  - `201 Created` if the user is added successfully.  
  - `409 Conflict` if the email already exists.  
  - `400 Bad Request` if the request body is invalid.  

### **2. Retrieve All Users**  
- **Endpoint:** `GET /users/all`  
- **Description:** Returns a list of all registered users.  
- **Response:**  
  ```json
  [
    {
      "userId": 1,
      "name": "John Doe",
      "surname": "Doe",
      "email": "john.doe@example.com",
      "phone_no": "1234567890"
    },
    {
      "userId": 2,
      "name": "Jane Doe",
      "surname": "Doe",
      "email": "jane.doe@example.com",
      "phone_no": "0987654321"
    }
  ]
  ```
- **Response Codes:**  
  - `200 OK` if users are retrieved successfully.  
  - `500 Internal Server Error` if there is an issue retrieving users.  

### **3. Retrieve a User by Email**  
- **Endpoint:** `GET /users/email/{email}`  
- **Description:** Retrieves a user by their email address.  
- **Response:**  
  ```json
  {
    "userId": 1,
    "name": "John Doe",
    "surname": "Doe",
    "email": "john.doe@example.com",
    "phone_no": "1234567890"
  }
  ```
- **Response Codes:**  
  - `200 OK` if the user is found.  
  - `404 Not Found` if no user is found with the given email.  

### **4. Update an Existing User**  
- **Endpoint:** `PUT /users/update`  
- **Description:** Updates an existing user's details.  
- **Request Body:**  
  ```json
  {
    "userId": 1,
    "name": "John Doe",
    "surname": "Doe",
    "email": "john.doe@example.com",
    "password": "newpassword",
    "phone_no": "9876543210"
  }
  ```
- **Response:**  
  - `200 OK` if the user is updated successfully.  
  - `404 Not Found` if the user does not exist.  
  - `500 Internal Server Error` if there is an issue updating the user.  

### **5. Delete a User**  
- **Endpoint:** `DELETE /users/delete/{id}`  
- **Description:** Deletes a user by their ID.  
- **Response Codes:**  
  - `200 OK` if the user is deleted successfully.  
  - `404 Not Found` if the user does not exist.  
  - `500 Internal Server Error` if there is an issue deleting the user.  

---

This documentation now fully reflects the CRUD operations for users. 🚀 Let me know if you need further adjustments!