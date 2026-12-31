# AgroMart - Farmer to Customer Platform
# Team Members
- Sayali Nalawade
- Dhanashri Nikalje
- Yash Nalawade

 # Project Description
AgroMart is a web application that connects farmers directly with customers.
Farmers can sell their products without middlemen and get a better price.
Customers get fresh products at a lower cost.
# Tools & Technologies
- HTML, CSS, JavaScript
- Python, Flask
- PostgreSQL
- Git and GitHub
- VS Code

# Branching Strategy
- main branch: Final and stable code
- feature/* branches: One branch for each new feature
    - feature/login
    - feature/Registration
    - feature/add-product
    - feature/search
    - feature/cart
    - feature/order
    - feature/dashboard

# User Stories:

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


## Acceptance Criteria:

### US01 - Login and Authentication
- Given the user has a valid account.
- When the user enters correct email and password.
- Then the system should allow the user to log in.

### US02 - Farmer Information Management
- Given the farmer is registered.
- When the farmer updates name, mobile number and village and clicks Save.
- Then the system should save the farmer information.

### US03 - Product Entry
- Given the farmer is logged in.
- When the farmer enters product name, price and quantity and submits.
- Then the system should save the product successfully.

### US04 - Price and Total Calculation
- Given products are added to the cart.
- When the customer changes the quantity.
- Then the system should display total quantity, total price and delivery charge.

### US05 - Product Publication
- Given the product details are ready.
- When the farmer clicks Publish Product.
- Then the system should display the product online for customers.

### US06 - Order Checking
- Given the customer is logged in.
- When the customer opens the My Orders section.
- Then the system should display the order status.

### US07 - Bill Download and Print
- Given the order is placed successfully.
- When the customer clicks Download Bill.
- Then the system should download the bill.

### US08 - Search and Filter
- Given the customer is logged in.
- When the customer searches using a product name.
- Then the system should display the matching products.

### US09 - Product Correction
- Given the farmer is logged in.
- When the farmer corrects the price or quantity and saves.
- Then the system should update the product correctly.

### US10 - Admin Dashboard
- Given the admin is logged in.
- When the admin opens the dashboard.
- Then the system should display total orders, total sales and best-selling products.
