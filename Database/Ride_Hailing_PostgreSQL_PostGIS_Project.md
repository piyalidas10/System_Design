# Hands-On Project: Time-Series + Geospatial with PostgreSQL & PostGIS

Let's build a hands-on PostgreSQL project to understand both Time-Series and Geospatial databases.

We'll use one real-world application: a **ride-hailing system like Uber**.

Imagine that drivers are moving around Kolkata. Our application needs to answer two questions:

1. **Time-Series:** How many drivers were online every minute? What was the average speed or trip duration over the last hour?
2. **Geospatial:** Which available driver is closest to a customer?

The interesting part is that we can solve both problems using **PostgreSQL + PostGIS**, without initially installing two separate databases.

---

## 1. Project Architecture

```
Ride-Hailing Application
  (Angular / Node.js)
          │
          ▼
  PostgreSQL Database
  (One database, two specialized capabilities)
          │
    ┌─────┴──────────────────────────┐
    ▼                                ▼
Time-Series                      Geospatial
TimescaleDB                      PostGIS
Driver GPS history, speed,       Driver coordinates, distance,
trip metrics, timestamps         nearest-driver search
```

For the first exercise, we'll use PostgreSQL with PostGIS. TimescaleDB is an optional extension that adds specialized time-series features.

---

## 2. Install PostgreSQL + PostGIS Using Docker

Create a folder:

```
ride-hailing-db/
  docker-compose.yml
```

Put this in `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgis/postgis:16-3.4
    container_name: ride-hailing-postgres
    environment:
      POSTGRES_DB: ride_hailing
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin123
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Run:

```bash
docker compose up -d
```

Connect using pgAdmin or your PostgreSQL client:

| Setting | Value |
| :--- | :--- |
| Host | `localhost` |
| Port | `5432` |
| Database | `ride_hailing` |
| Username | `admin` |
| Password | `admin123` |

---

## 3. Build the Geospatial Database

Imagine these drivers are currently online:

| Driver | Latitude | Longitude |
| :--- | :--- | :--- |
| D101 | 22.5726 | 88.3639 |
| D102 | 22.5850 | 88.4000 |
| D103 | 22.5200 | 88.3500 |
| D104 | 22.6000 | 88.4500 |

*These are illustrative Kolkata coordinates.*

### Step 1 — Create a `drivers` table

```sql
CREATE TABLE drivers (
    driver_id VARCHAR(10) PRIMARY KEY,
    driver_name VARCHAR(100),
    is_available BOOLEAN,
    location GEOGRAPHY(POINT, 4326)
);
```

Notice this column:

```sql
location GEOGRAPHY(POINT, 4326)
```

It is not just a latitude and longitude text field. It stores a geographic point that PostGIS can use for distance calculations.

### Step 2 — Insert driver locations

```sql
INSERT INTO drivers VALUES
(
 'D101',
 'Rahul',
 TRUE,
 ST_SetSRID(ST_MakePoint(88.3639, 22.5726), 4326)::geography
),
(
 'D102',
 'Amit',
 TRUE,
 ST_SetSRID(ST_MakePoint(88.4000, 22.5850), 4326)::geography
),
(
 'D103',
 'Priya',
 TRUE,
 ST_SetSRID(ST_MakePoint(88.3500, 22.5200), 4326)::geography
),
(
 'D104',
 'Suman',
 FALSE,
 ST_SetSRID(ST_MakePoint(88.4500, 22.6000), 4326)::geography
);
```

> **Important:** `ST_MakePoint(longitude, latitude)` takes **longitude first**.

### Step 3 — Find drivers within 3 km of a customer

Suppose a customer requests a ride from this location:

- Latitude: 22.5726
- Longitude: 88.3639

```sql
SELECT
    driver_id,
    driver_name,
    ROUND(
        ST_Distance(
            location,
            ST_SetSRID(
                ST_MakePoint(88.3639, 22.5726),
                4326
            )::geography
        )::numeric
    ) AS distance_meters
