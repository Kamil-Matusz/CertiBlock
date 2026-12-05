<p align="center">
  <img src="assets/banner.svg" alt="CertiBlock" width="100%"/>
</p>

> **Research system for evaluating the efficiency of blockchain technologies (Ethereum & Polygon) in the registration and verification of digital certificates.**

CertiBlock is a microservice-based application developed as part of a master's thesis. It compares the performance of Ethereum and Polygon networks in the context of decentralized certificate management, collecting and visualizing detailed on-chain metrics.

![CI Pipeline](https://github.com/Kamil-Matusz/CertiBlock/actions/workflows/ci.yml/badge.svg)

---

## 🎯 Key Features

- 📜 **Certificate Registration** - issue and register digital certificates on the Ethereum and Polygon blockchains
- ✅ **Certificate Verification** - verify certificate authenticity via on-chain transaction data
- 📊 **Metrics Collection** - measure and store blockchain performance data (transaction time, gas usage, cost, success rate)
- 📈 **Grafana Dashboards** - real-time comparison of Ethereum vs. Polygon metrics via InfluxDB
- 👤 **User Management** - authentication and user account handling
- 🌐 **API Gateway** - single entry point routing traffic to all backend services

---

## 🏗️ Architecture

CertiBlock follows a **microservices architecture**, with the infrastructure run via Docker Compose. The frontend talks to the backend through a **YARP API Gateway**. The Certificate Service calls the Ethereum and Polygon services over **HTTP**, and the blockchain services publish transaction metrics to the Metrics Service through **RabbitMQ**.

### Application Layer
![Application Layer](/assets/app-layer.png)

### Application Architecture
![Application Schema](/assets/app-schema.png)

## 🧩 Services

| Service | Description | Stack |
|---|---|---|
| **Gateway** | API Gateway - single entry point for all client requests | .NET 9, YARP |
| **Certificate Service** | Issues and manages digital certificates | .NET 9, MongoDB |
| **Ethereum Service** | Registers/verifies certificates on the Ethereum network | .NET 9, Nethereum, MongoDB, Hangfire |
| **Polygon Service** | Registers/verifies certificates on the Polygon network | .NET 9, Nethereum, MongoDB, Hangfire |
| **Metrics Service** | Collects and stores blockchain performance metrics | .NET 9, RabbitMQ, InfluxDB |
| **Users Service** | User registration, authentication and account management | .NET 9, PostgreSQL |
| **Frontend** | Admin panel and user interface | React 19, Vite, MUI, react-admin |

---

## 🛠️ Technology Stack

### Backend
- **.NET 9** / C# - all microservices
- **YARP** - API Gateway (routing, JWT auth, rate limiting)
- **Nethereum** - Ethereum and Polygon RPC client
- **Hangfire** - background jobs tracking transaction status and finalization
- **PostgreSQL** - relational data (users)
- **MongoDB** - document storage (certificates, blockchain transaction data)
- **RabbitMQ** - transaction metrics sent from the blockchain services to the Metrics Service
- **InfluxDB 2** - time-series storage for blockchain metrics

### Frontend
- **React 19** + **TypeScript**
- **Vite** - build tool and dev server
- **Material UI (MUI 7)**
- **react-admin** - admin panel framework
- **React Router v7**

### Infrastructure & Observability
- **Docker** / **Docker Compose** - local infrastructure
- **OpenTelemetry** + **Jaeger** - distributed tracing
- **Prometheus** - service metrics
- **Seq** - structured logging and log aggregation
- **Grafana** - metrics dashboards
- **GitHub Actions** - CI pipeline (build + test on every push/PR)

---

## 🚀 Getting Started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9)
- [Node.js 20+](https://nodejs.org/) (for frontend development)
- An Ethereum and a Polygon RPC endpoint (e.g. Infura) and a funded wallet on each network (testnets are fine)

### 1. Start Infrastructure Services

Launch all infrastructure containers (databases, message broker, monitoring):

```bash
docker compose -f compose/docker-compose.yaml up -d
```

This starts the following services:

| Service | URL |
|---|---|
| PostgreSQL | `localhost:5432` |
| MongoDB | `localhost:27017` |
| RabbitMQ Management | `http://localhost:15672` (guest/guest) |
| Seq (Logs) | `http://localhost:8081` |
| InfluxDB | `http://localhost:8086` |
| Grafana | `http://localhost:3000` (admin/admin) |
| Jaeger (Traces) | `http://localhost:16686` |
| Prometheus | `http://localhost:9090` |

Then create the MongoDB indexes:

```bash
docker exec -i certiBlock_mongo mongosh -u admin -p secret < indexes/ethereum_index.js
docker exec -i certiBlock_mongo mongosh -u admin -p secret < indexes/polygon_index.js
```

### 2. Configure the Blockchain Services

The Ethereum and Polygon services need an RPC URL and the private key of the wallet that signs transactions. Keep them out of the repository with user secrets:

```bash
dotnet user-secrets set "Ethereum:InfuraUrl" "<ethereum-rpc-url>" --project src/Ethereum/CertiBlock.Services.Ethereum.Api
dotnet user-secrets set "Ethereum:PrivateKey" "<private-key>" --project src/Ethereum/CertiBlock.Services.Ethereum.Api
dotnet user-secrets set "Polygon:InfuraUrl" "<polygon-rpc-url>" --project src/Polygon/CertiBlock.Services.Polygon.Api
dotnet user-secrets set "Polygon:PrivateKey" "<private-key>" --project src/Polygon/CertiBlock.Services.Polygon.Api
```

### 3. Run Backend Services

Open the solution in Visual Studio or Rider and run all service projects, or use the scripts. `run_backend.sh` starts every `*.Api` service (Users, Certificates, Ethereum, Polygon, Metrics); the gateway is started separately:

```bash
cd scripts
./run_backend.sh
```

```bash
dotnet run --project src/Gateway/CertiBlock.Gateway/CertiBlock.Gateway.csproj
```

The gateway listens on `http://localhost:5126`. The Users Service applies its PostgreSQL migrations on startup.

### 4. Run the Frontend

```bash
cd src_frontend
npm install
npm run dev
```

The frontend will be available at `http://localhost:5173`.

---

## 📈 Grafana Dashboards

Blockchain metrics collected in **InfluxDB** are visualised in Grafana and allow real-time comparison between Ethereum and Polygon:

- ⏱️ Inclusion time
- 🏁 Finalization time
- 🔗 Confirmations and finality
- ⛽ Gas usage
- 💰 Transaction cost
- 🩺 System health and traffic (RED metrics from Prometheus)

Dashboards and data sources (InfluxDB, Prometheus, Jaeger, Seq) are provisioned automatically from **`compose/grafana`** when the Grafana container starts. Open Grafana at `http://localhost:3000` (admin / admin) and go to **Dashboards**.

---

## 🧪 Tests

```bash
dotnet test CertiBlock.sln --verbosity normal
```

Unit test projects are located in the **`/tests`** directory.

---

## ⚙️ CI/CD

GitHub Actions pipeline (`.github/workflows/ci.yml`) runs on every push and pull request:

1. Checkout code
2. Set up .NET 9
3. Restore dependencies
4. Build solution
5. Run all tests

---

## 📁 Project Structure

```
CertiBlock/
├── src/
│   ├── Certificate/        # Certificate microservice
│   ├── Ethereum/           # Ethereum blockchain service
│   ├── Polygon/            # Polygon blockchain service
│   ├── Metrics/            # Metrics collection service
│   ├── Users/              # User management service
│   ├── Gateway/            # API Gateway
│   └── Shared/             # Shared libraries & contracts
├── src_frontend/           # React frontend application
├── compose/
│   ├── docker-compose.yaml # Infrastructure services
│   ├── grafana/            # Grafana dashboards & provisioning
│   └── prometheus/         # Prometheus configuration
├── indexes/                # MongoDB index scripts
├── assets/                 # README images
├── tests/                  # Unit tests
├── scripts/                # Utility scripts
└── CertiBlock.sln          # .NET solution file
```

---

## 📄 License

This project was created for academic research purposes as part of a master's thesis.
