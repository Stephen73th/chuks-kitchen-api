# Chuks Kitchen

A robust backend implementation for a food ordering system, featuring user authentication, food menu management and a streamlined order processing flow.

## 1. System Overview

The Chuks Kitchen API is designed as a RESTful API service that manages the end-to-end lifecycle of a food order. The system operates through the following stages:

1.  **Authentication**: Users register using their email and phone number. The system employs a mock qOTP-based verification flow to ensure valid user registration.
2.  **Product Discovery**: Users can browse a dynamic list of food items, categorized and detailed with pricing and availability status.
3.  **Cart Management**: A persistence-focused cart system allows users to add, update, and remove items before proceeding to checkout.
4.  **Order Processing**: Once a checkout is initiated, the system validates item availability, calculates the total amount, generates a pending order, and clears the user's cart.
5.  **Order Tracking**: Users can retrieve details of their orders to track their status from "Pending" to "Completed".

## 2. System Flow Diagram

```mermaid
graph TD
    A[User Signup] -->|POST /api/auth/signup| B(Receive Mock OTP)
    B -->|POST /api/auth/verify| C{Verification Successful?}
    C -->|No| B
    C -->|Yes| D[Browse Food Items]
    D -->|GET /api/foods| E[Add to Cart]
    E -->|POST /api/cart| F{Continue Shopping?}
    F -->|Yes| D
    F -->|No| G[Checkout / Create Order]
    G -->|POST /api/orders| H[Order Pending]
    H --> I[Clear Cart]
    I --> J[Order Completed/Delivered]
```

## 3. Flow Explanation

### User Authentication Flow
- **Decision**: Used OTP-based verification instead of traditional password-only login to simulate modern mobile-first food delivery app standards.
- **Steps**:
    1.  `POST /api/auth/signup`: Collects user details and returns a mock OTP (`123456`).
    2.  `POST /api/auth/verify`: Validates the OTP and activates the user account (`isVerified: true`).

### Ordering & Cart Flow
- **Decision**: Implemented a standalone Cart model linked to the User ID to ensure that carts persist across sessions (even if the user logs out and back in).
- **Steps**:
    1.  `POST /api/cart`: Adds a specific `foodId` and `quantity` to the user's cart. If the item exists, it increments the quantity.
    2.  `POST /api/orders`: The "Checkout" step. It transforms active cart items into an `Order` document, preserving the frozen price at the time of purchase.

## 4. Edge Case Handling

The system is built to handle various failure scenarios:

-   **Inactive/Unavailable Items**: The order creation logic (`createOrder`) checks the `available` flag of each food item. If an item in the cart is no longer available, the order is rejected with a `400 Bad Request`.
-   **Empty Cart Checkout**: Prevents the creation of empty orders by verifying cart contents before processing.
-   **Duplicate Registration**: The `signup` controller checks for existing email or phone numbers to prevent duplicate accounts.
-   **Missing Data**: Mongoose schemas enforce `required` fields on all critical entities (Email, Food Price, Order Items).

## 5. Assumptions

Due to the current development stage, the following assumptions were made:
-   **OTP Delivery**: Assumed a mock OTP mechanism for demonstration purposes; a production version would integrate with services like Twilio or SendGrid.
-   **Ratings**: Although requested in the data model, the logic for submitting ratings is assumed to be a secondary feature for future implementation.
-   **Payment Gateway**: Order status defaults to "Pending", assuming a future integration with a payment processor (Stripe/Razorpay) would trigger the "Confirmed" state.

## 6. Scalability Thoughts

To scale from **100 → 10,000+** users, the following architectural changes are recommended:
1.  **Caching (Redis)**: Cache the Food Menu (`GET /api/foods`) to reduce database load, as menu data changes less frequently than order data.
2.  **Database Sharding**: As the `Orders` collection grows, shard the MongoDB cluster by `userId` to distribute write loads.
3.  **Load Balancing**: Deploy multiple instances of the Express server behind an Nginx or AWS ALB load balancer.
4.  **Async Processing**: Move order notification (emails/SMS) to a background worker using a message queue (RabbitMQ/BullMQ).

## 7. Data Modeling

### Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o| CART : owns
    ORDER ||--|{ ORDER_ITEM : contains
    CART ||--|{ CART_ITEM : contains
    FOOD_ITEM ||--o{ ORDER_ITEM : "ordered in"
    FOOD_ITEM ||--o{ CART_ITEM : "added in"
    USER ||--o{ RATING : "submits (planned)"
    FOOD_ITEM ||--o{ RATING : "receives (planned)"

    USER {
        ObjectId _id
        string email
        string phone
        string password
        boolean isVerified
        string role
    }

    FOOD_ITEM {
        ObjectId _id
        string name
        number price
        string category
        boolean available
    }

    ORDER {
        ObjectId _id
        ObjectId userId
        number totalAmount
        string status
        datetime createdAt
    }

    CART {
        ObjectId _id
        ObjectId userId
    }
```

### Table Structure & Relationships

| Entity | Primary Relationships | Key Attributes |
| :--- | :--- | :--- |
| **User** | One-to-Many with Orders & Ratings | `email`, `phone`, `role` |
| **Food Item** | Many-to-Many with Orders via Items | `name`, `price`, `available` |
| **Cart** | One-to-One with User | `userId`, `items[]` |
| **Order** | One-to-Many with User | `totalAmount`, `status`, `items[]` |
| **Rating** | Linked to User & Food | `score`, `comment` (Planned) |
