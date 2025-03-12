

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
# Product API Endpoints

## Base URL

`/product`

### 1. **Create a new product**

- **Method**: `POST`
- **Endpoint**: `/product`
- **Request Body**:
```json
{
    "productId": 1,
    "name": "Product Name",
    "description": "Product Description",
    "categoryId": 1,
    "price": 19.99,
    "stockQuantity": 100,
    "barcode": "123456789",
    "warehouseId": 1
}
```
- **Response**:
  - **Status**: `201 Created` (if successfully added)
  - **Status**: `500 Internal Server Error` (if an error occurs)

---

### 2. **Get a product by ID**

- **Method**: `GET`
- **Endpoint**: `/product/{productId}`
- **Path Variable**:
  - `productId` (int) - The ID of the product to retrieve.
- **Response**:
```json
{
    "productId": 1,
    "name": "Product Name",
    "description": "Product Description",
    "categoryId": 1,
    "price": 19.99,
    "stockQuantity": 100,
    "barcode": "123456789",
    "warehouseId": 1
}
```
- **Status**: `200 OK` (if product is found)
- **Status**: `404 Not Found` (if product is not found)

---

### 3. **Get all products**

- **Method**: `GET`
- **Endpoint**: `/product`
- **Response**:
```json
[
    {
        "productId": 1,
        "name": "Product Name",
        "description": "Product Description",
        "categoryId": 1,
        "price": 19.99,
        "stockQuantity": 100,
        "barcode": "123456789",
        "warehouseId": 1
    },
    {
        "productId": 2,
        "name": "Another Product",
        "description": "Another Description",
        "categoryId": 2,
        "price": 29.99,
        "stockQuantity": 50,
        "barcode": "987654321",
        "warehouseId": 2
    }
]
```
- **Status**: `200 OK` (returns the list of all products)
- **Status**: `500 Internal Server Error` (if an error occurs)

---

### 4. **Update an existing product**

- **Method**: `PUT`
- **Endpoint**: `/product/{productId}`
- **Path Variable**:
  - `productId` (int) - The ID of the product to update.
- **Request Body**:
```json
{
    "name": "Updated Product Name",
    "description": "Updated Description",
    "categoryId": 1,
    "price": 24.99,
    "stockQuantity": 150,
    "barcode": "123456789",
    "warehouseId": 1
}
```
- **Response**:
  - **Status**: `200 OK` (if product is updated successfully)
  - **Status**: `404 Not Found` (if product is not found)
  - **Status**: `500 Internal Server Error` (if an error occurs)

---

### 5. **Delete a product by ID**

- **Method**: `DELETE`
- **Endpoint**: `/product/{productId}`
- **Path Variable**:
  - `productId` (int) - The ID of the product to delete.
- **Response**:
  - **Status**: `204 No Content` (if product is deleted successfully)
  - **Status**: `404 Not Found` (if product is not found)
  - **Status**: `500 Internal Server Error` (if an error occurs)

---

## Error Responses

- **400 Bad Request**: If the request body is invalid.
- **404 Not Found**: If the product with the specified `productId` does not exist.
- **500 Internal Server Error**: If there is an unexpected error during the process.


---
## Product-warehouse

**HTTP Method:**

* `GET`

**Endpoint URL:**

* `/product-warehouse`

**Response Body:**

The response body will be a JSON array of objects. Each object represents a product and contains the following fields:

* `productName` (string): The name of the product.
* `stock_quantity` (integer): The current stock quantity of the product.
* `Price` (number): The price of the product.
* `warehouseName` (string): The name of the warehouse where the product is stored.

**Example Response:**

```json
[
    {
        "productName": "Group leader",
        "stock_quantity": 53,
        "Price": 13.00,
        "warehouseName": "Clememnt"
    },
    {
        "productName": "sauvage",
        "stock_quantity": 15,
        "Price": 1500.00,
        "warehouseName": "Clememnt"
    },
    {
        "productName": "Laptop X100",
        "stock_quantity": 50,
        "Price": 1200.00,
        "warehouseName": "Clememnt"
    },
    {
        "productName": "Wireless Mouse M20",
        "stock_quantity": 200,
        "Price": 25.00,
        "warehouseName": "Clememnt"
    },
    {
        "productName": "Desktop PC D500",
        "stock_quantity": 30,
        "Price": 900.00,
        "warehouseName": "Secondary Tech Warehouse"
    }
]
```

**Possible Error Codes:**

* **200 OK:** Successful retrieval of product warehouse data.
* **500 Internal Server Error:** An error occurred on the server while processing the request (e.g., database connection error).