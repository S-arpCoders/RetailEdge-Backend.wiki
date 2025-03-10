#Users

## **Base URL**  
`http://<service-host>/users`

## **Endpoints**

### **1. Add a New User**  
- **Endpoint:** `POST /users/add`  
- **Description:** Adds a new user to the system.  
- **Request Body:**  
  ```json
  {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@example.com"
  }
  ```
- **Response:**  
  - `200 OK` if the user is added successfully.  
  - `400 Bad Request` if the request body is invalid.  

### **2. Retrieve All Users**  
- **Endpoint:** `GET /users/all`  
- **Description:** Returns a list of all registered users.  
- **Response:**  
  ```json
  [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john.doe@example.com"
    },
    {
      "id": 2,
      "name": "Jane Doe",
      "email": "jane.doe@example.com"
    }
  ]
  ```
- **Response Codes:**  
  - `200 OK` if users are retrieved successfully.  
  - `500 Internal Server Error` if there is an issue retrieving users.  
