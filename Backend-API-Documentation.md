# GetRichQwik Backend API Documentation

---

## USER AUTHENTICATION / AUTHORIZATION

### Endpoints That Require Authentication

All endpoints below that require a logged-in user will return an error if no valid session exists.

**Error Response: Authentication Required**

- **Status Code:** 401  
- **Headers:**  
  - `Content-Type: application/json`  
- **Body:**
  ```json
  {
    "message": "Authentication required"
  }
  ```

### Endpoints That Require Proper Authorization

For endpoints where the current user must have proper permission (e.g., only accessing or modifying their own portfolios), if the user lacks the required authorization, the API returns:

**Error Response: Forbidden**

- **Status Code:** 403  
- **Headers:**  
  - `Content-Type: application/json`  
- **Body:**
  ```json
  {
    "message": "Forbidden"
  }
  ```

---

## SESSION / USER ROUTES

### Get the Current User

Returns details of the currently logged-in user.

- **Require Authentication:** Yes
- **Request:**
  - **Method:** GET  
  - **Route:** `/api/session/current`  
  - **Body:** None
- **Successful Response (User Logged In):**
  - **Status Code:** 200  
  - **Headers:** `Content-Type: application/json`  
  - **Body:**
    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe",
        "cash_balance": 100000.00,
        "created_at": "2025-01-23T12:00:00",
        "updated_at": "2025-01-23T12:00:00"
      }
    }
    ```
- **Successful Response (No User Logged In):**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "user": null
    }
    ```

### Log In a User

Authenticates a user with valid credentials and returns user details.

- **Require Authentication:** No  
- **Request:**
  - **Method:** POST  
  - **Route:** `/api/session/login`  
  - **Headers:** `Content-Type: application/json`  
  - **Body:**
    ```json
    {
      "email": "john.doe@example.com",
      "password": "securepassword"
    }
    ```
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```
- **Error Response: Invalid Credentials**
  - **Status Code:** 401  
  - **Body:**
    ```json
    {
      "message": "Invalid credentials"
    }
    ```
- **Error Response: Validation Errors**
  - **Status Code:** 400  
  - **Body:**
    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user account, logs the user in, and returns the new user details.

- **Require Authentication:** No  
- **Request:**
  - **Method:** POST  
  - **Route:** `/api/session/signup`  
  - **Headers:** `Content-Type: application/json`  
  - **Body:**
    ```json
    {
      "first_name": "John",
      "last_name": "Doe",
      "email": "john.doe@example.com",
      "username": "johndoe",
      "password": "securepassword",
      "confirm_password": "securepassword"
    }
    ```
- **Successful Response:**
  - **Status Code:** 201  
  - **Body:**
    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```
- **Error Response: User Already Exists**
  - **Status Code:** 409  
  - **Body:**
    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists"
      }
    }
    ```
- **Error Response: Validation Errors**
  - **Status Code:** 400  
  - **Body:**
    ```json
    {
      "message": "Bad Request",
      "errors": {
        "first_name": "First name is required",
        "last_name": "Last name is required",
        "email": "Invalid email",
        "username": "Username is required",
        "password": "Password must be at least 4 characters",
        "confirm_password": "Passwords must match"
      }
    }
    ```

---

## PORTFOLIO ROUTES

### Get All Portfolios for a User

Retrieves all portfolios associated with the logged-in user.

- **Require Authentication:** Yes  
- **Require Authorization:** Yes (users can only view their own portfolios)
- **Request:**
  - **Method:** GET  
  - **Route:** `/api/users/portfolios`  
  - **Body:** None
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "portfolios": [
        {
          "id": 1,
          "user_id": 1,
          "name": "Main Portfolio",
          "portfolio_balance": 100000.00,
          "holdings": ["1", "2"],
          "orders": ["1"],
          "created_at": "2025-01-23T12:05:00",
          "updated_at": "2025-01-23T12:05:00"
        }
      ]
    }
    ```
