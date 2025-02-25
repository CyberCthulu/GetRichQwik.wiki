
```json
{
  "session": {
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
  },
  "users": {
    "1": {
      "id": 1,
      "first_name": "John",
      "last_name": "Doe",
      "email": "john.doe@example.com",
      "username": "johndoe",
      "cash_balance": 100000.00,
      "portfolios": ["1"],
      "watchlists": ["1"],
      "created_at": "2025-01-23T12:00:00",
      "updated_at": "2025-01-23T12:00:00"
    },
    "2": {
      "id": 2,
      "first_name": "Jane",
      "last_name": "Smith",
      "email": "jane.smith@example.com",
      "username": "janesmith",
      "cash_balance": 50000.00,
      "portfolios": ["2"],
      "watchlists": [],
      "created_at": "2025-01-23T12:10:00",
      "updated_at": "2025-01-23T12:00:00"
    }
  },
  "portfolios": {
    "1": {
      "id": 1,
      "user_id": 1,
      "name": "Main Portfolio",
      "portfolio_balance": 100000.00,
      "holdings": ["1", "2"],
      "orders": ["1"],
      "created_at": "2025-01-23T12:05:00",
      "updated_at": "2025-01-23T12:05:00"
    },
    "2": {
      "id": 2,
      "user_id": 2,
      "name": "Tech Investments",
      "portfolio_balance": 50000.00,
      "holdings": [],
      "orders": [],
      "created_at": "2025-01-25T09:35:00",
      "updated_at": "2025-01-25T09:35:00"
    }
  },
  "stocks": {
    "1": {
      "id": 1,
      "ticker_symbol": "AAPL",
      "company_name": "Apple Inc.",
      "sector": "Technology",
      "market_price": 150.00,
      "last_updated": "2025-02-18T12:00:00",
      "created_at": "2025-01-01T00:00:00",
      "updated_at": "2025-02-18T12:00:00"
    },
    "2": {
      "id": 2,
      "ticker_symbol": "MSFT",
      "company_name": "Microsoft Corporation",
      "sector": "Technology",
      "market_price": 280.00,
      "last_updated": "2025-02-18T12:00:00",
      "created_at": "2025-01-01T00:00:00",
      "updated_at": "2025-02-18T12:00:00"
    }
  },
  "holdings": {
    "1": {
      "id": 1,
      "portfolio_id": 1,
      "stock_id": 1,
      "quantity": 10.0,
      "average_purchase_price": 140.00,
      "created_at": "2025-02-18T12:30:00",
      "updated_at": "2025-02-18T12:30:00"
    },
    "2": {
      "id": 2,
      "portfolio_id": 1,
      "stock_id": 2,
      "quantity": 5.0,
      "average_purchase_price": 270.00,
      "created_at": "2025-02-18T12:45:00",
      "updated_at": "2025-02-18T12:45:00"
    }
  },
  "watchlists": {
    "1": {
      "id": 1,
      "user_id": 1,
      "name": "Tech Watchlist",
      "stocks": ["1", "2"],
      "created_at": "2025-02-18T11:00:00",
      "updated_at": "2025-02-18T11:00:00"
    }
  },
  "orders": {
    "1": {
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
  }
}
```

#### **Explanation**

- **session:**  
  Holds the currently authenticated user’s information. The user object now includes a `cash_balance` field representing their central available funds.

- **users:**  
  Contains user profiles. Each user now has a `cash_balance` field, along with references (IDs) to their portfolios and watchlists.

- **portfolios:**  
  Each portfolio represents an individual investment account for the user. The field for cash has been renamed to `portfolio_balance` to differentiate it from the user's overall `cash_balance`. This balance is allocated from the user's funds and can be updated or transferred as needed.

- **stocks:**  
  Stores the details for each stock, including real-time data such as market price and last updated timestamp.

- **holdings:**  
  Tracks the number of shares held in each portfolio along with the average purchase price.

- **watchlists:**  
  Represents user-curated lists of stocks that the user wishes to monitor.

- **orders:**  
  Contains details for both immediate and scheduled orders, including order type, quantity, status, and relevant timestamps.
