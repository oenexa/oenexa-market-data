# Architecture Specification: oenexa-market-data

> **Domain:** Trading/MarketData  
> **Status:** APPROVED & ACTIVE  
> **Classification:** Enterprise Architecture Baseline  

## 1. Domain Purpose & Responsibilities
High-frequency market data distribution service broadcasting Level 1, Level 2, and Level 3 order book snapshots and trade streams

## 2. Architectural Boundaries & Invariants
- **Single Responsibility:** oenexa-market-data manages exclusively its bounded context.
- **Data Sovereignty:** Exclusively owns its datastore (db_oenexa_market_data). Zero cross-service database access.
- **Inter-service Communication:** Strictly via REST/gRPC synchronous APIs or CloudEvents asynchronous message bus.
- **Secret Management:** Dynamically fetched via Vault; zero static credentials.

## 3. Component Architecture & Data Flow
```mermaid
flowchart LR
    Client["Client / API Gateway"] -->|"REST / gRPC"| Service["oenexa-market-data"]
    Service -->|"Read/Write"| DB[("Private Datastore")]
    Service -->|"CloudEvents"| Kafka["Kafka / NATS Event Bus"]
```