- **Error Response (User Not Found):**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "User not found"
    }
    ```

### Create a New Portfolio

Creates a new portfolio for the logged-in user. Note that funds allocated to a portfolio are drawn from the user's central cash_balance.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** POST  
  - **Route:** `/api/portfolios`  
  - **Headers:** `Content-Type: application/json`  
  - **Body:**
    ```json
    {
      "name": "Investment Portfolio",
      "portfolio_balance": 100000.00
    }
    ```
- **Successful Response:**
  - **Status Code:** 201  
  - **Body:**
    ```json
    {
      "portfolio": {
        "id": 3,
        "user_id": 1,
        "name": "Investment Portfolio",
        "portfolio_balance": 100000.00,
        "holdings": [],
        "orders": [],
        "created_at": "2025-02-01T10:00:00",
        "updated_at": "2025-02-01T10:00:00"
      }
    }
    ```
- **Error Response: Validation Errors**
  - **Status Code:** 400  
  - **Body:**
    ```json
    {
      "message": "Validation error",
      "errors": {
        "name": "Portfolio name is required",
        "portfolio_balance": "Portfolio balance must be a non-negative number"
      }
    }
    ```

### Update a Portfolio

Updates the details of an existing portfolio (e.g., renaming or adjusting portfolio_balance).

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** PUT  
  - **Route:** `/api/portfolios/:id`  
  - **Headers:** `Content-Type: application/json`  
  - **Body:**
    ```json
    {
      "name": "Main Portfolio - Updated",
      "portfolio_balance": 105000.00
    }
    ```
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "portfolio": {
        "id": 1,
        "user_id": 1,
        "name": "Main Portfolio - Updated",
        "portfolio_balance": 105000.00,
        "holdings": ["1", "2"],
        "orders": ["1"],
        "created_at": "2025-01-23T12:05:00",
        "updated_at": "2025-02-01T12:00:00"
      }
    }
    ```
- **Error Response (Portfolio Not Found):**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "Portfolio not found"
    }
    ```

### Delete a Portfolio

Deletes an existing portfolio (typically allowed only if there are no active holdings or pending orders). Upon deletion, any remaining portfolio_balance should be transferred back to the user's cash_balance.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** DELETE  
  - **Route:** `/api/portfolios/:id`  
  - **Body:** None
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "message": "Portfolio deleted successfully"
    }
    ```
- **Error Response (Portfolio Not Found):**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "Portfolio not found"
    }
    ```

---

## STOCK ROUTES

### Get All Stocks / Search Stocks

Retrieves a list of stocks. Supports optional query parameters for filtering by ticker symbol or company name.

- **Require Authentication:** No (read-only)
- **Request:**
  - **Method:** GET  
  - **Route:** `/api/stocks`  
  - **Query Parameters (Optional):**
    - `ticker` – e.g., `AAPL`
    - `company` – e.g., `Apple`
  - **Body:** None
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "stocks": [
        {
          "id": 1,
          "ticker_symbol": "AAPL",
          "company_name": "Apple Inc.",
          "sector": "Technology",
          "market_price": 150.00,
          "last_updated": "2025-02-18T12:00:00",
          "created_at": "2025-01-01T00:00:00",
          "updated_at": "2025-02-18T12:00:00"
        },
        {
          "id": 2,
          "ticker_symbol": "MSFT",
          "company_name": "Microsoft Corporation",
          "sector": "Technology",
          "market_price": 280.00,
          "last_updated": "2025-02-18T12:00:00",
          "created_at": "2025-01-01T00:00:00",
          "updated_at": "2025-02-18T12:00:00"
        }
      ]
    }
    ```
- **Error Response (No Stocks Found):**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "No stocks found"
    }
    ```

### Get Stock Details

Retrieves detailed information for a specific stock.

- **Require Authentication:** No  
- **Request:**
  - **Method:** GET  
  - **Route:** `/api/stocks/:id`  
  - **Body:** None
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "stock": {
        "id": 1,
        "ticker_symbol": "AAPL",
        "company_name": "Apple Inc.",
        "sector": "Technology",
        "market_price": 150.00,
        "last_updated": "2025-02-18T12:00:00",
        "created_at": "2025-01-01T00:00:00",
        "updated_at": "2025-02-18T12:00:00"
      }
    }
    ```
