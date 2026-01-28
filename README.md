# Lab 4 — Distributed Transactions (2PC / 3PC)

This project implements **Two-Phase Commit (2PC)** and **Three-Phase Commit (3PC)**
protocols for distributed transactions using Python standard library only.

The system consists of one coordinator and multiple participants communicating via HTTP.
Each transaction updates a distributed key-value store and must be committed atomically.

---

## What is implemented

- Two-Phase Commit (2PC)
- Blocking failure scenario in 2PC
- Three-Phase Commit (3PC)
- Non-blocking coordinator crash scenario in 3PC

