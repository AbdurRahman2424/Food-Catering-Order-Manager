# SQL Implementation Document

## 1. Database Creation (DDL)

```sql
-- For MySQL/PostgreSQL-style setup
CREATE DATABASE catering_management;
-- MySQL only:
-- USE catering_management;

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    email VARCHAR(120) UNIQUE,
    address VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE menu_items (
    item_id INT PRIMARY KEY,
    item_name VARCHAR(120) NOT NULL,
    category VARCHAR(50) NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    is_available BOOLEAN DEFAULT TRUE
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    event_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL,
    total_amount DECIMAL(10,2) DEFAULT 0,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY,
    order_id INT NOT NULL,
    item_id INT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (item_id) REFERENCES menu_items(item_id)
);
```

## 2. Sample Data (Minimum 10 Records Per Table)

```sql
-- customers (10)
INSERT INTO customers (customer_id, full_name, phone, email, address) VALUES
(1, 'Ayesha Rahman', '01710000001', 'ayesha@example.com', 'Dhaka'),
(2, 'Tanvir Hasan', '01710000002', 'tanvir@example.com', 'Chattogram'),
(3, 'Nusrat Jahan', '01710000003', 'nusrat@example.com', 'Sylhet'),
(4, 'Mahmudul Karim', '01710000004', 'mahmud@example.com', 'Khulna'),
(5, 'Sadia Akter', '01710000005', 'sadia@example.com', 'Rajshahi'),
(6, 'Fahim Ahmed', '01710000006', 'fahim@example.com', 'Barishal'),
(7, 'Mitu Sultana', '01710000007', 'mitu@example.com', 'Rangpur'),
(8, 'Arif Hossain', '01710000008', 'arif@example.com', 'Cumilla'),
(9, 'Rafi Islam', '01710000009', 'rafi@example.com', 'Gazipur'),
(10, 'Shila Noor', '01710000010', 'shila@example.com', 'Narayanganj');

-- menu_items (10)
INSERT INTO menu_items (item_id, item_name, category, unit_price, is_available) VALUES
(1, 'Chicken Biryani', 'Main Course', 220.00, TRUE),
(2, 'Beef Tehari', 'Main Course', 250.00, TRUE),
(3, 'Vegetable Fried Rice', 'Main Course', 160.00, TRUE),
(4, 'Grilled Chicken', 'Main Course', 280.00, TRUE),
(5, 'Mixed Salad', 'Starter', 90.00, TRUE),
(6, 'Soup of the Day', 'Starter', 120.00, TRUE),
(7, 'Soft Drink', 'Beverage', 40.00, TRUE),
(8, 'Mineral Water', 'Beverage', 25.00, TRUE),
(9, 'Chocolate Cake', 'Dessert', 150.00, TRUE),
(10, 'Fruit Custard', 'Dessert', 110.00, FALSE);

-- orders (10)
INSERT INTO orders (order_id, customer_id, order_date, event_date, status, total_amount) VALUES
(1, 1, '2026-04-01', '2026-04-05', 'Confirmed', 880.00),
(2, 2, '2026-04-02', '2026-04-06', 'Pending', 750.00),
(3, 3, '2026-04-03', '2026-04-08', 'Confirmed', 640.00),
(4, 4, '2026-04-04', '2026-04-10', 'Completed', 1120.00),
(5, 5, '2026-04-05', '2026-04-11', 'Confirmed', 540.00),
(6, 6, '2026-04-06', '2026-04-12', 'Pending', 600.00),
(7, 7, '2026-04-07', '2026-04-13', 'Cancelled', 0.00),
(8, 8, '2026-04-08', '2026-04-15', 'Completed', 930.00),
(9, 9, '2026-04-09', '2026-04-16', 'Confirmed', 700.00),
(10, 10, '2026-04-10', '2026-04-18', 'Pending', 480.00);

-- order_items (10)
INSERT INTO order_items (order_item_id, order_id, item_id, quantity, unit_price) VALUES
(1, 1, 1, 2, 220.00),
(2, 1, 7, 5, 40.00),
(3, 2, 2, 2, 250.00),
(4, 2, 5, 2, 90.00),
(5, 3, 3, 3, 160.00),
(6, 4, 4, 3, 280.00),
(7, 5, 9, 2, 150.00),
(8, 8, 1, 3, 220.00),
(9, 9, 6, 2, 120.00),
(10, 10, 8, 4, 25.00);
```

## 3. DML Queries (INSERT, UPDATE, DELETE, SELECT)

```sql
-- INSERT
INSERT INTO customers (customer_id, full_name, phone, email, address)
VALUES (11, 'Naim Chowdhury', '01710000011', 'naim@example.com', 'Mymensingh');

-- UPDATE
UPDATE orders
SET status = 'Completed'
WHERE order_id = 2;

-- DELETE
DELETE FROM order_items
WHERE order_item_id = 10;

-- SELECT
SELECT order_id, customer_id, status, total_amount
FROM orders
WHERE status = 'Confirmed';
```

## 4. Joins (INNER, LEFT, RIGHT)

```sql
-- INNER JOIN: only matching rows
SELECT o.order_id, c.full_name, o.status, o.total_amount
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id;

-- LEFT JOIN: all customers, matching orders if available
SELECT c.customer_id, c.full_name, o.order_id, o.status
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;

-- RIGHT JOIN: all orders, matching customers if available
SELECT c.full_name, o.order_id, o.status
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id;
```

## 5. Aggregate Functions (COUNT, SUM, AVG, MIN, MAX)

```sql
-- COUNT
SELECT COUNT(*) AS total_customers
FROM customers;

-- SUM
SELECT SUM(total_amount) AS total_revenue
FROM orders
WHERE status IN ('Confirmed', 'Completed');

-- AVG
SELECT AVG(unit_price) AS average_menu_price
FROM menu_items;

-- MIN and MAX
SELECT MIN(unit_price) AS lowest_price, MAX(unit_price) AS highest_price
FROM menu_items;

-- GROUP BY with aggregate
SELECT status, COUNT(*) AS total_orders, SUM(total_amount) AS amount_by_status
FROM orders
GROUP BY status;
```

## 6. Subqueries

```sql
-- Customers who placed orders above average order amount
SELECT full_name
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE total_amount > (SELECT AVG(total_amount) FROM orders)
);

-- Most expensive menu item(s)
SELECT item_name, unit_price
FROM menu_items
WHERE unit_price = (
    SELECT MAX(unit_price) FROM menu_items
);
```

## 7. Views

```sql
-- View 1: order summary with customer name
CREATE VIEW vw_order_summary AS
SELECT
    o.order_id,
    c.full_name AS customer_name,
    o.order_date,
    o.event_date,
    o.status,
    o.total_amount
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id;

-- View 2: menu catalog with availability
CREATE VIEW vw_menu_catalog AS
SELECT
    item_id,
    item_name,
    category,
    unit_price,
    CASE WHEN is_available = TRUE THEN 'Available' ELSE 'Not Available' END AS availability
FROM menu_items;

-- Using the views
SELECT * FROM vw_order_summary;
SELECT * FROM vw_menu_catalog;
```
