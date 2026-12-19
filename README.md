💳 Payment Ledger Platform
<p align="center">
  A distributed payment processing system built with Java, Spring Boot, Kafka, and PostgreSQL.
  <br />
  Designed to handle asynchronous payments with reliable processing, double-entry bookkeeping, and concurrency control.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3-brightgreen?logo=springboot" />
  <img src="https://img.shields.io/badge/Apache%20Kafka-3.7.1-black?logo=apachekafka" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-blue?logo=postgresql" />
  <img src="https://img.shields.io/badge/Docker-Compose-blue?logo=docker" />
</p>

📌 Overview
Payment Ledger Platform is a backend application that simulates how a reliable payment processing system works.

Instead of processing every payment directly inside an API request, the application accepts the payment, stores it safely, and processes it asynchronously using Apache Kafka.

The system focuses on:

Reliable payment processing

Double-entry ledger accounting

Asynchronous event-driven architecture

Duplicate message protection

Safe concurrent transactions

Consistent account balances

✨ Features
Asynchronous Payments: Payments are accepted through REST APIs and processed in the background.

Transactional Outbox: Payment records and outgoing events are stored together in a database transaction.

Double-Entry Ledger: Every successful transfer creates corresponding debit and credit entries.

Idempotent Processing: Prevents duplicate processing when Kafka messages are delivered more than once.

Concurrency Control: Uses database locking to protect account balances during simultaneous transfers.

Deadlock Prevention: Locks accounts in a consistent order.

Kafka Messaging: Handles communication between payment processing components.

API Documentation: Interactive API documentation using Swagger UI.

Automated Testing: Includes unit and integration testing.

Load Testing: Uses k6 to test API performance.

🛠️ Tech Stack
Technology	Purpose
Java 21	Backend development
Spring Boot 3	REST APIs and application framework
PostgreSQL	Persistent data storage
Apache Kafka	Asynchronous event processing
Redis	Supporting infrastructure
Flyway	Database migrations
JUnit 5	Automated testing
Testcontainers	Integration testing
k6	Load testing
Docker Compose	Local infrastructure
React + Vite	Frontend dashboard
🏗️ Architecture
The application follows an event-driven architecture.

                  CLIENT
                    |
                    |
                    v
             REST API
                    |
                    v
          PAYMENT CONTROLLER
                    |
                    v
          PAYMENT SERVICE
                    |
                    v
          POSTGRESQL DATABASE
          +------------------+
          | Payment Record   |
          | Outbox Event     |
          +------------------+
                    |
                    v
           OUTBOX PUBLISHER
                    |
                    v
              APACHE KAFKA
                    |
          +---------+----------+
          |                    |
          v                    v
   LEDGER PROCESSOR      NOTIFICATION
          |                CONSUMER
          v
   ACCOUNT LOCKING
          |
          v
   BALANCE VALIDATION
          |
          v
   DOUBLE-ENTRY LEDGER
          |
          v
   PAYMENT COMPLETED
🔄 Payment Processing Flow
A payment moves through the following steps:

1. Payment Request

The client sends a payment request to the REST API.

2. Validation

The application validates the payment details, account information, currency, and available balance.

3. Database Transaction

The payment record and corresponding outbox event are saved together in PostgreSQL.

4. Kafka Publishing

The outbox publisher sends the payment event to the Kafka topic.

5. Payment Processing

The Kafka consumer receives the event and processes the payment.

6. Account Locking

The application locks both accounts in a consistent order to prevent conflicting concurrent updates.

7. Ledger Entries

For a successful payment, the system creates:

One debit entry for the sender.

One credit entry for the receiver.

8. Payment Status

The payment is marked as COMPLETED or FAILED.

   Payment Request
         |
         v
      Validate
         |
         v
   Save Payment + Outbox
         |
         v
   Publish Kafka Event
         |
         v
   Consume Payment Event
         |
         v
    Lock Accounts
         |
         v
   Check Available Balance
         |
         v
    +----+----+
    |         |
  Valid     Invalid
    |         |
    v         v
  Debit     FAILED
    |
    v
  Credit
    |
    v
 COMPLETED
📒 Double-Entry Ledger
The system uses double-entry bookkeeping to maintain a consistent transaction record.

For example, Alice sends $75 to Bob.

