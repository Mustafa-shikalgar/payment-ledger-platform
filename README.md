💳 Payment Ledger Platform
<p align="center">
  **A Distributed Payment Processing & Double-Entry Ledger System**
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3-brightgreen?logo=springboot" />
  <img src="https://img.shields.io/badge/Apache%20Kafka-Event%20Driven-black?logo=apachekafka" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-blue?logo=postgresql" />
  <img src="https://img.shields.io/badge/Docker-Compose-blue?logo=docker" />
</p>

A distributed payment processing and double-entry ledger service.

Submitting a payment is a fast, synchronous API call. Actual money movement happens asynchronously through Kafka, with a transactional outbox, idempotent consumers, and deadlock-free concurrency control to maintain correctness under concurrent load.

Built to be run, tested, and load-tested locally.

📌 Table of Contents
Features

Tech Stack

Architecture

Payment Flow

Balance Request Flow

Getting Started

Try It

Frontend

Testing

Load Testing

Benchmark Results

Design Decisions

Project Structure

✨ Features
Create and manage accounts.

Transfer money between accounts.

Check account balances.

Track payment status.

Maintain double-entry ledger records.

Asynchronous payment processing using Kafka.

Transactional Outbox Pattern.

Idempotent payment processing.

Pessimistic locking for concurrent transactions.

Independent Kafka consumer groups.

Automated integration testing with Testcontainers.

Performance testing with k6.

🛠️ Tech Stack
Technology	Purpose
Java 21	Backend development
Spring Boot 3	REST APIs and business logic
PostgreSQL	Database
Apache Kafka	Asynchronous event processing
Redis	In-memory data store
Flyway	Database migrations
JUnit 5 & Mockito	Unit testing
Testcontainers	Integration testing
k6	Load testing
Docker Compose	Infrastructure management
React + Vite	Frontend dashboard

🏗️ Architecture
The application follows an event-driven payment processing architecture.

See docs/architecture.md for the complete request flow and design decisions.

High-Level Architecture
                 Client / Frontend
                        |
                        v
                 Spring Boot API
                        |
                        v
                    PostgreSQL
                        |
                 Transactional Outbox
                        |
                        v
                  Outbox Publisher
                        |
                        v
                   Apache Kafka
                        |
              +---------+---------+
              |                   |
              v                   v
        Ledger Processor    Notification Service
              |
              v
          PostgreSQL
              |
       +------+------+
       |             |
    Accounts    Ledger Entries
🔄 Payment Processing Flow
POST /api/v1/payments validates and saves the payment as PENDING, along with an outbox event, in one database transaction.

The API immediately returns 202 Accepted.

A background publisher sends the outbox event to the Kafka topic payments.submitted, keyed by source account ID.

The ledger-processor consumer processes the payment.

Both accounts are locked in a consistent order.

The sender is debited and the receiver is credited.

Two ledger entries are created.

Payment status becomes COMPLETED or FAILED.

An independent notification-service consumer reads payment completion and failure events.

Visual Flow
       User submits payment
                |
                v
          Spring Boot API
                |
                v
         Validate Payment
                |
                v
     Save Payment + Outbox Event
                |
                v
            PostgreSQL
                |
                v
         Outbox Publisher
                |
                v
           Apache Kafka
                |
                v
          Ledger Processor
                |
                v
           Lock Accounts
                |
                v
           Debit Sender
                |
                v
          Credit Receiver
                |
                v
        Create Ledger Entries
                |
                v
        Update Payment Status
                |
                v
         Payment Completed
💰 Balance Request Flow
Client requests account balance
              |
              v
        Spring Boot API
              |
              v
        Redis Cache Check
              |
         +----+----+
         |         |
         v         v
     Cache Hit  Cache Miss
         |         |
         v         v
   Return Cached  Query PostgreSQL
     Balance         |
                    v
              Fetch Balance
                    |
                    v
              Store in Redis
                    |
                    v
             Return Balance
Note: Keep this Redis caching flow only if Redis caching is actually implemented in the application code. Running Redis in Docker alone does not mean the application uses it for caching.

🚀 Getting Started
Prerequisites
Java 21

Apache Maven

Docker Desktop

Node.js and npm (for frontend)

1. Clone the Repository
git clone https://github.com/Mustafa-shikalgar/payment-ledger-platform.git

cd payment-ledger-platform
2. Start Infrastructure
docker compose up -d
This starts:

PostgreSQL

Apache Kafka (KRaft mode)

Redis

Kafka UI

3. Run the Backend
mvn spring-boot:run
Flyway automatically applies database migrations during application startup.

4. Access Services
Service	URL
Backend API	http://localhost:8080
Swagger UI	http://localhost:8080/swagger-ui/index.html
OpenAPI Docs	http://localhost:8080/v3/api-docs
Kafka UI	http://localhost:8081
🧪 Try It
Create Two Accounts
Alice:

curl -X POST localhost:8080/api/v1/accounts \
  -H 'Content-Type: application/json' \
  -d '{"ownerName":"Alice","currency":"USD","initialBalance":500.00}'
Bob:

curl -X POST localhost:8080/api/v1/accounts \
  -H 'Content-Type: application/json' \
  -d '{"ownerName":"Bob","currency":"USD","initialBalance":100.00}'
Copy the account IDs from the responses.

Submit a Payment
curl -X POST localhost:8080/api/v1/payments \
  -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "fromAccountId": "ALICE_ACCOUNT_ID",
    "toAccountId": "BOB_ACCOUNT_ID",
    "amount": 75.00,
    "currency": "USD"
  }'
Check Payment Status
curl localhost:8080/api/v1/payments/PAYMENT_ID
Payment processing is asynchronous. Check the status until it becomes COMPLETED or FAILED.

View Account Ledger
curl "localhost:8080/api/v1/accounts/ALICE_ACCOUNT_ID/ledger"
Expected Result
After a successful $75 transfer:

Account	Initial Balance	Final Balance
Alice	$500	$425
Bob	$100	$175
🖥️ Frontend
A React + Vite dashboard is available in the frontend/ directory.

It allows users to:

Create accounts.

Send payments.

View account balances.

Track payment processing.

Run the frontend:

cd frontend
npm install
npm run dev
The backend must already be running.

See frontend/README.md for more details.

✅ Testing
Run the complete test suite:

mvn clean verify
The tests include:

Unit tests using Mockito.

Ledger-processing tests.

Account lock-ordering tests.

Idempotent replay tests.

Testcontainers integration tests with real PostgreSQL and Kafka.

End-to-end HTTP → Outbox → Kafka → Consumer → Ledger testing.

Concurrent payment testing with 25 payments from one account.

The concurrency test verifies that the final account balance correctly reflects all successful payments without lost updates.

Continuous Integration
GitHub Actions runs mvn clean verify on every push using GitHub-hosted runners with Docker support.

Workflow: .github/workflows/ci.yml

⚡ Load Testing
The project includes k6 scripts for measuring payment submission performance.

./loadtest/seed-accounts.sh 50

k6 run loadtest/submit-payments.js
See loadtest/README.md for configuration and execution details.

📊 Benchmark Results
Measured using:

k6 run loadtest/submit-payments.js
Test configuration:

50 seeded accounts.

Constant arrival rate of 60 requests per second.

Test duration of 2 minutes.

Metric	Result
Sustained Throughput	3,600 requests/min
Total Requests	7,200
p95 Submission Latency	12.6 ms
Failed Request Rate	0.00%
Test Duration	120 seconds
Test Environment: MacBook Air (Apple Silicon), Docker Desktop, PostgreSQL, Kafka, Redis, and Kafka UI running locally alongside the application.

Important: These benchmark results measure the synchronous payment submission API, not end-to-end ledger settlement throughput.

The API saves the payment and outbox event in PostgreSQL and returns immediately. Actual debit and credit processing happens asynchronously through Kafka.

🧠 Design Decisions
1. Why Transactional Outbox?
Publishing directly to Kafka and saving a payment in PostgreSQL are two separate operations.

If the application crashes between these operations, the payment may be saved without its Kafka event.

The Transactional Outbox Pattern saves the payment and its event in the same database transaction. A background publisher sends the event to Kafka.

2. Why Pessimistic Locking?
Multiple payments may try to update the same account at the same time.

Using SELECT ... FOR UPDATE locks the required accounts while processing a payment.

Consistent lock ordering helps prevent deadlocks.

3. Why Kafka Partition Keys?
Kafka guarantees message ordering within a partition.

Using the source account ID as the message key ensures that payments from the same account are routed to the same partition, preserving their order.

4. Why Idempotent Consumers?
Kafka messages can be delivered more than once.

Idempotent consumers prevent duplicate processing from applying the same payment twice.

📁 Project Structure
payment-ledger-platform/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── docs/
│   └── architecture.md
│
├── frontend/
│   └── React + Vite dashboard
│
├── loadtest/
│   ├── seed-accounts.sh
│   ├── submit-payments.js
│   └── README.md
│
├── src/
│   ├── main/
│   │   ├── java/com/paymentledger/
│   │   │   ├── api/
│   │   ├── domain/
│   │   ├── repository/
│   │   ├── service/
│   │   ├── kafka/
│   │   └── config/
│   │
│   └── resources/
│       └── db/migration/
│
├── src/test/
├── docker-compose.yml
├── pom.xml
└── README.md
👨‍💻 Author
Mustafa Shikalgar

Computer Engineering Student | Backend & Distributed Systems Enthusiast

GitHub: Mustafa-shikalgar

LinkedIn: Mustafa Shikalgar

<p align="center">
  **Built independently with Java, Spring Boot, Kafka and PostgreSQL.**
</p>
