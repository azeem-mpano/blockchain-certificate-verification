
# Project Plan: Blockchain-Based Academic Certificate Verification System

## 1. Project Overview

This project develops a smart contract that allows a school to register academic certificates and allows other people to verify whether a certificate document is authentic and has not been modified.

The smart contract will be written in Solidity and tested using Remix IDE with the Remix VM environment.

## 2. Project Objectives

- Register certificates using unique certificate IDs.
- Store a SHA-256 hash for each certificate.
- Associate each certificate with a fictional student reference.
- Prevent duplicate certificate registration.
- Verify certificates by comparing submitted and registered hashes.
- Emit an event whenever a certificate is registered.

## 3. Technologies and Tools

- Solidity: smart contract programming language.
- Remix IDE: writing, compiling and deploying the contract.
- Remix VM: simulated blockchain for safe testing.
- SHA-256: generating certificate document hashes.
- Git and GitHub: source-code version control and project backup.

## 4. System Data

The system will use:

- Certificate ID: a unique identifier, such as CERT-2026-001.
- Student Reference: a fictional reference, such as STU-2026-001.
- Certificate Hash: the SHA-256 hash of the certificate document.

No real student information or real certificates will be used.

## 5. Main Smart Contract Functions

### Register Certificate
Stores a certificate ID, its hash and a fictional student reference.

### Prevent Duplicate Registration
Rejects registration when the certificate ID already exists.

### Verify Certificate
Compares a submitted hash with the registered hash and returns true or false.

### Registration Event
Emits an event when a new certificate is successfully registered.

## 6. Testing Plan

The contract will be tested using these cases:

1. Register a new certificate successfully.
2. Verify a certificate using its correct hash.
3. Verify a certificate using a modified hash.
4. Attempt to register an existing certificate ID.
5. Verify an unknown certificate ID.

Expected results will be recorded after testing in the test documentation.

## 7. Safety and Ethics

- Use Remix VM for all contract testing.
- Do not use real cryptocurrency or financial transactions.
- Do not connect a real wallet.
- Use fictional student references and certificate data.
- Never share private keys or wallet recovery phrases.

## 8. Expected Deliverables

- Solidity smart contract source code.
- Successful compilation and deployment evidence.
- Completed test results.
- Required project screenshots.
- Technical report.
- GitHub repository with meaningful commit history.

## 9. Development Status

Current stage: Project planning completed.

Next stage: Design and implement the Solidity smart contract.
