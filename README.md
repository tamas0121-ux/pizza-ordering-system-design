# Pizza Ordering System — Requirements Specification & UML System Design

Software requirements specification and UML-based system design for a web-based pizza ordering and delivery application. University semester project (Software Technology, University of Miskolc, 2026).

The system gives customers a fast, transparent platform for browsing the menu and placing orders, while the restaurant and couriers get a real-time administration interface for tracking workflow and logistics.

## Requirements

**Functional**
- User registration and login
- Menu browsing with filtering and cart management
- Automatic cart total calculation including delivery fee; card payment handling
- Order status updates by the restaurant and the assigned courier

**Non-functional**
- Responsive web interface, usable on mobile
- Passwords stored hashed, GDPR-compliant data handling
- Page and diagram load times under 2 seconds

## Technology choices

- **Frontend:** React.js with responsive layout (Bootstrap or Tailwind CSS)
- **Backend:** Node.js + Express (or Java Spring Boot), REST API
- **Database:** PostgreSQL
- **Runtime:** Linux server (min. 2-core CPU, 4 GB RAM), Docker containerization; any modern HTML5 browser on the client

## UML models

### Use case — placing an order

Actors: Customer, Restaurant, Courier.

Precondition: the customer is logged in and has at least one item in the cart.

1. The customer enters the delivery address and billing details.
2. The customer selects card payment and starts the transaction.
3. The system verifies the card details through the bank API.
4. On successful payment, the system saves the order and notifies the restaurant on the kitchen display.

Exception: if the bank declines the transaction (e.g. insufficient funds), the system shows an error and returns the customer to the cart page.

### Order lifecycle (state diagram)

```mermaid
stateDiagram-v2
    [*] --> Cart
    Cart --> PaymentPending: checkout
    PaymentPending --> Cart: payment declined
    PaymentPending --> Confirmed: payment successful
    Confirmed --> Preparing: restaurant accepts
    Preparing --> OutForDelivery: courier picks up
    OutForDelivery --> Delivered: handed over
    Delivered --> [*]
```

### Class model (core entities)

```mermaid
classDiagram
    class User {
        +name
        +email
        +passwordHash
        +address
    }
    class Order {
        +status
        +total
        +deliveryFee
        +createdAt
    }
    class Pizza {
        +name
        +price
        +ingredients
    }
    class OrderItem {
        +quantity
    }
    User "1" --> "*" Order : places
    Order "1" --> "*" OrderItem : contains
    OrderItem "*" --> "1" Pizza : refers to
```

### Sequence — order placement with payment

```mermaid
sequenceDiagram
    actor Customer
    participant Web as Web Frontend
    participant API as Backend API
    participant Bank as Bank API
    participant DB as PostgreSQL
    Customer->>Web: checkout with card payment
    Web->>API: submit order
    API->>Bank: verify card / charge
    Bank-->>API: payment result
    alt payment successful
        API->>DB: save order
        API-->>Web: order confirmed
    else payment declined
        API-->>Web: error, back to cart
    end
```

## Architecture & design patterns

- **Client–server architecture:** frontend client for customers and the restaurant; central backend API handling business logic, authentication, and database operations.
- **MVC:** Model (User, Order, Pizza data and database structure), View (menu and order-status UI), Controller (connects View and Model, processes interactions such as payment clicks).
- **Singleton:** single shared database connection / configuration instance for the whole system lifecycle, conserving server resources.

## Test plan

- **Unit tests:** isolated, automated tests of classes and functions — e.g. the cart-total algorithm adds the delivery fee correctly and rejects negative quantities.
- **Integration tests:** data exchange between modules — e.g. the backend saves a new order completely into PostgreSQL; the external bank payment API returns the expected status codes.
- **System & acceptance tests (UAT):** end-to-end verification from the user's perspective — e.g. a test customer completes the full happy path from registration and cart through successful payment until the order status becomes "Delivered" on the restaurant interface.

## About this document

Design documentation only — no implementation was part of the assignment. The Mermaid diagrams above render the UML models described in the original report (use case, sequence, class, and state diagrams).
