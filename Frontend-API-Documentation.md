# GetRichQwik Frontend API Routes

This documentation outlines the user-facing routes and screens in the GetRichQwik application. It reflects our wireframes and features—including modal popups—and aligns with our DB schema (users, portfolios, stocks, holdings, orders, watchlists) and Redux state (session, users, portfolios, stocks, holdings, watchlists, orders).

---

## Landing Page

Displays the main landing page. If the user is not logged in, they will see options to log in or sign up via popup modals.

- **Routes:**
  - `GET /`  
    _Display landing page with global navigation (stock search bar and Explore button) and popup triggers for Login/Signup._

---

## Authentication

Authentication is handled via popup modals instead of dedicated pages.

### Log In Modal
- **Purpose:**  
  Allows users to log in.
- **Routes:**
  - `POST /session/login`  
    _Submits login credentials (email and password)._
- **Flow:**  
  Upon successful login, the user is redirected to the Dashboard.

### Sign Up Modal
- **Purpose:**  
  Enables new user registration.
- **Routes:**
  - `POST /session/signup`  
    _Submits registration details (first_name, last_name, email, username, password, confirm_password)._
- **Flow:**  
  Upon successful signup, the user is automatically logged in and redirected to the Dashboard.

### Logout
- **Routes:**
  - `DELETE /logout`  
    _Logs out the current user (if implemented as an API endpoint)._

---

## Dashboard

### Dashboard Page
Displays an overview of the user's overall investment performance, including:
- Aggregated portfolio metrics (total deposits, current portfolio value, growth, etc.)
- Recent activity and news

- **Routes:**
  - `GET /dashboard`  
    _Display the dashboard page (aggregated portfolio data is sourced from Redux state using data from `/users/portfolios`, `/portfolios/:id/holdings`, etc.)._

---

## Portfolios

### Portfolio Overview Page
Displays all portfolios owned by the user in a summary view. Each portfolio shows:
- Portfolio name
- Cash balance
- Key statistics (e.g., number of holdings)

- **Routes:**
  - `GET /portfolios`  
    _Display list of portfolios (data from `GET /users/portfolios`)._

### Individual Portfolio Page
Shows detailed information for a single portfolio, including:
- Holdings (stock symbol, quantity, average purchase price)
- Order history
- Option to update the cash balance or portfolio name

- **Routes:**
  - `GET /portfolios/:id`  
    _Display detailed view for the selected portfolio._
  - `PUT /portfolios/:id`  
    _Submits updates to portfolio details (name or cash balance)._

---

## Stock Details

### Stock Details Page
When a user searches for and clicks on a stock, they are redirected here. This page displays:
- Real-time stock data (price, metrics, graphs, company details)
- A side panel with actions:
  - **Buy Button:** Opens the Buy Order modal.
  - **Add to Watchlist Button:** Immediately adds the stock to a selected watchlist.

- **Routes:**
  - `GET /stocks/:id`  
    _Display detailed stock information (data sourced via Finnhub integration)._

---

## Orders & Trading

The mock trading logic is encapsulated in the orders flows. Buying is initiated from the Stock Details page.

### Buy Order Flow (via Modal)
- **Buy Order Modal:**
  - **Purpose:**  
    Allows the user to place an order for a stock.
  - **Features:**  
    - Choose between an immediate (market) order or a scheduled (limit) order by entering a target price and scheduled time.
    - Enter the quantity.
  - **Routes:**
    - `POST /orders`  
      _Submits the new order (order_type: "buy", with optional target_price and scheduled_time)._
- **Order Confirmation Modal:**  
  Displays a confirmation prompt before finalizing the order.

### Orders & Order History Page
Displays all orders (executed, pending, or scheduled) for the user, with options to:
- View details of each order.
- Cancel scheduled orders that have not yet executed.

- **Routes:**
  - `GET /orders`  
    _Display order history and current order statuses (aggregated from endpoints like `/portfolios/:id/orders`)._
  - `PUT /orders/:id`  
    _Update a pending order if changes are needed._
  - `DELETE /orders/:id`  
    _Cancel (soft-delete) a scheduled order._

---

## Watchlists

### Watchlist Management Page
Enables users to manage their watchlists, including:
- Viewing all watchlists and the stocks within each.
- Adding stocks to a watchlist (from the Stock Details page).
- Removing stocks from a watchlist.
- Deleting an entire watchlist (with confirmation via a popup).

- **Routes:**
  - `GET /watchlists`  
    _Display user's watchlists (data from `GET /users/watchlists`)._
  - `POST /watchlists`  
    _Create a new watchlist._
  - `POST /watchlists/:id/stocks`  
    _Add a stock to a watchlist._
  - `DELETE /watchlists/:id/stocks/:stock_id`  
    _Remove a stock from a watchlist._
  - _(If implemented, deletion of an entire watchlist would trigger a DELETE request with a confirmation modal.)_

---

## Profile

### Profile Page
Displays and allows editing of the user’s profile details, which align with our users table (first_name, last_name, username, email, etc.).

- **Routes:**
  - `GET /profile`  
    _Display the user’s profile (using data from `GET /session/current`)._
  - `PUT /profile`  
    _Submits updates to the user’s profile information._

---

## Global Navigation & Search

### Global Header
Present on all pages, the global header includes:
- **Stock Search Input:**  
  - Provides autocomplete suggestions.
  - On selection, redirects to the corresponding Stock Details page.
- **Explore Button:**  
  - Offers quick navigation to curated sections (e.g., trending stocks, news).

- **Routes:**
  - `GET /search/stocks?query=:query`  
    _Display search results for stocks based on the query._

---

## Additional UI Components

### Modals & Popups
- **Login/Signup Modals:**  
  Handled on the Landing/Dashboard page.
- **Buy Order Modal & Order Confirmation Modal:**  
  For initiating and confirming orders.
- **Watchlist Deletion Confirmation Modal:**  
  Confirms deletion of an entire watchlist.
- **Global Notifications/Toasts:**  
  Display success, error, and informational messages across the application.

### Responsive Design
All pages and modals are designed to be responsive and maintain usability across both desktop and mobile devices.

---

## Summary

- **Pages/Views:**
  - Landing/Dashboard (with embedded Login/Signup modals)
  - Portfolio Overview
  - Individual Portfolio Detail
  - Stock Details
  - Orders/Order History
  - Watchlist Management
  - Profile

- **Modal Flows:**
  - Authentication (Login/Signup)
  - Buy Order (immediate and scheduled/limit orders)
  - Order Confirmation
  - Watchlist Deletion

- **Global Navigation:**
  Includes a stock search bar with autocomplete and an Explore button for quick access.

This documentation mirrors the Splitwise frontend API documentation format and covers all routes, modals, and UI flows in the GetRichQwik Robinhood clone. Adjust and extend this guide as features evolve and as our Redux state or API requirements change.