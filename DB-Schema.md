![GetRichQwik](https://github.com/user-attachments/assets/4644f87b-7fef-461a-a250-568c85899957)


``` SQL


Table users {
  id int [pk, increment]
  username varchar(50) [unique, not null]
  email varchar(100) [unique, not null]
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
  cash_balance decimal(15,2) [default: 0.00]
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