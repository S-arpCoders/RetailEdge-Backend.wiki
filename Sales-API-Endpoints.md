
## API Endpoints

The service exposes the following endpoints:

### 1. Process a New Sales Transaction

- **Endpoint:** `POST /api/v1/sales/transaction`
- **Description:** Creates a new sales transaction in the existing `sales` table.
- **Request Body:**

  ```json
  {
    "batchId": 1,
    "productId": 101,
    "quantity": 5,
    "saleDate": "2025-03-10T09:00:00"
  }
  ```

- **Response Example:**

  ```json
  {
    "saleId": 123,
    "batchId": 1,
    "productId": 101,
    "quantity": 5,
    "saleDate": "2025-03-10T09:00:00"
  }
  ```

### 2. Retrieve a Specific Transaction by ID

- **Endpoint:** `GET /api/v1/sales/history/one?saleId={id}`
- **Description:** Retrieves the sales transaction with the specified `saleId`.
- **Response Example:**

  ```json
  {
    "saleId": 123,
    "batchId": 1,
    "productId": 101,
    "quantity": 5,
    "saleDate": "2025-03-10T09:00:00"
  }
  ```

### 3. Fetch a List of Past Transactions

- **Endpoint:** `GET /api/v1/sales/history/list`
- **Description:** Returns a list of all past sales transactions.
- **Response Example:**

  ```json
  [
    {
      "saleId": 123,
      "batchId": 1,
      "productId": 101,
      "quantity": 5,
      "saleDate": "2025-03-10T09:00:00"
    },
    {
      "saleId": 124,
      "batchId": 1,
      "productId": 102,
      "quantity": 3,
      "saleDate": "2025-03-10T10:00:00"
    }
  ]
  ```

---

## Code Structure

### Main Application

- **SalesManagementApplication.java**  
  Bootstraps the Spring Boot application.

### Model

- **Sale.java**  
  Maps to the existing `sales` table using the following fields:
  - `saleId` → maps to `sale_id`
  - `batchId` → maps to `batch_id`
  - `productId` → maps to `product_id`
  - `quantity`
  - `saleDate` → maps to `sale_date`

### Repository

- **SalesRepository.java**  
  Extends `JpaRepository` to provide CRUD operations without altering the existing schema.

### Service

- **SalesService.java**  
  Encapsulates business logic for processing transactions, retrieving sales, updating, and deleting records.

### Controller

- **SalesController.java**  
  Exposes the RESTful API endpoints as described above.

---

## Testing the API

You can test the API endpoints using Postman, cURL, or any REST client.

### Using cURL

- **Create a Sale:**

  ```bash
  curl -X POST http://localhost:8082/api/v1/sales/transaction \
  -H "Content-Type: application/json" \
  -d '{"batchId": 1, "productId": 101, "quantity": 5, "saleDate": "2025-03-10T09:00:00"}'
  ```

- **Get a Sale by ID:**

  ```bash
  curl http://localhost:8082/api/v1/sales/history/one?saleId=123
  ```

- **List All Sales:**

  ```bash
  curl http://localhost:8082/api/v1/sales/history/list
  ```

