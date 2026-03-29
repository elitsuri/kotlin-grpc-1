# Kotlin gRPC 1

> gRPC microservice with Kotlin, Protobuf, and PostgreSQL

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Kotlin, Ktor, MongoDB, KMongo, Docker

## 🏗️ Architecture
Backend service with Kotlin, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/kotlin-grpc-1
cd kotlin-grpc-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
