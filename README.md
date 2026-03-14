# Smart E-Commerce Checkout System

A microservices-based e-commerce checkout pipeline demonstrating real-world service orchestration using REST APIs, RabbitMQ messaging, MySQL persistence, and a Serverless discount function.

---

## Architecture Overview

```
Cart Service (Node.js :3001)
        ↓
Discount Function (Serverless Offline :3004)
        ↓
Payment Service (Python/Flask :3002) ──→ RabbitMQ (publish payment_processed)
        ↓
Inventory Service (Spring Boot :3003) ──→ MySQL (persist stock updates)
```

---

## Services

| Service | Tech Stack | Port |
|---|---|---|
| Cart Service | Node.js + Express | 3001 |
| Payment Service | Python + Flask | 3002 |
| Inventory Service | Java + Spring Boot | 3003 |
| Discount Function | Node.js + Serverless Offline | 3004 |
| RabbitMQ | RabbitMQ 3 Management | 5672 / 15672 |
| MySQL | MySQL 8 | 3307 |

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Node.js](https://nodejs.org/) (v18+)
- [Serverless Framework](https://www.serverless.com/) (`npm install -g serverless`)
- [Postman](https://www.postman.com/) (for API testing)

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/smart-ecom.git
cd smart-ecom
```

### 2. Start all services with Docker Compose

```bash
cd deploy
docker-compose up --build
```

Wait until all containers are running:
- `cart-1` → Cart Service on 3001
- `payment-1` → Payment Service on 3002
- `inventory-1` → Inventory Service on 3003
- `mysql-1` → MySQL database
- `rabbitmq-1` → RabbitMQ broker

### 3. Start the Discount Function (Serverless Offline)

Open a new terminal:

```bash
cd discount-function
npm install
serverless offline --httpPort 3004 --lambdaPort 3005
```

---

## API Reference & Demo Flow

Run these requests in order using Postman to demonstrate the full checkout pipeline.

---

### Step 1 — Add Inventory Items

**POST** `http://localhost:3003/inventory/update`

```json
{
  "Laptop": 10,
  "Phone": 5
}
```

---

### Step 2 — View Inventory

**GET** `http://localhost:3003/inventory/view`

Expected response:
```json
[
  { "id": 1, "name": "Laptop", "qty": 10 },
  { "id": 2, "name": "Phone", "qty": 5 }
]
```

---

### Step 3 — Add Item to Cart

**POST** `http://localhost:3001/add`

```json
{
  "item": "Laptop"
}
```

---

### Step 4 — View Cart

**GET** `http://localhost:3001/view`

Expected response:
```json
{
  "cart": ["Laptop"]
}
```

---

### Step 5 — Apply Discount Code

**POST** `http://localhost:3004/dev/apply-discount`

With discount:
```json
{ "code": "NEWYEAR" }
```
Response: `{ "discount": 0.2 }` (20% off)

Without discount:
```json
{ "code": "INVALID" }
```
Response: `{ "discount": 0 }`

---

### Step 6 — Process Payment (with discount)

**POST** `http://localhost:3002/pay`

```json
{
  "amount": 800,
  "method": "card"
}
```

Expected response:
```json
{
  "status": "ok",
  "amount": 800,
  "method": "card"
}
```

---

### Step 7 — Publish Payment Event to RabbitMQ

```bash
python payment-service/notify.py
```

This publishes a `payment_processed` event to the `events` queue.

---

### Step 8 — Verify RabbitMQ Event

Open the RabbitMQ Management Console:

```
http://localhost:15672
Username: guest
Password: guest
```

Navigate to **Queues → events** to confirm the `payment_processed` message was received.

---

### Step 9 — Verify MySQL Inventory

Connect to MySQL:

```bash
docker exec -it deploy-mysql-1 mysql -u root -psecret inventory
```

```sql
SELECT * FROM stock;
```

Confirms inventory rows are persisted in the database.

---

## Screenshots

### Cart & Inventory
- ![Add Item to Cart](pictures/cart-add.png)
- ![Add Inventory Item](pictures/inventory-add.png)
- ![View Inventory](pictures/inventory-view.png)

### Payment Flow
- ![Payment Requested](pictures/pay.png)
- ![Payment with Discount](pictures/pay with discount.png)
- ![Payment without Discount](pictures/pay without discount.png)

### System State
- ![RabbitMQ Dashboard](pictures/rabbitmq dashboard.png)
- ![MySQL DB Snapshot](pictures/database.png)

> All screenshot files are located in `pictures/` and can be updated with new captures for your final presentation.

## Project Structure

```
smart-ecom/
├── cart-service/
│   ├── index.js          # Express REST API (port 3001)
│   └── Dockerfile
├── payment-service/
│   ├── app.py            # Flask REST API (port 3002)
│   ├── notify.py         # RabbitMQ publisher
│   └── Dockerfile
├── inventory-service/
│   ├── src/              # Spring Boot application (port 3003)
│   ├── consumer.py       # RabbitMQ consumer
│   ├── pom.xml
│   └── Dockerfile
├── discount-function/
│   ├── handler.js        # Serverless Lambda function
│   └── serverless.yml    # Serverless config (port 3004)
├── deploy/
│   ├── docker-compose.yml
│   └── nginx.conf
└── README.md
```

---

## Key Concepts Demonstrated

- **Synchronous REST communication** between Cart, Payment, and Inventory services
- **Asynchronous messaging** via RabbitMQ (`payment_processed` event)
- **Serverless function** for discount logic (Serverless Framework offline mode)
- **Database persistence** using MySQL with Spring Data JPA
- **Containerized deployment** using Docker Compose
- **Microservice independence** — each service runs, scales, and fails independently

---

