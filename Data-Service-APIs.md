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
---


# **Business Endpoints**  

 **Base URL**  
`http://<service-host>/businesses`  

## **Endpoints**  

### **1. Add a New Business**  
- **Endpoint:** `POST /businesses/add`  
- **Description:** Adds a new business to the system.  
- **Request Body:**  
  ```json
  {
    "id": 1,
    "name": "ABC Store",
    "owner": "John Doe",
    "location": "123 Main Street"
  }
  ```
- **Response:**  
  - `201 Created` if the business is added successfully.  
  - `400 Bad Request` if the request body is invalid.  

### **2. Retrieve All Businesses**  
- **Endpoint:** `GET /businesses/all`  
- **Description:** Returns a list of all registered businesses.  
- **Response:**  
  ```json
  [
    {
      "id": 1,
      "name": "ABC Store",
      "owner": "John Doe",
      "location": "123 Main Street"
    },
    {
      "id": 2,
      "name": "XYZ Market",
      "owner": "Jane Doe",
      "location": "456 Elm Street"
    }
  ]
  ```
- **Response Codes:**  
  - `200 OK` if businesses are retrieved successfully.  
  - `500 Internal Server Error` if there is an issue retrieving businesses.  
