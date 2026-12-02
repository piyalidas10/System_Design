# Database Types – Real-World Sample Data (E-Commerce Scenario)

We use one common real-world scenario for all database types: an **online shopping application like Amazon**.

Below are actual sample records an application might store in each database, how the data looks, and what the application does with it.

The goal is to understand not just the database name, but **what data goes inside each database and why we store it there**.

---

## 1. Relational Database – PostgreSQL

**Example: Customer orders and payments**

Imagine Rahul purchases a Samsung mobile for ₹20,000.

**Table 1: customers**

| customer_id | name  | city    |
|-------------|-------|---------|
| 101         | Rahul | Kolkata |
| 102         | Priya | Delhi   |
| 103         | Amit  | Mumbai  |

**Table 2: products**

| product_id | product_name   | price   |
|------------|----------------|---------|
| P101       | Samsung Mobile | ₹20,000 |
| P102       | iPhone         | ₹80,000 |
| P103       | Laptop         | ₹55,000 |

**Table 3: orders**

| order_id | customer_id | product_id | quantity |
|----------|-------------|------------|----------|
| O101     | 101         | P101       | 1        |
| O102     | 102         | P102       | 1        |
| O103     | 103         | P103       | 2        |

**Table 4: payments**

| payment_id | order_id | amount | status  |
|------------|----------|--------|---------|
| PAY101     | O101     | 20000  | SUCCESS |
| PAY102     | O102     | 80000  | SUCCESS |
| PAY103     | O103     | 110000 | PENDING |

**Real-time application query:** "Show me all orders placed by Rahul."

```sql
SELECT
    c.name,
    o.order_id,
    p.product_name,
    p.price
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
JOIN products p
    ON o.product_id = p.product_id
WHERE c.customer_id = 101;
```

**Why this database?** Because customer, order, product and payment records have relationships, and financial transactions need strong consistency.

---

## 2. NoSQL Document Database – MongoDB

**Example: Product catalog**

Imagine your application has different types of products. A mobile has RAM and storage, but a T-shirt has size and color. MongoDB stores each product as a JSON-like document.

**Collection: `products`**

**Document 1 – Mobile:**

```json
{
  "_id": "P101",
  "name": "Samsung Galaxy S24",
  "category": "Mobile",
  "price": 20000,
  "specifications": {
    "ram": "8GB",
    "storage": "256GB",
    "camera": "50MP"
  },
  "available": true
}
```

**Document 2 – T-shirt:**

```json
{
  "_id": "P102",
  "name": "Cotton T-Shirt",
  "category": "Clothing",
  "price": 799,
  "specifications": {
    "size": "L",
    "color": "Blue",
    "material": "Cotton"
  },
  "available": true
}
```

**Real-time application query:** "Find all available mobile phones."

```javascript
db.products.find({
  category: "Mobile",
  available: true
});
```

**Why this database?** Because products have different attributes. You don't need to force every product into the same fixed set of columns.

---

## 3. NoSQL Key-Value Database – Redis

**Example: Shopping cart and user sessions**

Imagine Rahul logs in and adds two products to his shopping cart. Redis stores data using a key and its corresponding value.

**Sample Redis data**

Key: `cart:101`

```json
{
  "customer": "Rahul",
  "items": [
    {
      "product": "Samsung Mobile",
      "quantity": 1
    },
    {
      "product": "Headphones",
      "quantity": 2
    }
  ]
}
```

Key: `session:101`

```json
{
  "userId": 101,
  "loginStatus": "ACTIVE",
  "expiresIn": 1800
}
```

**Actual Redis commands:**

```redis
SET user:101 "Rahul"

GET user:101

HSET cart:101 customer "Rahul"

HSET cart:101 mobile_quantity 1

HGETALL cart:101

EXPIRE session:101 1800
```

**Real-time application scenario:**

1. Rahul logs in.
2. Redis stores his session.
3. Rahul adds a mobile to his cart.
4. Redis updates the cart.
5. When Rahul opens the cart again, the application retrieves it quickly.

**Why this database?** Redis keeps frequently accessed data in memory, making it suitable for very fast reads and writes.

---

## 4. NoSQL Wide-Column Database – Apache Cassandra

**Example: Customer activity tracking**

Imagine Amazon has millions of customers. Every customer generates activities:

- Viewed a product.
- Searched for a product.
- Added an item to the cart.
- Clicked a recommendation.
- Purchased a product.

You need to handle huge volumes of activity records across multiple servers.

**Table: customer_activity**

