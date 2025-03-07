## Overview
The **API Gateway** serves as the single entry point for all client requests in the **POS/Inventory Management System**. It is responsible for routing API calls to the appropriate microservices, enforcing security policies, and managing authentication and authorization.

This system follows a **microservices architecture** within a monorepo, with a **Java Spring Boot RESTful API** backend and a **React.js** frontend.

## Responsibilities of the API Gateway
- **Authentication & Authorization**: Ensures secure access to protected resources.
- **Request Routing**: Directs API requests to the appropriate microservices.
- **Load Balancing**: Distributes traffic to prevent overload on any single microservice.
- **Logging & Monitoring**: Tracks API usage and errors.
- **Rate Limiting**: Prevents abuse by restricting excessive requests.

## Exposed Endpoints

### Authentication & User Management
These endpoints handle user authentication and registration:

- `POST /api/v1/auth/user/login` – Authenticate a user and return a token.
- `POST /api/v1/auth/user/register` – Register a new user.
- `POST /api/v1/auth/user/forgotpassword` – Initiate password reset.
- `GET /api/v1/auth/business` – Fetch business-related user data, including different roles:
  - **Owner**: Full access to business operations.
  - **Manager**: Oversees operations, manages inventory and sales.
  - **Cashier**: Processes transactions.
  - **Stockkeeper**: Manages inventory updates.

### Sales Management
These endpoints manage sales transactions and history:

- `POST /api/v1/sales/transaction` – Process a new sales transaction.
- `GET /api/v1/sales/history/one` – Retrieve a specific transaction by ID.
- `GET /api/v1/sales/history/list` – Fetch a list of past transactions.

### Inventory Management
Handles all CRUD (Create, Read, Update, Delete) operations related to inventory:

- `POST /api/v1/inventory` – Add a new inventory item.
- `GET /api/v1/inventory` – Retrieve all inventory items.
- `PUT /api/v1/inventory/{id}` – Update inventory details.
- `DELETE /api/v1/inventory/{id}` – Remove an item from inventory.

## Security Considerations
- **JWT Authentication**: All endpoints require JWT tokens for authentication.
- **Role-Based Access Control (RBAC)**:
  - Only authorized roles can access certain endpoints.
  - Example: Only **Owners** and **Managers** can update inventory.
- **Public vs. Restricted Endpoints**:
  - Authentication endpoints (`/auth/user/*`) are public.
  - Business, Sales, and Inventory endpoints require authentication.
  - Internal endpoints (such as admin actions) are restricted to localhost.