Below is a complete, extensive frontend API documentation for the GetRichQwik Robinhood clone. This documentation mirrors the style of your Splitwise documentation while aligning with your DB schema and Redux state shape. It details the user-facing routes, pages, and modal flows in the React application.

---

# GetRichQwik Frontend API Routes

This documentation outlines the routes and screens that the frontend React application provides for interacting with the GetRichQwik backend. It reflects the wireframes and features—including modals and popups—built around our DB schema (users, portfolios, stocks, holdings, orders, watchlists) and our Redux state (user session, portfolios, stocks, orders, watchlists, etc.).

---

## Landing Page

Displays the main landing page. If a user is not logged in, they see options to log in or sign up via popup modals.

- **Routes**:
  - `GET /`  
    _Display landing page with global navigation (stock search bar and Explore button) and popup triggers for Login/Signup._

---

## Authentication

Authentication is handled via popup modals rather than dedicated pages.

### Log In Modal
- **Purpose:**  
  Allows users to log in.
- **Routes**:
  - `POST /session/login`  
    _Submits login credentials (email and password)._  
- **Flow:**  
  Upon successful login, the user is redirected to the Dashboard.

### Sign Up Modal
- **Purpose:**  
  Enables new user registration.
- **Routes**:
  - `POST /session/signup`  
    _Submits registration details (first name, last name, email, username, password, confirm_password)._  
- **Flow:**  
  Upon successful sign up, the user is automatically logged in and redirected to the Dashboard.

### Logout
- **Routes**:
  - `DELETE /logout`  
    _Logs out the current user (if implemented as an API endpoint)._

---

## Dashboard

### Dashboard Page
Displays an overview of the user's overall investment performance, including:
- Aggregated portfolio metrics (total deposits, current portfolio value, growth, etc.)
- Recent activity and news

- **Routes**:
  - `GET /dashboard`  
    _Display dashboard page with aggregated portfolio data from Redux state._

---

## Portfolios

### Portfolio Overview Page
Displays all portfolios owned by the user. This page shows a summary view with portfolio names, cash balances, and key stats.

- **Routes**:
  - `GET /portfolios`  
    _Display list of portfolios (uses data from `GET /users/portfolios`)._

### Individual Portfolio Page
Shows detailed information for a single portfolio, including:
- Holdings (stocks, quantity, average purchase price)
- Order history
- Option to update the cash balance or portfolio name

- **Routes**:
  - `GET /portfolios/:id`  
    _Display detailed view for the selected portfolio._  
  - `PUT /portfolios/:id`  
    _Submits updates to portfolio details (name or cash balance)._

---

## Stock Details

### Stock Details Page
When a user searches for and clicks on a stock, they are redirected here. This page displays:
- Real-time stock data (price, metrics, graphs)
- Detailed company information
- A side panel with actions:
  - **Buy Button:** Opens the Buy Order modal.
  - **Add to Watchlist Button:** Adds the stock to a chosen watchlist.

- **Routes**:
  - `GET /stocks/:id`  
    _Display detailed stock information (data sourced via Finnhub integration)._

---

## Orders & Trading

The mock trading logic is handled within the orders flows. Buying is initiated from the Stock Details page.

### Buy Order Flow (via Modal)
- **Buy Order Modal:**
  - **Purpose:**  
    Allows the user to place an order for a stock.
  - **Features:**  
    - Choose between an immediate (market) order or a scheduled (limit) order (via target price and scheduled time inputs).
    - Enter quantity.
  - **Routes**:
    - `POST /orders`  
      _Submits the new order (order_type: "buy", with optional target_price and scheduled_time)._  
- **Order Confirmation Modal:**  
  Displays a confirmation prompt before the order is finalized.

### Orders & Order History Page
Displays all orders (executed, pending, or scheduled) for the user. Provides options to:
- View details of each order
- Cancel scheduled orders that have not yet executed

- **Routes**:
  - `GET /orders`  
    _Display order history and current order statuses (data aggregated from `/portfolios/:id/orders`)._
  - `PUT /orders/:id`  
    _Update a pending order (if needed)._
  - `DELETE /orders/:id`  
    _Cancel a scheduled order._

---

## Watchlists

### Watchlist Management Page
Enables users to manage their watchlists:
- View all watchlists and the stocks within each
- Add stocks to a watchlist (from the Stock Details page)
- Remove stocks from a watchlist
- Delete an entire watchlist (requires confirmation via a popup)

- **Routes**:
  - `GET /watchlists`  
    _Display user's watchlists (data from `GET /users/watchlists`)._
  - `POST /watchlists`  
    _Create a new watchlist._
  - `POST /watchlists/:id/stocks`  
    _Add a stock to a watchlist._
  - `DELETE /watchlists/:id/stocks/:stock_id`  
    _Remove a stock from a watchlist._
  - _(Deletion of a watchlist itself can trigger a DELETE request if implemented, with a confirmation modal.)_

---

## Profile

### Profile Page
Displays and allows editing of the user’s profile details.

- **Routes**:
  - `GET /profile`  
    _Display the user’s profile (using data from `GET /session/current`)._
  - `PUT /profile`  
    _Submit updates to the user’s profile information._

---

## Global Navigation & Search

### Global Header
Present on all pages, including:
- **Stock Search Input:**  
  - Provides autocomplete suggestions.  
  - On selecting a stock, redirects to the Stock Details page.
- **Explore Button:**  
  - Offers quick navigation to curated sections (e.g., trending stocks, news).

- **Routes**:
  - `GET /search/stocks?query=:query`  
    _Display search results for stocks based on the query._

---

## Additional UI Components

### Modals & Popups
- **Login/Signup Modals:**  
  Handled on the Landing/Dashboard page.
- **Buy Order Modal & Confirmation Modal:**  
  For initiating and confirming orders.
- **Watchlist Deletion Confirmation Modal:**  
  Confirms deletion of an entire watchlist.
- **Global Notifications/Toasts:**  
  Display success, error, and informational messages across the app.

### Responsive Design
Ensure all pages and modals are responsive and maintain usability across desktop and mobile devices.

---

## Summary

- **Pages/Views:**  
  - Landing/Dashboard (with Login/Signup popups)  
  - Portfolio Overview  
  - Individual Portfolio Detail  
  - Stock Details  
  - Orders/Order History  
  - Watchlist Management  
  - Profile

- **Modal Flows:**  
  - Authentication (Login/Signup)  
  - Buy Order (Immediate and Scheduled)  
  - Order Confirmation  
  - Watchlist Deletion

- **Global Navigation:**  
  Includes a stock search bar and an Explore button for quick access.

This documentation mirrors your Splitwise frontend API documentation format and covers all routes, modals, and flows in the GetRichQwik Robinhood clone. Adjust and extend as your features evolve and your Redux state shape or API requirements change.