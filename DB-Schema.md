
![Untitled (1)](https://github.com/user-attachments/assets/4ee6bf80-f1e5-4422-ba5a-3ed80f398882)


``` SQL


Table users {
  id int [pk, increment]
  first_name varchar(50) [not null]
  last_name varchar(50) [not null]
  username varchar(50) [unique, not null]
  email varchar(100) [unique, not null]
  cash_balance decimal(15,2) [default: 0.00]
  hashed_password text [not null]
  created_at timestamp [default: `CURRENT_TIMESTAMP`]
  updated_at timestamp [default: `CURRENT_TIMESTAMP`]
  deleted_at timestamp [null]

  Note: 'User authentication and profile data'
}

Table portfolios {
  id int [pk, increment]
  user_id int [not null, ref: > users.id]
  name varchar(100) [not null]
  portfolio_balance decimal(15,2) [default: 0.00]
  created_at timestamp [default: `CURRENT_TIMESTAMP`]
  updated_at timestamp [default: `CURRENT_TIMESTAMP`]
  deleted_at timestamp [null]

  Note: 'A user can have multiple portfolios with separate cash balances'
}

Table stocks {
  id int [pk, increment]
  ticker_symbol varchar(10) [unique, not null]
  company_name varchar(255) [not null]
  sector varchar(100)
  market_price decimal(10,2) [not null]
  last_updated timestamp [default: `CURRENT_TIMESTAMP`]
  created_at timestamp [default: `CURRENT_TIMESTAMP`]
  updated_at timestamp [default: `CURRENT_TIMESTAMP`]

  indexes {
    (ticker_symbol)
    (company_name)
  }
  
  Note: 'Stock details updated in real-time; data comes from an external market data API'
}

Table holdings {
  id int [pk, increment]
  portfolio_id int [not null, ref: > portfolios.id]
  stock_id int [not null, ref: > stocks.id]
  quantity decimal(15,4) [not null]
  average_purchase_price decimal(10,2) [not null]
  created_at timestamp [default: `CURRENT_TIMESTAMP`]
  updated_at timestamp [default: `CURRENT_TIMESTAMP`]
  deleted_at timestamp [null]

  indexes {
    (portfolio_id, stock_id) [unique]
  }
  
  Note: 'Tracks stocks held in a portfolio; one row per (portfolio, stock) pair'
}

Table watchlists {
  id int [pk, increment]
  user_id int [not null, ref: > users.id]
  name varchar(100) [not null]
  created_at timestamp [default: `CURRENT_TIMESTAMP`]
  updated_at timestamp [default: `CURRENT_TIMESTAMP`]
  deleted_at timestamp [null]

  Note: 'Stores user watchlists'
}

Table watchlist_stocks {
  id int [pk, increment]
  watchlist_id int [not null, ref: > watchlists.id]
  stock_id int [not null, ref: > stocks.id]
  created_at timestamp [default: `CURRENT_TIMESTAMP`]

  indexes {
    (watchlist_id, stock_id) [unique]
  }
  
  Note: 'Associates stocks with a watchlist (many-to-many relationship)'
}

Table orders {
  id int [pk, increment]
  portfolio_id int [not null, ref: > portfolios.id]
  stock_id int [not null, ref: > stocks.id]
  order_type varchar(10) [not null, note: 'buy or sell']    // Consider adding a check constraint for allowed values
  quantity decimal(15,4) [not null]
  target_price decimal(10,2) [null]  // For scheduled orders; null for immediate orders
  scheduled_time timestamp [null]      // If provided, indicates a future scheduled order
  status varchar(20) [default: 'pending', note: 'pending, executed, cancelled']  // Check constraint can enforce valid statuses
  executed_price decimal(10,2) [null]  // Recorded when the order is executed
  created_at timestamp [default: `CURRENT_TIMESTAMP`]
  updated_at timestamp [default: `CURRENT_TIMESTAMP`]
  executed_at timestamp [null]        // When the order was actually filled
  deleted_at timestamp [null]

  Note: 'Unified table for both immediate transactions and scheduled orders'
}


```


# 1. Database Schema Relationships

## Users
**Role:**  
- Stores each user's profile, authentication details, and a centralized cash balance (i.e., `cash_balance`) that represents the total funds available to the user.

**Relationships:**  
- **One-to-Many:** A single user can have multiple portfolios and multiple watchlists.

---

## Portfolios
**Role:**  
- Represents an investment account for a user.  
- Each portfolio holds its own allocated funds (i.e., `portfolio_balance`) that are drawn from the user's overall cash balance, as well as a collection of investments.

**Relationships:**  
- **Many-to-One:** Each portfolio belongs to one user.  
- **One-to-Many:** Each portfolio can have multiple holdings and orders.

---

## Stocks
**Role:**  
- Holds information about each stock (e.g., ticker symbol, company name, market price).  
- Data is updated in real time via an external market data API (e.g., Finnhub).

**Relationships / Referenced By:**  
- **Holdings:** Records the number of shares a portfolio owns for each stock.  
- **Orders:** Specifies which stock is being bought or sold.  
- **Watchlist Stocks:** Via a join table, indicates which stocks are being tracked on a watchlist.

---

## Holdings
**Role:**  
- Represents the connection between a portfolio and a stock.  
- Details the number of shares owned and the average purchase price for that stock within the portfolio.

**Relationships (Many-to-One):**  
- Each holding belongs to one portfolio.  
- Each holding references one stock.

---

## Watchlists & Watchlist Stocks
**Role:**  
- A watchlist is a user-curated list of stocks the user wants to monitor.  
- The `watchlist_stocks` table (or corresponding join slice in Redux) connects a watchlist to the stocks it contains.

**Relationships:**  
- **One-to-Many (via join):**  
  - Each watchlist belongs to one user.  
  - A watchlist can include many stocks.  
  - A stock can appear in many watchlists.

---

## Orders
**Role:**  
- Records both immediate transactions and scheduled trades.  
- Captures details such as order type (buy/sell), quantity, target price (for scheduled orders), execution status, and pricing details.

**Relationships (Many-to-One):**  
- Each order is tied to one portfolio (and thus to the owning user).  
- Each order is associated with one stock (the asset being traded).

