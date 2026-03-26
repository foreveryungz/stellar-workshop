# Stellar Todo DApp

**Stellar Todo DApp** - Blockchain-Based Decentralized Task Management System

---

## 🚀 Project Description

Stellar Todo DApp is a decentralized smart contract application built on the Stellar blockchain using the Soroban SDK. This project enables users to manage tasks (todos) directly on-chain, ensuring transparency, persistence, and trustless execution.

Unlike traditional task management systems that rely on centralized databases, this DApp stores all task data within smart contract storage. Each task includes a unique ID, title, and completion status, allowing users to track productivity in a decentralized environment.

---

## 🌟 Project Vision

We aim to redefine productivity tools by leveraging blockchain technology:

- **Decentralized Task Management**: Eliminate reliance on centralized servers
- **Data Ownership**: Users fully control their task data
- **Transparency**: All actions are verifiable on-chain
- **Trustless System**: No third-party dependency required
- **Immutable Logic**: Business logic enforced by smart contracts

---

## 🧩 Key Features

### 1. ✅ Task Creation
- Create new tasks with a title
- Automatically generate unique task IDs
- Default status: incomplete

### 2. 📋 Task Retrieval
- Fetch all tasks in a single function call
- Easy integration with frontend applications
- Real-time blockchain state access

### 3. 🔄 Task Status Toggle
- Mark tasks as completed or incomplete
- Efficient state updates directly on-chain

### 4. ❌ Task Deletion
- Delete tasks using their unique ID
- Immediate update to contract storage

### 5. 🔐 Blockchain Security
- Data stored on Stellar blockchain
- Tamper-proof smart contract logic
- Transparent and verifiable operations

---

## 🛠️ Smart Contract Functions

- `create_task(title)` → Create a new task
- `get_tasks()` → Retrieve all tasks
- `toggle_task(id)` → Toggle completion status
- `delete_task(id)` → Delete a task by ID

---

## 📦 Contract Details

- **Platform**: Stellar (Soroban Smart Contracts)
- **Language**: Rust
- **Storage Type**: Contract Instance Storage

---

## 🔮 Future Improvements

### 🔹 Short-Term
- Multi-user support (per wallet address)
- Authorization (prevent unauthorized access)
- Task filtering (completed / pending)
- Pagination for large datasets

### 🔹 Medium-Term
- Event logging for frontend indexing
- Off-chain indexing (The Graph-like system)
- Task categories and tagging
- Deadline & reminder system

### 🔹 Long-Term
- Token reward system for completed tasks (Gamification)
- DAO-based productivity challenges
- Cross-chain task sync
- Integration with decentralized identity (DID)

---

## ⚙️ Technical Stack

- Soroban SDK
- Rust (`#![no_std]`)
- Stellar Blockchain

---

## 🚀 Getting Started

1. Deploy the smart contract to Soroban testnet
2. Interact using available functions:

```bash
create_task("Belajar Soroban")
get_tasks()
toggle_task(1)
delete_task(1)