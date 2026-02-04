# 🌍 Travelly Backend: Enterprise-Grade Travel & Crypto Booking Engine

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

**Travelly** is a high-performance, crypto-native booking platform backend. It orchestrates complex travel logistics—flights, car rentals, and vacation packages—by integrating industry-standard APIs with modern decentralized payment gateways.

---

## 🚀 Feature Spotlight

### ✈️ Advanced Flight Management

- **Multi-City Discovery**: Support for complex itineraries including one-way, round-trip, and multi-city search legs.
- **Real-Time Global Search**: Integrated with **Amadeus** for live location discovery (Airports/Cities) and flight offers.
- **Intelligent Pricing**: Automated 5% markup orchestration and real-time pricing confirmation before booking.
- **Granular Filtering**: Search by carrier codes, stop counts (direct/stops), price ranges, and cabin classes (Economy to First).
- **Flight Pulse**: Integrated flight status tracking for real-time schedule updates.

### 🚗 Car & Transfer Logistics

- **Geo-Aware Search**: Automated coordinate retrieval for airports to provide precise transfer options.
- **Vehicle Intelligence**: Filter by vehicle category and detailed cancellation policies.
- **Transparent Quoting**: Real-time quoted amounts with integrated platform markups.

### 🔐 Ironclad Auth & User Control

- **Atomic Registration**: Secure signup flow with **OTP email verification** and time-sensitive activation codes.
- **Flexible Identity**: Unified sign-in supporting both unique usernames and verified email addresses.
- **Secure Recovery**: Multi-step password reset with OTP verification and atomic database transactions for record safety.
- **Data Privacy**: Intelligent response sanitization using Lodash to protect sensitive user credentials.

### 📈 Platform Resilience & Engagement

- **Bot Defense Architecture**: Custom middleware layer specifically designed to identify and block automated scraping.
- **Traffic Orchestration**: Distributed rate limiting to maintain 99.9% availability during traffic spikes.
- **Engagement Engine**: Native newsletter subscription management and internal system notification center.
- **Automated Outreach**: Transactional email automation via **Brevo** for welcomes, activations, and resets.

---

## 🏗️ Technical Architecture

The system is built on a modular **Express + TypeScript** foundation, emphasizing type safety, scalability, and maintainability.

- **Clean Architecture**: Separation of concerns across Controllers, Services, Middlewares, and Models.
- **Schema-Driven Modeling**: Mongoose-backed data layer with strict validation and relational modeling.
- **Background Orchestration**: Native cron-job scheduling for automated status checks and system maintenance.
- **Observability**: Centralized logging via Winston and request tracing with Morgan.

---

## 🛠️ Tech Stack

| Domain            | Technology                        |
| :---------------- | :-------------------------------- |
| **Runtime**       | Node.js (LTS), TypeScript         |
| **Web Framework** | Express.js                        |
| **Database**      | MongoDB + Mongoose                |
| **Payments**      | Binance Pay, GatePay, NowPayments |
| **External APIs** | Duffel, Amadeus, Brevo            |
| **Security**      | JWT, BcryptJS, Express-Rate-Limit |
| **DevOps**        | Docker, Docker Compose            |

---

## ⚙️ Quick Start

### Prerequisites

- Node.js v18+
- MongoDB instance
- Docker (Optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Dev-folabi/travelly-backend.git
   cd travelly-backend
   ```
2. **Setup environment**
   ```bash
   cp .env.example .env
   # Fill in your API keys (Duffel, Amadeus, Binance, etc.)
   ```
3. **Install & Run**
   ```bash
   npm install
   npm run dev
   ```

### Running with Docker

```bash
docker-compose up --build
```

---

## 🤝 Contact & Development

**Yusuf Afolabi** – Backend Engineer  
_Specializing in scalable Node.js architectures and FinTech integrations._

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dev-folabi)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/yusufafolabi)
