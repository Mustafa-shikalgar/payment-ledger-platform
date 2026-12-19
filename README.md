<div align="center">

# 💳 Payment Ledger Platform

A distributed payment processing system built with **Java 21**, **Spring Boot 3**, **Apache Kafka**, and **PostgreSQL**.  
Engineered for asynchronous execution, double-entry bookkeeping, idempotency, and safe concurrent transactions.

<p>
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3-brightgreen?logo=springboot&logoColor=white" alt="Spring Boot 3" />
  <img src="https://img.shields.io/badge/Apache%20Kafka-3.7.1-black?logo=apachekafka&logoColor=white" alt="Apache Kafka" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-blue?logo=postgresql&logoColor=white" alt="PostgreSQL 16" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose" />
</p>

</div>

---

## 📌 Overview

**Payment Ledger Platform** simulates a production-grade backend payment processor. Rather than executing balance transfers synchronously inside an HTTP request, the platform accepts and persists payment requests atomically, then settles them asynchronously via Apache Kafka.

**Core Design Goals:**
- **Reliable Settlement:** Atomic writes using the Transactional Outbox pattern.
- **Auditability:** Immutable double-entry bookkeeping for every completed transfer.
- **Fault Tolerance:** Idempotent consumers guarding against duplicate Kafka deliveries.
- **Concurrency Safety:** Pessimistic locking with consistent lock ordering to prevent race conditions and deadlocks.

---

## ✨ Key Features

- **Asynchronous Processing:** REST APIs accept payment requests and return immediately while settlement happens in the background.
- **Transactional Outbox Pattern:** Payment records and outbox events commit in a single PostgreSQL transaction, eliminating dual-write bugs.
- **Double-Entry Ledger:** Every transfer generates paired debit and credit entries to maintain balance integrity.
- **Idempotent Consumers:** Deduplicates retried or redelivered Kafka messages safely.
- **Deadlock Prevention:** Acquires pessimistic row-level locks on accounts in a deterministic order.
- **Interactive API Docs:** Built-in Swagger UI for exploring and testing endpoints.
- **Testing & Observability:** Integration tests powered by Testcontainers (PostgreSQL & Kafka) and load testing via k6.

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Java 21 | Core backend implementation |
| **Framework** | Spring Boot 3 | REST APIs, DI, and Kafka integration |
| **Database** | PostgreSQL 16 | Persistent storage and transactional locking |
| **Messaging** | Apache Kafka 3.7.1 | Asynchronous event streaming |
| **Caching / Infra** | Redis | Supporting infrastructure |
| **Migrations** | Flyway | Versioned database schema management |
| **Testing** | JUnit 5 & Testcontainers | Unit and containerized integration testing |
| **Load Testing** | k6 | HTTP API benchmarking |
| **DevOps** | Docker Compose | Local infrastructure orchestration |
| **Frontend** | React + Vite | Optional dashboard UI |

---

## 🏗️ Architecture

```text
Client
  │
  ▼
REST API (PaymentController → PaymentService)
  │
  ▼
PostgreSQL [Single Transaction]
  ├── Payment Record
  └── Outbox Event
  │
  ▼
Outbox Publisher
  │
  ▼
Apache Kafka
  ├──▶ Ledger Processor Consumer
  │       ├── Consistent Account Locking
  │       ├── Balance Validation
  │       ├── Double-Entry Ledger Write
  │       └── Mark Payment COMPLETED / FAILED
  │
  └──▶ Notification Consumer

```

### Payment Lifecycle

1. **Request & Validation:** Client submits a transfer; API validates payload, accounts, currency, and balance.
2. **Atomic Persist:** Payment (`PENDING`) and corresponding outbox event are saved in a single PostgreSQL transaction.
3. **Publish:** Outbox publisher relays pending events to Kafka.
4. **Consume & Lock:** Ledger processor consumes the event and locks both accounts in deterministic order.
5. **Settle:** If funds are sufficient, a `DEBIT` and `CREDIT` ledger entry are written and the payment is marked `COMPLETED` (otherwise `FAILED`).

---

## 📒 Double-Entry Bookkeeping

Every successful transfer generates two balanced ledger entries.  
*Example: Alice ($500) sends $75 to Bob ($100).*

**Ledger Entries:**

| Account | Entry Type | Amount |
| :--- | :--- | :--- |
| Alice | Debit | $75.00 |
| Bob | Credit | $75.00 |