- **Error Response:**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "Stock not found"
    }
    ```

---

## HOLDINGS ROUTES

### Get Holdings for a Portfolio

Retrieves all holdings (i.e., the stocks owned along with their quantities and average prices) for a specific portfolio.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** GET  
  - **Route:** `/api/portfolios/:id/holdings`  
  - **Body:** None
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "holdings": [
        {
          "id": 1,
          "portfolio_id": 1,
          "stock_id": 1,
          "quantity": 10.0,
          "average_purchase_price": 140.00,
          "created_at": "2025-02-18T12:30:00",
          "updated_at": "2025-02-18T12:30:00"
        },
        {
          "id": 2,
          "portfolio_id": 1,
          "stock_id": 2,
          "quantity": 5.0,
          "average_purchase_price": 270.00,
          "created_at": "2025-02-18T12:45:00",
          "updated_at": "2025-02-18T12:45:00"
        }
      ]
    }
    ```
- **Error Response:**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "No Holdings in this portfolio."
    }
    ```

---

## ORDERS ROUTES

### Get Orders for a Portfolio

Retrieves all orders (both immediate and scheduled) for a given portfolio.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** GET  
  - **Route:** `/api/portfolios/:id/orders`  
  - **Body:** None
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "orders": [
        {
          "id": 1,
          "portfolio_id": 1,
          "stock_id": 1,
          "order_type": "buy",
          "quantity": 5.0,
          "target_price": null,
          "scheduled_time": null,
          "status": "pending",
          "executed_price": null,
          "created_at": "2025-02-18T12:35:00",
          "updated_at": "2025-02-18T12:35:00",
          "executed_at": null,
          "deleted_at": null
        }
      ]
    }
    ```
- **Error Response:**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "Orders not found for the portfolio"
    }
    ```

### Create an Order

Creates a new order (buy or sell) for a portfolio. This endpoint is used for both immediate and scheduled orders. Note that the order payload includes a portfolio_id so that the transaction deducts from the correct portfolio_balance.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** POST  
  - **Route:** `/api/orders`  
  - **Headers:** `Content-Type: application/json`  
  - **Body:**
    ```json
    {
      "portfolio_id": 1,
      "stock_id": 1,
      "order_type": "buy",
      "quantity": 5.0,
      "target_price": null,
      "scheduled_time": null
    }
    ```
- **Successful Response:**
  - **Status Code:** 201  
  - **Body:**
    ```json
    {
      "order": {
        "id": 2,
        "portfolio_id": 1,
        "stock_id": 1,
        "order_type": "buy",
        "quantity": 5.0,
        "target_price": null,
        "scheduled_time": null,
        "status": "pending",
        "executed_price": null,
        "created_at": "2025-02-20T10:00:00",
        "updated_at": "2025-02-20T10:00:00",
        "executed_at": null,
        "deleted_at": null
      }
    }
    ```
- **Error Response: Validation Errors**
  - **Status Code:** 400  
  - **Body:**
    ```json
    {
      "message": "Validation error",
      "errors": {
        "portfolio_id": "Portfolio ID is required",
        "stock_id": "Stock ID is required",
        "order_type": "Order type must be either 'buy' or 'sell'",
        "quantity": "Quantity must be a positive number"
      }
    }
    ```

### Update an Order

Updates details of an existing order that is still pending (e.g., updating quantity or scheduling a future execution).

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** PUT  
  - **Route:** `/api/orders/:id`  
  - **Headers:** `Content-Type: application/json`  
  - **Body:** *(For example, updating quantity and target price)*
    ```json
    {
      "quantity": 10.0,
      "target_price": 145.00,
      "scheduled_time": "2025-02-20T12:00:00"
    }
    ```
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "order": {
        "id": 2,
        "portfolio_id": 1,
        "stock_id": 1,
        "order_type": "buy",
        "quantity": 10.0,
        "target_price": 145.00,
        "scheduled_time": "2025-02-20T12:00:00",
        "status": "pending",
        "executed_price": null,
        "created_at": "2025-02-20T10:00:00",
        "updated_at": "2025-02-20T12:00:00",
        "executed_at": null,
        "deleted_at": null
      }
    }
    ```