FROM drivers
WHERE is_available = TRUE
AND ST_DWithin(
    location,
    ST_SetSRID(
        ST_MakePoint(88.3639, 22.5726),
        4326
    )::geography,
    3000
)
ORDER BY distance_meters;
```

This query:

1. Ignores unavailable drivers.
2. Finds drivers within 3,000 metres.
3. Calculates their distances.
4. Sorts them nearest first.

### Step 4 — Create a spatial index

```sql
CREATE INDEX idx_drivers_location
ON drivers
USING GIST (location);
```

**Why do we need this?**

Imagine you have 1 million drivers. Without a suitable index, PostgreSQL may need to examine many driver locations. The spatial index helps it narrow down the candidates.

---

## 4. Build the Time-Series Database

Now imagine every driver sends GPS and speed updates every 5 seconds.

Example:

| Driver | Time | Speed |
| :--- | :--- | :--- |
| D101 | 10:00:00 | 25 |
| D101 | 10:00:05 | 28 |
| D101 | 10:00:10 | 32 |
| D102 | 10:00:00 | 20 |
| D102 | 10:00:05 | 22 |

### Step 1 — Create a metrics table

```sql
CREATE TABLE driver_metrics (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    driver_id VARCHAR(10),
    recorded_at TIMESTAMPTZ NOT NULL,
    speed_kmph NUMERIC(6,2),
    battery_percent INTEGER
);
```

### Step 2 — Insert sample time-series data

```sql
INSERT INTO driver_metrics
(driver_id, recorded_at, speed_kmph, battery_percent)
VALUES
('D101', NOW() - INTERVAL '20 minutes', 25, 90),
('D101', NOW() - INTERVAL '15 minutes', 28, 88),
('D101', NOW() - INTERVAL '10 minutes', 32, 85),
('D102', NOW() - INTERVAL '20 minutes', 20, 95),
('D102', NOW() - INTERVAL '15 minutes', 22, 93),
('D102', NOW() - INTERVAL '10 minutes', 24, 90);
```

### Step 3 — Calculate average speed over the last 30 minutes

```sql
SELECT
    driver_id,
    AVG(speed_kmph) AS average_speed
FROM driver_metrics
WHERE recorded_at >= NOW() - INTERVAL '30 minutes'
GROUP BY driver_id;
```

### Step 4 — Calculate average speed per minute

```sql
SELECT
    date_trunc('minute', recorded_at) AS minute,
    AVG(speed_kmph) AS average_speed
FROM driver_metrics
GROUP BY minute
ORDER BY minute;
```

This is time-series analysis: we are grouping measurements according to time.

---

## 5. Why TimescaleDB If PostgreSQL Already Works?

PostgreSQL can store timestamps and perform time-based queries. A separate time-series extension becomes useful as the volume grows.

| Capability | PostgreSQL | TimescaleDB |
| :--- | :--- | :--- |
| Store timestamp data | Yes | Yes |
| SQL queries | Yes | Yes |
| Time-range filtering | Yes | Yes |
| Time-based partitioning | Manual/configuration | Specialized hypertables |
| Automatic retention policies | Custom setup | Built-in features |
| Time-series compression | General options | Specialized compression |

TimescaleDB organizes time-series data into time-partitioned chunks called **hypertables**. It can make large time-series workloads easier to manage.

---

## 6. What Happens in a Real Ride-Hailing Application?

**Customer requests a ride:**

1. **Customer sends pickup coordinates**
   Example: Latitude 22.5726, Longitude 88.3639
2. **Geospatial query finds nearby drivers**
   PostGIS searches available drivers within a radius.
3. **System selects a suitable driver**
   Business rules can consider distance, availability and driver status.
4. **Driver's location updates continuously**
   GPS updates are stored as timestamped measurements.
5. **Time-series analysis**
   Calculate speed, trip duration, and historical driving metrics.

---

## 7. Test Your Understanding

**Question 1.** Which database capability helps find the nearest available driver?

- Time-Series
- **Geospatial** ✅
- Ledger

> **Correct:** Geospatial functions calculate distances between geographic points and find nearby locations.

**Question 2.** A driver sends GPS updates every 5 seconds. Which capability helps analyze these historical measurements over time?

- Graph
- **Time-Series** ✅
- Ledger

> **Correct:** Time-series workloads organize measurements around timestamps and support time-window aggregations.

**Question 3.** Do we always need separate databases for these two requirements?

- Yes, always
- **No, PostgreSQL with extensions may handle both** ✅
- Only NoSQL can handle both

> **Correct:** PostGIS adds spatial functionality, and TimescaleDB adds specialized time-series functionality. Whether to add them depends on workload and scale.

**Score: 3/3**

---

## Recommendation

First run the PostGIS examples in your local PostgreSQL. Once you understand spatial queries and timestamp queries, we can add TimescaleDB and compare how it handles large volumes of data.
