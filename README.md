# UPI Offline Mesh — Demo

A Spring Boot backend that demonstrates offline UPI payments routed through a Bluetooth-style mesh network. In this project, a payment packet is encrypted, carried by untrusted intermediary devices, and delivered to the backend through a bridge node. The backend decrypts the packet, enforces idempotency, and settles the transaction.

This repository includes the server-side application and a software simulator for the mesh so the full flow can be demonstrated without actual Bluetooth hardware.

The actual Spring Boot project files are located in `UPI_Without_Internet-main/`. Run the commands below from that directory or change into it before using the Maven wrapper.

---

## Table of Contents

1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [Demo Flow](#demo-flow)
4. [Architecture](#architecture)
5. [Design Highlights](#design-highlights)
6. [File-by-file Walkthrough](#file-by-file-walkthrough)
7. [API Reference](#api-reference)
8. [Tests](#tests)
9. [Production Considerations](#production-considerations)
10. [Limitations](#limitations)
11. [Author](#author)

---

## Overview

This project is a demonstration of a deferred settlement model for UPI-style payments. It illustrates how a transaction can be carried through untrusted intermediaries while preserving confidentiality, replay resistance, and idempotent settlement.

Key properties:

- The payload is protected with hybrid encryption: RSA-OAEP for key transport and AES-256-GCM for authenticated encryption.
- Duplicate arrivals of the same packet are detected and rejected before settlement.
- A packet replay is prevented by freshness validation and idempotency tracking.

---

## Getting Started

### Prerequisites

- JDK 17 or later installed and on PATH, or `JAVA_HOME` set.
- No external database or Redis instance is required.
- Maven is provided via the project wrapper.

### Run the application

From the workspace root, change to the project directory first:

On Windows:

```cmd
cd UPI_Without_Internet-main
mvnw.cmd spring-boot:run
```

On Mac/Linux:

```bash
cd UPI_Without_Internet-main
./mvnw spring-boot:run
```

Open the dashboard at `http://localhost:8080` after the application starts.

### Run tests

```cmd
cd UPI_Without_Internet-main
mvnw.cmd test
```

---

## Demo Flow

The dashboard simulates the following sequence:

1. Compose a payment with sender, receiver, amount, and PIN.
2. Encrypt the payment instruction and inject it into the simulated mesh.
3. Propagate the packet through the mesh using gossip rounds.
4. Upload packets held by a bridge node to the backend.
5. The backend validates and settles the packet.

### How the backend processes a packet

- Computes a SHA-256 hash of the ciphertext.
- Attempts to claim the hash in the idempotency cache.
- If the packet is the first claim, decrypts it with the server private key.
- Validates the packet timestamp.
- Settles the transaction in a single database transaction.

---

## Architecture

The system includes the following logical components:

- `MeshPacket`: outer wire format containing TTL, packet metadata, and ciphertext.
- `PaymentInstruction`: encrypted payload containing the sender, receiver, amount, nonce, and timestamp.
- `HybridCryptoService`: hybrid encryption and authenticated decryption.
- `IdempotencyService`: in-memory caching for duplicate detection.
- `BridgeIngestionService`: ingestion pipeline for bridge-delivered packets.
- `SettlementService`: transactional ledger update and balance transfer.
- `MeshSimulatorService`: virtual device gossip simulation.

The backend is implemented as a Spring Boot application.

---

## Design Highlights

### Confidentiality

The encrypted payload is protected using the standard hybrid approach:

- Generate a fresh AES-256 key per packet.
- Encrypt the JSON payload with AES-256-GCM.
- Encrypt the AES key with RSA-OAEP.
- Concatenate the encrypted key, IV, and ciphertext.

AES-GCM provides authenticated encryption, so any modification of the ciphertext is detected during decryption.

### Idempotency

The backend computes the ciphertext hash before any decryption or settlement. It uses an atomic claim operation to ensure that only one of multiple concurrent deliveries is processed.

This approach is efficient and avoids duplicate settlement when the same packet is delivered by multiple bridge nodes.

### Replay protection

The decrypted payload includes a timestamp. The backend rejects packets that are older than the configured freshness window.

A unique nonce in the payload ensures that distinct payments produce distinct ciphertexts. A replay of an identical packet is detected by the idempotency cache.

---

## File-by-file Walkthrough

### Workspace files

- `README.md`: this file, at the workspace root.

### Project files in `UPI_Without_Internet-main/`

- `pom.xml`: Maven build file, Spring Boot 3.3, Java 17.
- `mvnw`, `mvnw.cmd`: Maven wrapper scripts.

### Source files

- `UpiMeshApplication.java`: Spring Boot application entry point.

#### model

- `Account.java`: account entity with optimistic locking.
- `AccountRepository.java`: repository for account operations.
- `Transaction.java`: ledger entry model.
- `TransactionRepository.java`: repository for transactions.
- `MeshPacket.java`: wire format for packets.
- `PaymentInstruction.java`: decrypted payment payload.

#### crypto

- `ServerKeyHolder.java`: RSA key generation and storage.
- `HybridCryptoService.java`: encryption and decryption implementation.

#### service

- `DemoService.java`: demo data seeding and send simulation.
- `VirtualDevice.java`: representation of a simulated device.
- `MeshSimulatorService.java`: mesh gossip simulation.
- `IdempotencyService.java`: duplicate detection cache.
- `SettlementService.java`: transaction settlement logic.
- `BridgeIngestionService.java`: packet ingestion pipeline.

#### controller

- `ApiController.java`: REST endpoints for demo operations.
- `DashboardController.java`: serves the web UI.

#### config

- `AppConfig.java`: application configuration.

### Resources

- `application.properties`: runtime settings.
- `templates/dashboard.html`: user interface for the simulation.

### Tests

- `IdempotencyConcurrencyTest.java`: concurrency and tampering tests.

---

## API Reference

| Method | Path | Description |
|---|---|---|
| GET | `/` | Dashboard UI |
| GET | `/api/server-key` | Retrieve the server RSA public key |
| GET | `/api/accounts` | Retrieve account balances |
| GET | `/api/transactions` | Retrieve latest transactions |
| GET | `/api/mesh/state` | Retrieve simulator state |
| POST | `/api/demo/send` | Simulate packet injection |
| POST | `/api/mesh/gossip` | Advance mesh gossip one round |
| POST | `/api/mesh/flush` | Upload packets held by bridge devices |
| POST | `/api/mesh/reset` | Reset simulator and idempotency cache |
| POST | `/api/bridge/ingest` | Ingest a packet from a bridge node |

### `/api/bridge/ingest` request format

```http
POST /api/bridge/ingest
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42
X-Hop-Count: 3

{
  "packetId": "550e8400-e29b-41d4-a716-446655440000",
  "ttl": 2,
  "createdAt": 1730000000000,
  "ciphertext": "base64-encoded-RSA-and-AES-blob"
}
```

### Expected response

```json
{
  "outcome": "SETTLED",
  "packetHash": "a3f8c9...",
  "reason": null,
  "transactionId": 42
}
```

---

## Tests

Run all tests with:

```cmd
mvnw.cmd test
```

Key tests included in the repository:

- `encryptDecryptRoundTrip` — verifies the encryption and decryption cycle.
- `tamperedCiphertextIsRejected` — verifies that tampered ciphertext is rejected.
- `singlePacketDeliveredByThreeBridgesSettlesExactlyOnce` — verifies that duplicate delivery is resolved exactly once.

---

## Production Considerations

This repository is a demonstration. Production changes should include:

- Durable relational database instead of H2.
- Distributed idempotency cache instead of in-memory cache.
- Secure key storage for the private key.
- Authentication and authorization for bridge nodes.
- Rate limiting and transport-layer protections.
- Real device transport instead of a simulated mesh.
- Removal of demo-only endpoints and UI.

---

## Limitations

The implementation demonstrates the core architecture, but it does not address every practical requirement:

- There is no offline proof of available balance for the receiver.
- It allows multiple packets to be created before settlement occurs.
- The mesh is simulated rather than using actual Bluetooth or Wi-Fi.
- The demo includes in-memory services and a UI that are not production-ready.

---

## Author

A.Madan