| customer_id | activity_time | activity_type | product_id |
|-------------|---------------|---------------|------------|
| 101         | 10:00:01      | VIEW          | P101       |
| 101         | 10:00:05      | SEARCH        | P102       |
| 101         | 10:00:10      | ADD_CART      | P101       |
| 102         | 10:00:12      | VIEW          | P103       |
| 102         | 10:00:18      | PURCHASE      | P103       |

**Example Cassandra table definition:**

```sql
CREATE TABLE customer_activity (
    customer_id INT,
    activity_time TIMESTAMP,
    activity_type TEXT,
    product_id TEXT,
    PRIMARY KEY (
        customer_id,
        activity_time
    )
) WITH CLUSTERING ORDER BY (
    activity_time DESC
);
```

**Insert sample data:**

```sql
INSERT INTO customer_activity
(customer_id, activity_time, activity_type, product_id)
VALUES
(101, '2026-12-01 10:00:01',
 'VIEW', 'P101');
```

**Retrieve Rahul's recent activities:**

```sql
SELECT *
FROM customer_activity
WHERE customer_id = 101;
```

**Why this database?** Cassandra is designed for distributed data storage, high write throughput and availability across multiple nodes.

> **Important:** Cassandra's wide-column model is not the same as simply storing a conventional SQL table column-wise. It uses partition keys, clustering columns and flexible columns.

---

## 5. Time-Series Database – InfluxDB

**Example: Application performance monitoring**

Imagine your e-commerce application is running on three servers. You want to monitor their CPU usage every second.

**Sample data**

| Timestamp | Server   | CPU Usage | RAM Usage |
|-----------|----------|-----------|-----------|
| 10:00:01  | Server-1 | 30%       | 45%       |
| 10:00:02  | Server-1 | 35%       | 48%       |
| 10:00:03  | Server-1 | 85%       | 75%       |
| 10:00:04  | Server-1 | 90%       | 82%       |
| 10:00:05  | Server-1 | 40%       | 50%       |

Notice what happened at 10:00:03. CPU usage suddenly increased to 85%. The operations team can investigate why the server became overloaded.

**InfluxDB sample data (Line Protocol):**

```text
server_metrics,server=server-1 cpu=30,ram=45 1796119201000000000
server_metrics,server=server-1 cpu=35,ram=48 1796119202000000000
server_metrics,server=server-1 cpu=85,ram=75 1796119203000000000
server_metrics,server=server-1 cpu=90,ram=82 1796119204000000000
```

**Real-time application scenario:**

1. Server generates CPU metrics every second.
2. Monitoring agent collects metrics.
3. InfluxDB stores timestamped measurements.
4. Grafana displays CPU usage in a dashboard.
5. An alert is triggered when CPU usage exceeds a configured threshold.

**Why this database?** Because you need to store, filter and analyze data over time.

---

## 6. Graph Database – Neo4j

**Example: Product recommendations and fraud detection**

Imagine Rahul purchases a Samsung mobile. Priya also purchases the same mobile. Priya purchases Samsung headphones. Your application wants to recommend headphones to Rahul.

**Sample graph data – customer-product relationships**

```mermaid
graph LR
    Rahul((Rahul)) -- PURCHASED --> Mobile[Samsung Mobile]
    Priya((Priya)) -- PURCHASED --> Mobile
    Priya -- PURCHASED --> Headphones[Headphones]
```

Here:

- Rahul = Node
- Priya = Node
- Samsung Mobile = Node
- Headphones = Node
- PURCHASED = Relationship (edge)

**Neo4j sample data:**

```cypher
CREATE
  (rahul:Customer {name: 'Rahul'}),
  (priya:Customer {name: 'Priya'}),
  (mobile:Product {name: 'Samsung Mobile'}),
  (headphones:Product {name: 'Samsung Headphones'}),

  (rahul)-[:PURCHASED]->(mobile),
  (priya)-[:PURCHASED]->(mobile),
  (priya)-[:PURCHASED]->(headphones);
```

**Find products purchased by customers who also purchased the product Rahul bought:**

```cypher
MATCH
  (rahul:Customer {name: 'Rahul'})
  -[:PURCHASED]->(p:Product)
  <-[:PURCHASED]-(other:Customer)
  -[:PURCHASED]->(recommended:Product)

WHERE NOT EXISTS {
  MATCH (rahul)-[:PURCHASED]->(recommended)
}

RETURN DISTINCT recommended.name;
```

**Result:**

```text
Samsung Headphones
```

**Why this database?** Because it is designed to navigate connected information and relationships.