Account	Transaction	Amount
Alice	Debit	$75
Bob	Credit	$75
After a successful transfer:

Account	Before	After
Alice	$500	$425
Bob	$100	$175
Every successful transfer creates two corresponding ledger entries.

🔐 Reliability and Concurrency
The application uses several techniques to improve payment reliability.

Technique	Purpose
Transactional Outbox	Prevents losing events between database commits and message publishing
Idempotent Consumer	Protects against duplicate message processing
Database Transactions	Keeps related database changes consistent
Pessimistic Locking	Prevents conflicting account updates
Consistent Lock Ordering	Reduces deadlock risk
Kafka Consumer Groups	Supports independent event consumers
🚀 Getting Started
Prerequisites
Make sure you have installed:

Java 21

Maven

Docker Desktop

Git

Node.js and npm (for the frontend, if included)

1. Clone the Repository
git clone https://github.com/Mustafa-shikalgar/payment-ledger-platform.git

cd payment-ledger-platform
2. Start Infrastructure
Start PostgreSQL, Kafka, Redis, and Kafka UI using Docker Compose.

docker compose up -d
Check running containers:

docker compose ps
3. Start the Backend
mvn spring-boot:run
The backend should be available at:

http://localhost:8080
4. Open API Documentation
Open Swagger UI in your browser:

http://localhost:8080/swagger-ui/index.html
Use the API documentation to create accounts, submit payments, and check payment status.

5. Useful Service URLs
Service	URL
Backend API	http://localhost:8080
Swagger UI	http://localhost:8080/swagger-ui/index.html
Kafka UI	http://localhost:8081
🧪 Testing the Application
You can test the complete payment flow using Swagger UI.

Step 1: Create Alice's Account
{
  "ownerName": "Alice",
  "currency": "USD",
  "initialBalance": 500.00
}
Step 2: Create Bob's Account
{
  "ownerName": "Bob",
  "currency": "USD",
  "initialBalance": 100.00
}
Step 3: Submit a Payment
Use the account IDs returned by the previous requests.

{
  "fromAccountId": "ALICE_ACCOUNT_ID",
  "toAccountId": "BOB_ACCOUNT_ID",
  "amount": 75.00,
  "currency": "USD"
}
Step 4: Check Payment Status
Retrieve the payment status using its payment ID.

Since processing is asynchronous, the initial response may show PENDING.

Step 5: Verify Account Balances
After successful processing:

Alice's Balance: $425.00
Bob's Balance:   $175.00
You can also retrieve the ledger entries for both accounts.

🖥️ Frontend
The project includes a React + Vite dashboard (if the frontend folder is present).

To start it:

cd frontend
npm install
npm run dev
The dashboard provides a graphical interface for interacting with the payment APIs.

📊 Load Testing
The project uses k6 to measure REST API performance.

The benchmark measures the synchronous payment submission endpoint, not the complete asynchronous settlement throughput.

Metric	Result
Virtual Users	60
Test Duration	2 minutes
Total Requests	7,200
p95 Response Time	12.6 ms
Request Failure Rate	0.00%
These are recorded benchmark results from the configured test environment. Results can vary depending on hardware and system configuration.

🧱 Project Structure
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
│   │   ├── java/
│   │   │   └── com/paymentledger/
│   │   │       ├── api/
│   │   │       ├── domain/
│   │   │       ├── repository/
│   │   │       ├── service/
│   │   │       ├── kafka/
│   │   │       └── config/
│   │   │
│   │   └── resources/
│   │       └── db/migration/
│   │
│   └── test/
│
├── docker-compose.yml
├── pom.xml
└── README.md
🧪 Automated Tests
Run the test suite using:

mvn clean verify
The project uses:

JUnit 5 for testing.

Testcontainers for integration testing.

PostgreSQL and Kafka containers for testing infrastructure.

Concurrent payment scenarios to validate transaction safety.

🎯 Key Engineering Concepts
Through this project, the following backend and distributed systems concepts are implemented:

REST API development

Event-driven architecture

Asynchronous processing

Transactional Outbox Pattern

Double-Entry Bookkeeping

Idempotency

Database Transactions

Pessimistic Locking

Deadlock Prevention

Kafka Consumer Groups

Integration Testing

Load Testing


<p align="center">
  <b>Built independently with Java, Spring Boot, Kafka and PostgreSQL.</b>
</p>
