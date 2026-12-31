#  AgroMart - Farmer to Customer Platform

## Team Members
- Sayali Nalawade
- Dhanashri Nikalje
- Yash Nalawade

## Project Description
AgroMart is a web application that connects farmers directly with customers.
Farmers can sell their products without middlemen and get a better price.
Customers get fresh products at a lower cost.

## Tools & Technologies
- HTML, CSS, JavaScript
- Python, Flask
- PostgreSQL
- Git and GitHub
- VS Code

## Branching Strategy
- `main` branch: Final and stable code
- `feature/*` branches: One branch for each new feature
    - `feature/login`
    - 'feaure/Registration'
    - `feature/add-product`
    - `feature/search`
    - `feature/cart`
    - `feature/order`
    - `feature/dashboard`
  
## User Stories

*US-1:* As a farmer, I want to register on AgroMart, so that I can sell my products online.

*US-2:* As a customer, I want to register on AgroMart, so that I can buy fresh products directly from farmers.

*US-3:* As a user, I want to log in securely, so that I can access my account.

*US-4:* As a farmer, I want to add my products with photo, price and quantity, so that customers can see and buy them.

*US-5:* As a customer, I want to view all available products, so that I can choose what to buy.

*US-6:* As a customer, I want to search for a product by name, so that I can find it quickly.

*US-7:* As a customer, I want to add products to the cart, so that I can buy many products together.

*US-8:* As a customer, I want to place an order, so that I can get fresh products at home.

*US-9:* As a farmer, I want to view orders received from customers, so that I can prepare and deliver the products.

*US-10:* As an admin, I want to view total sales and best-selling products on a dashboard, so that I can manage the platform easily.

## Acceptance Criteria

*US-1: Farmer Registration*
- *Given* the farmer is on the registration page
- *When* valid details are entered
- *Then* the system should create a new farmer account

*US-2: User Login*
- *Given* the user has a registered account
- *When* correct credentials are entered
- *Then* the user should be logged in successfully

*US-3: View Products*
- *Given* the customer is logged in
- *When* the products page is opened
- *Then* a list of available products should be displayed

*US-4: Place Order*
- *Given* the customer is logged in
- *When* the customer clicks on Place Order
- *Then* the order should be confirmed