- **Error Response:**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "Order not found or cannot be updated"
    }
    ```

### Delete / Cancel an Order

Cancels (soft-deletes) an order that has not yet been executed.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** DELETE  
  - **Route:** `/api/orders/:id`  
  - **Body:** None
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "message": "Order canceled successfully"
    }
    ```
- **Error Response:**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "Order not found"
    }
    ```

---

## WATCHLIST ROUTES

### Get Watchlists for a User

Retrieves all watchlists belonging to the current user.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** GET  
  - **Route:** `/api/users/watchlists`  
  - **Body:** None
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "watchlists": [
        {
          "id": 1,
          "user_id": 1,
          "name": "Tech Watchlist",
          "stocks": ["1", "2"],
          "created_at": "2025-02-18T11:00:00",
          "updated_at": "2025-02-18T11:00:00"
        }
      ]
    }
    ```
- **Error Response:**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "Watchlists not found"
    }
    ```

### Create a Watchlist

Creates a new watchlist for the logged-in user.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** POST  
  - **Route:** `/api/watchlists`  
  - **Headers:** `Content-Type: application/json`  
  - **Body:**
    ```json
    {
      "name": "My Watchlist"
    }
    ```
- **Successful Response:**
  - **Status Code:** 201  
  - **Body:**
    ```json
    {
      "watchlist": {
        "id": 2,
        "user_id": 1,
        "name": "My Watchlist",
        "stocks": [],
        "created_at": "2025-02-20T10:30:00",
        "updated_at": "2025-02-20T10:30:00"
      }
    }
    ```
- **Error Response: Validation Error**
  - **Status Code:** 400  
  - **Body:**
    ```json
    {
      "message": "Validation error",
      "errors": {
        "name": "Watchlist name is required"
      }
    }
    ```

### Add a Stock to a Watchlist

Adds a stock (by its ID) to an existing watchlist.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** POST  
  - **Route:** `/api/watchlists/:id/stocks`  
  - **Headers:** `Content-Type: application/json`  
  - **Body:**
    ```json
    {
      "stock_id": 1
    }
    ```
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "message": "Stock added to watchlist successfully"
    }
    ```
- **Error Response (Stock Already Added):**
  - **Status Code:** 400  
  - **Body:**
    ```json
    {
      "message": "Stock is already in the watchlist"
    }
    ```

### Remove a Stock from a Watchlist

Removes a specified stock from a watchlist.

- **Require Authentication:** Yes  
- **Request:**
  - **Method:** DELETE  
  - **Route:** `/api/watchlists/:id/stocks/:stock_id`  
  - **Body:** None
- **Successful Response:**
  - **Status Code:** 200  
  - **Body:**
    ```json
    {
      "message": "Stock removed from watchlist successfully"
    }
    ```
- **Error Response:**
  - **Status Code:** 404  
  - **Body:**
    ```json
    {
      "message": "Watchlist or stock not found"
    }
    ```

---

## ERROR HANDLING

For any unexpected errors or internal server issues:

- **Status Code:** 500  
- **Headers:** `Content-Type: application/json`  
- **Body:**
  ```json
  {
    "message": "Internal server error"
  }
  ```

---

## NOTES

- **Timestamps:** All created/updated/executed timestamps use ISO 8601 format.
- **Data Normalization:** The API returns IDs for related entities; clients can call additional endpoints for full details.
- **Validation:** Proper validation is enforced server-side. Error responses include clear messages and validation errors.
- **Authorization:** Endpoints affecting user-specific data (e.g., portfolios, orders) check that the current user is permitted to perform the action.
- **Soft Deletion:** For orders and other entities, soft deletion is implemented (using a `deleted_at` field) rather than permanent deletion.