**Resulting Balances:**

| Account | Before | After |
| :--- | :--- | :--- |
| Alice | $500.00 | $425.00 |
| Bob | $100.00 | $175.00 |

---

## 🔐 Reliability & Concurrency Strategy

| Technique | Problem Solved |
| :--- | :--- |
| **Transactional Outbox** | Prevents lost events between DB commit and Kafka publish |
| **Idempotent Consumer** | Prevents double-charging on duplicate Kafka deliveries |
| **Pessimistic Locking** | Eliminates lost updates during concurrent transfers |
| **Consistent Lock Ordering** | Prevents circular wait conditions and deadlocks |
| **Kafka Consumer Groups** | Enables independent, horizontally scalable downstream consumers |

---

## 🚀 Getting Started

### Prerequisites
- Java 21
- Maven 3.9+
- Docker Desktop
- Git
- Node.js & npm *(optional, for the frontend)*

### 1. Clone the Repository
```bash
git clone https://github.com/Mustafa-shikalgar/payment-ledger-platform.git
cd payment-ledger-platform
```

### 2. Start Infrastructure
Launch PostgreSQL, Kafka, Redis, and Kafka UI:
```bash
docker compose up -d
docker compose ps
```

### 3. Run the Backend
```bash
mvn spring-boot:run
```

### 4. Service Endpoints

| Service | URL |
| :--- | :--- |
| **Backend API** | http://localhost:8080 |
| **Swagger UI** | http://localhost:8080/swagger-ui/index.html |
| **Kafka UI** | http://localhost:8081 |

### 5. Run the Frontend *(Optional)*
```bash
cd frontend
npm install
npm run dev
```

---

## 🧪 Testing the API Flow

Use Swagger UI (`http://localhost:8080/swagger-ui/index.html`) to walk through a complete transfer:

1. **Create Alice's Account**
   ```json
   {
     "ownerName": "Alice",
     "currency": "USD",
     "initialBalance": 500.00
   }
   ```
2. **Create Bob's Account**
   ```json
   {
     "ownerName": "Bob",
     "currency": "USD",
     "initialBalance": 100.00
   }
   ```
3. **Submit a Payment** *(replace placeholders with returned account IDs)*
   ```json
   {
     "fromAccountId": "ALICE_ACCOUNT_ID",
     "toAccountId": "BOB_ACCOUNT_ID",
     "amount": 75.00,
     "currency": "USD"
   }
   ```
4. **Verify Settlement**
   - Query the payment status by ID (initially `PENDING`, transitions to `COMPLETED`).
   - Check balances: **Alice = $425.00**, **Bob = $175.00**.
   - Retrieve ledger entries for both accounts to confirm debit/credit parity.

---

## Automated Tests

Run unit and integration tests (spins up real PostgreSQL and Kafka instances via Testcontainers, including concurrent transfer checks):

```bash
mvn clean verify
```

---

## 📊 Load Testing (k6)

Benchmark measuring the **synchronous payment submission endpoint** (ingestion latency, excluding downstream async settlement):

| Metric | Result |
| :--- | :--- |
| **Virtual Users** | 60 |
| **Duration** | 2 minutes |
| **Total Requests** | 7,200 |
| **p95 Response Time** | 12.6 ms |
| **Failure Rate** | 0.00% |

*Results are from the local test environment and will vary based on hardware.*

---

## 📁 Project Structure

```text
payment-ledger-platform/
├── .github/workflows/ci.yml
├── docs/architecture.md
├── frontend/                   # React + Vite dashboard
├── loadtest/
│   ├── seed-accounts.sh
│   ├── submit-payments.js
│   └── README.md
├── src/
│   ├── main/
│   │   ├── java/com/paymentledger/
│   │   │   ├── api/            # REST controllers & DTOs
│   │   │   ├── config/         # App, Kafka & Swagger config
│   │   │   ├── domain/         # Entities & enums
│   │   │   ├── kafka/          # Producers & consumers
│   │   │   ├── repository/     # JPA repositories & locks
│   │   │   └── service/        # Business & ledger logic
│   │   └── resources/
│   │       └── db/migration/   # Flyway SQL scripts
│   └── test/                   # JUnit 5 & Testcontainers tests
├── docker-compose.yml
├── pom.xml
└── README.md
```

---

<p align="center">
  <sub>Built with Java, Spring Boot, Apache Kafka, and PostgreSQL.</sub>
</p>
