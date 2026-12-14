\# VeriChain – Carbon Verification System



\*\*A Privacy-Preserving and Verifiable Carbon Accounting Platform for Global Supply Chains\*\*



\## Overview



VeriChain is a research-driven full-stack software prototype designed to improve the integrity, traceability and privacy of carbon emission data across supply chains.



It combines trusted data acquisition, cryptographic evidence validation, carbon emission calculation, zero-knowledge proofs and blockchain-style ledger verification.



\## Key Features



\- \*\*Edge Data Acquisition:\*\* Simulated IoT/TEE device data collection with ECDSA digital signatures.

\- \*\*Device Trust:\*\* Firmware attestation, device lifecycle checks and replay protection.

\- \*\*Evidence Validation:\*\* Digital signature verification and multi-source corroboration.

\- \*\*Carbon Accounting:\*\* Activity-based carbon emission calculations using versioned emission factors.

\- \*\*Zero-Knowledge Proofs:\*\* Pedersen commitments and range proofs for privacy-preserving compliance verification.

\- \*\*Ledger Verification:\*\* Hash-chained blocks, Merkle roots and duplicate transaction detection.

\- \*\*Digital Product Passport:\*\* Selective disclosure for public and authorized auditor views.

\- \*\*Interactive Dashboard:\*\* React and TypeScript frontend for system monitoring.



\## Technology Stack



| Component | Technologies |

|---|---|

| Backend | Python, FastAPI |

| Frontend | React, TypeScript, Vite |

| Database | SQLite, SQLAlchemy |

| Cryptography | ECDSA, SHA-256, Pedersen Commitments |

| Ledger | Hyperledger Fabric-style local simulation |

| Testing | Pytest, HTTPX |



\## Verification Workflow



1\. Edge data capture and digital signing.

2\. Device trust and evidence validation.

3\. ISO 14067-based carbon calculation.

4\. Zero-knowledge compliance proof generation.

5\. Ledger verification and recording.

6\. Digital Product Passport and selective disclosure.



\## Repository Structure



\- `Verichain/backend/` – API, cryptographic modules, database and verification services.

\- `Verichain/frontend/` – React and TypeScript dashboard.

\- `docs/architecture/` – System architecture documentation.

\- `docs/diagrams/` – Architecture and workflow diagrams.

\- `docs/implementation/` – Technical implementation documentation.

\- `docs/research/` – Selected research material.



\## Implementation Scope



VeriChain currently operates as a hardware-free, single-node software prototype.



The edge TEE device and permissioned blockchain network are simulated. Cryptographic operations, including ECDSA signing, SHA-256 hashing and software-based zero-knowledge proof generation and verification, are implemented in the application.



The project distinguishes implemented software functionality from simulated hardware and distributed infrastructure.



\## Getting Started



Installation and execution instructions will be added after the repository setup and dependency verification.



\## Project Status



Research and implementation prototype – actively maintained.

