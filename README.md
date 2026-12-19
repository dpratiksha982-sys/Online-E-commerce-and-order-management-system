## Project Name
# Online-E-commerce-and-order-management-system
## Introduction
The online E-commerce and order management system is a web base application where customer can search product add item to there shopping cards making track there orders.
## Stakeholders
1. Customer
2. Admin
3. supplier 
4. Product
5. Owner

## Users Stories
|-|-|
| US-01| As a customer,I want to search and filter products,so that I can easily find the products I need.||-|-|
|US-02| As a Customer, I want to add and remove items from my shopping cart, so that I can manage my order before checkout.||-|-|
|US-03| As a Customer, I want to make secure online payments, so that I can complete my purchase safely.||-|-|
|US-04| AS a Customer, I want to track my orders, so that I can know the current delivery status.||-|-|
|US-05| AS a Store Admin, I want to add,edit, and delete product listings, so that I can manage the product catalog.||-|-|
|US-06| As a Store Admin, I want to receive low-stock alerts, so that I can restock products on time.||-|-|
|US-07| AS a Customer, I want to give product ratings and reviews, so that I can share my shopping experience with others.||-|-|
|US-08| As a Customer, I want to request returns and refunds within 7 days of delivery, so that I can get a refund for defective products.|
|-|-|
## Acceptance Criteria(Given-When-Then)

### US-01:Search and Filter Products
***Given:** A customer is on the homepage.
**When:** The customer enters a product name in the search box.
**Then:** The system displays matching products.

### US-02: Shopping Cart Management
**Given:** A customer is viewing an available product. 
**When:** The customer clicks the Add to cart button.
**Then:** The product is added to the shopping cart and the cart count is updated.

### US-03:Secure Online Payment
**Given:** A customer has added products to the cart.
**When:** The customer selects a payment method and completes the payment.
**Then:** The system confirms the order and generates an order ID.

### US-04 Order Tracking
**Given:** A customer has succesfully placed an order.
**When:** The customer opens the My orders page.
**Then:** The system displays the current order status and expected delivery date.

### US-05:Manage Product Listings
**Given:** A store Admin is logged into the Admin Dashboard.
**When:** The Admin adds a new product with valid details.
**Then:** The product is saved and displayed in the product catalog.

### US-06:LOw-Stock Alerts
**Given:** A product has a minimum Stock limit of 5 units.
**When:** The product stock becomes less than 5 units.
**Then:** The system sends a low-stock notification to the store admin

### US-07: Product Ratings and Reviews.
**Given:** A customer has purchased and received a product.
**When:** The customer submits a rating and review.
**Then:** The system saves and displays the review.

### US-08: Return and Refund
**Given:** A customer has received a product within the last 7 days.
**When:** The customer submits a rating and review.
**Then:** The system registers the return request and displays the status.

## Defination of Ready(DoR)

- Description is clear.
- Acceptance criteria are defined.
- Story is estimated
- Dependencies are identified.
- Story is prioritized.

## Definition of Done(DoD)
- Coding is completed.
- Code is reviewed.
- Unit testing is completed.
- Quality testing is passed.
- Documentation is updated.
- Feature is deployed to staging.
