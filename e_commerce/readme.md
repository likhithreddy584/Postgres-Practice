# E-Commerce Database

Following is my practice schema of sample e-commerce database for **Users → Orders → Products** with **proper relationships**.

## Users Table

Each user can place **many orders**.

```sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Products Table

Each product can appear in **many orders**.

```sql
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    price NUMERIC(10,2) NOT NULL,
    stock INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Orders Table

Each order belongs to **one user**.

```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    user_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(50),

    CONSTRAINT fk_user
        FOREIGN KEY (user_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE
);
```

👉 `ON DELETE CASCADE` means:
If a user is deleted → their orders are automatically deleted.


## Order Items Table (Many-to-Many)

An order can have **many products**, and a product can be in **many orders**.

```sql
CREATE TABLE order_items (
    order_item_id SERIAL PRIMARY KEY,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    price NUMERIC(10,2) NOT NULL,

    CONSTRAINT fk_order
        FOREIGN KEY (order_id)
        REFERENCES orders(order_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_product
        FOREIGN KEY (product_id)
        REFERENCES products(product_id)
);
```

## Relationship Summary

| Table                  | Relationship                   |
| ---------------------- | ------------------------------ |
| users → orders         | One-to-Many                    |
| orders → order_items   | One-to-Many                    |
| products → order_items | One-to-Many                    |
| orders ↔ products      | Many-to-Many (via order_items) |

## Simple Example Flow

1. User registers → record in `users`
2. User places order → record in `orders`
3. Products in that order → records in `order_items`