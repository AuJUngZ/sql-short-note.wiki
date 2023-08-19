## USER TABLE
| user_id | username | email              |
|---------|----------|--------------------|
| 1       | alice    | alice@example.com |
| 2       | bob      | bob@example.com   |
| 3       | charlie  | charlie@example.com |


***
## ORDERS TABLE
| order_id | user_id | product    | quantity |
|----------|---------|------------|----------|
| 101      | 1       | Product A  | 2        |
| 102      | 1       | Product B  | 1        |
| 103      | 2       | Product C  | 3        |
| 104      | 3       | Product A  | 2        |
***

```sql
-- Create the 'users' table
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50),
    email VARCHAR(100)
);

-- Insert mock data into the 'users' table
INSERT INTO users (user_id, username, email) VALUES
    (1, 'alice', 'alice@example.com'),
    (2, 'bob', 'bob@example.com'),
    (3, 'charlie', 'charlie@example.com');

-- Create the 'orders' table
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    user_id INT,
    product VARCHAR(50),
    quantity INT,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Insert mock data into the 'orders' table
INSERT INTO orders (order_id, user_id, product, quantity) VALUES
    (101, 1, 'Product A', 2),
    (102, 1, 'Product B', 1),
    (103, 2, 'Product C', 3),
    (104, 3, 'Product A', 2);
```


## JOIN Commands Examples

In this section, we'll explore different types of JOIN commands using a simple scenario involving two tables: ```users``` and ```orders```.

### INNER JOIN

Retrieve user information along with their orders.

```sql
SELECT users.user_id, users.username, orders.order_id, orders.product, orders.quantity
FROM users
INNER JOIN orders ON users.user_id = orders.user_id;
```

output : 
| user_id | username | order_id | product    | quantity |
|---------|----------|----------|------------|----------|
| 1       | alice    | 101      | Product A  | 2        |
| 1       | alice    | 102      | Product B  | 1        |
| 2       | bob      | 103      | Product C  | 3        |
| 3       | charlie  | 104      | Product A  | 2        |

### LEFT JOIN

Retrieve all users and their orders (if any).

```sql
SELECT users.user_id, users.username, orders.order_id, orders.product, orders.quantity
FROM users
LEFT JOIN orders ON users.user_id = orders.user_id;
```

output : 
| user_id | username | order_id | product    | quantity |
|---------|----------|----------|------------|----------|
| 1       | alice    | 101      | Product A  | 2        |
| 1       | alice    | 102      | Product B  | 1        |
| 2       | bob      | 103      | Product C  | 3        |
| 3       | charlie  | 104      | Product A  | 2        |

### RIGHT JOIN

Retrieve all orders and their corresponding users (if any).

```sql
SELECT users.user_id, users.username, orders.order_id, orders.product, orders.quantity
FROM orders
RIGHT JOIN users ON orders.user_id = users.user_id;
```

output : 
| user_id | username | order_id | product    | quantity |
|---------|----------|----------|------------|----------|
| 1       | alice    | 101      | Product A  | 2        |
| 1       | alice    | 102      | Product B  | 1        |
| 2       | bob      | 103      | Product C  | 3        |
| 3       | charlie  | 104      | Product A  | 2        |


### FULL JOIN

Retrieve all users and orders, showing NULL where data doesn't match.

```sql
SELECT users.user_id, users.username, orders.order_id, orders.product, orders.quantity
FROM users
FULL JOIN orders ON users.user_id = orders.user_id;
```

output : 
| user_id | username | order_id | product    | quantity |
|---------|----------|----------|------------|----------|
| 1       | alice    | 101      | Product A  | 2        |
| 1       | alice    | 102      | Product B  | 1        |
| 2       | bob      | 103      | Product C  | 3        |
| 3       | charlie  | 104      | Product A  | 2        |

### FULL JOIN

Retrieve all users and orders, showing NULL where data doesn't match.

```sql
SELECT u1.username AS user1, u2.username AS user2, o1.product
FROM users u1
JOIN orders o1 ON u1.user_id = o1.user_id
JOIN orders o2 ON o1.product = o2.product
JOIN users u2 ON o2.user_id = u2.user_id
WHERE u1.user_id < u2.user_id;
```

output : 
| user1   | user2   | product    |
|---------|---------|------------|
| alice   | charlie | Product A  |