---

## 7. Geospatial Database – PostgreSQL + PostGIS

**Example: Uber / Food delivery / Google Maps**

Imagine Rahul opens a food delivery application. His current location is:

- Latitude: 22.5726
- Longitude: 88.3639

The application needs to find restaurants within 5 kilometres.

**Sample restaurant data**

| Restaurant ID | Name           | Latitude | Longitude |
|---------------|----------------|----------|-----------|
| R101          | ABC Restaurant | 22.5730  | 88.3640   |
| R102          | XYZ Restaurant | 22.5800  | 88.3700   |
| R103          | Food Corner    | 22.6200  | 88.4100   |
| R104          | Spice House    | 22.5750  | 88.3650   |

**PostGIS table creation:**

```sql
CREATE TABLE restaurants (
    restaurant_id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    location GEOGRAPHY(POINT, 4326)
);
```

**Insert sample data:**

```sql
INSERT INTO restaurants (name, location)
VALUES
(
 'ABC Restaurant',
 ST_SetSRID(
   ST_MakePoint(88.3640, 22.5730),
   4326
 )::geography
),
(
 'XYZ Restaurant',
 ST_SetSRID(
   ST_MakePoint(88.3700, 22.5800),
   4326
 )::geography
),
(
 'Food Corner',
 ST_SetSRID(
   ST_MakePoint(88.4100, 22.6200),
   4326
 )::geography
);
```

**Find restaurants within 5 kilometres:**

```sql
SELECT
    name,
    ST_Distance(
        location,
        ST_SetSRID(
            ST_MakePoint(88.3639, 22.5726),
            4326
        )::geography
    ) / 1000 AS distance_km
FROM restaurants
WHERE ST_DWithin(
    location,
    ST_SetSRID(
        ST_MakePoint(88.3639, 22.5726),
        4326
    )::geography,
    5000
)
ORDER BY distance_km;
```

**Real-time application scenario:**

1. Rahul opens the application.
2. The application gets his GPS coordinates.
3. Backend sends coordinates to PostGIS.
4. PostGIS calculates distances.
5. Backend returns nearby restaurants.
6. Angular displays the restaurants on the map.

**Why this database?** Because geographical calculations are different from ordinary text or number comparisons. PostGIS provides specialized spatial operations.

---

## 8. Ledger Database – Immutable Transaction Records

**Example: Banking audit system**

Imagine Rahul transfers ₹5,000 to Priya. Your bank must maintain a reliable transaction history.

**Sample ledger data**

| Transaction ID | From  | To    | Amount | Timestamp |
|----------------|-------|-------|--------|-----------|
| T101           | Rahul | Priya | ₹5,000 | 10:00:01  |
| T102           | Priya | Amit  | ₹2,000 | 10:05:10  |
| T103           | Amit  | Rahul | ₹1,000 | 10:10:15  |

Imagine someone tries to change T101 from ₹5,000 to ₹50,000. A properly implemented tamper-evident ledger should allow unauthorized changes to be detected.

**Illustrative ledger record:**

```json
{
  "transactionId": "T101",
  "from": "Rahul",
  "to": "Priya",
  "amount": 5000,
  "currency": "INR",
  "timestamp": "2026-12-01T10:00:01",
  "previousHash": "abc123",
  "recordHash": "xyz789"
}
```

> The hash fields here are illustrative, not actual cryptographic hashes.

**Real-time application scenario:**

1. Rahul transfers ₹5,000.
2. Banking application records the transaction.
3. Ledger system maintains a tamper-evident record.
4. An auditor checks the transaction history.
5. If someone attempts unauthorized modification, integrity verification can detect it.

**Technologies:** Hyperledger Fabric and Azure Confidential Ledger.

> **Note:** A ledger can be implemented in different ways. Not every ledger uses blockchain or hash chaining.

---

## 9. Complete Sample-Data Comparison

Same e-commerce application, but the data looks different in each database.

| Database    | Actual sample data                      |
|-------------|-----------------------------------------|
| Relational  | Rahul, Order O101, ₹20,000              |
| Document    | `{name: "Samsung", ram: "8GB"}`         |
| Key-Value   | `cart:101` → shopping cart              |
| Wide-Column | `customer:101` → activity events        |
| Time-Series | 10:00:01 → CPU: 30%                     |
| Graph       | Rahul → PURCHASED → Samsung             |
| Geospatial  | Restaurant → latitude, longitude        |
| Ledger      | T101 → ₹5,000 → tamper-evident record   |
