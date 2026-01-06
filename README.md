
# NGO Fund Utilization Tracker

A transparent, blockchain-based platform for tracking NGO fund utilization with automated accountability and trust verification.

---

## 🎯 Overview

This project demonstrates a complete Web3 solution for NGO fund tracking, featuring:

- **Blockchain Transparency**: All transactions recorded on-chain  
- **IPFS Storage**: Decentralized storage for expense proofs  
- **Role-Based Access**: Donor, NGO, Validator, and Admin dashboards  
- **Automated Verification**: Smart contract-based fund release/freeze mechanism  
- **Modern UI**: Beautiful, animated interface built with React and Framer Motion  

---

## 🌐 Live Demo

Experience the NGO Fund Utilization Tracker in action:  

- **Live Link**: [https://sevi-fi.vercel.app/](https://sevi-fi.vercel.app/)  

> **Note**: For full Web3 interaction, ensure MetaMask is connected to the same network as the deployed smart contract (Sepolia, Mumbai, or your testnet). You can also use **Demo Mode** if the contract is not deployed – all features work with mock data.

---

## 🏗️ Architecture

```

ngo-fund-tracker/
├── contracts/          # Solidity smart contracts
├── backend/            # Node.js + Express + MongoDB API
└── frontend/           # React + Vite + Tailwind + Framer Motion

````

---

## 🚀 Tech Stack

### Frontend
- React 18 with Vite  
- Tailwind CSS for styling  
- Framer Motion for animations  
- Ethers.js for Web3 interactions  
- React Router for navigation  

### Backend
- Node.js with Express  
- MongoDB with Mongoose  
- Pinata SDK for IPFS integration  
- Multer for file uploads  

### Web3
- Solidity smart contracts  
- MetaMask wallet integration  
- Ethers.js for contract interactions  

---

## 📋 Prerequisites

- Node.js 18+ and npm  
- MongoDB (local or cloud)  
- MetaMask browser extension  
- Pinata account (optional for IPFS uploads)  

---

## 🔧 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd ngo-fund-tracker
````

### 2. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
```

Edit `.env`:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/ngo-fund-tracker
PINATA_JWT_TOKEN=your_pinata_jwt_token
PINATA_GATEWAY_URL=gateway.pinata.cloud
```

Start backend:

```bash
npm run dev
# Server runs on http://localhost:5000
```

### 3. Frontend Setup

```bash
cd ../frontend
npm install
cp .env.example .env
```

Edit `.env`:

```env
VITE_API_BASE_URL=http://localhost:5000/api
VITE_CONTRACT_ADDRESS=your_contract_address
```

Start frontend:

```bash
npm run dev
# App runs on http://localhost:3000
```

### 4. Smart Contract Deployment (Optional)

* Compile and deploy `NGOFundTracker.sol` using Hardhat, Foundry, or Remix.
* Copy the deployed contract address into `frontend/.env`.

---

## 🎮 Usage Guide

### Step 1: Connect Wallet

1. Open frontend in browser.
2. Click **Connect Wallet**.
3. Approve MetaMask connection.
4. Select your role: **Donor / NGO / Validator**.

### Step 2: Donor Flow

* Make donations (ETH) and track milestones.
* View blockchain transaction proofs.
* Check NGO trust scores.

### Step 3: NGO Flow

* Create milestones for fund requests.
* Upload expense proofs to IPFS.
* Submit milestones for verification.
* Track fund status and trust score.

### Step 4: Validator Flow

* Review pending milestones.
* Approve → release funds.
* Reject → freeze funds.
* Events emitted on blockchain.

### Step 5: Admin Flow

* Add validators.
* Register NGOs.
* Monitor overall system.

---

## 🔐 Smart Contract Features

* `donate()` → Donor donations
* `createMilestone(amount, description)` → NGO milestone creation
* `submitExpenseProof(milestoneId, ipfsHash)` → NGO uploads proof
* `approveMilestone(milestoneId)` → Validator approves milestone
* `rejectMilestone(milestoneId, reason)` → Validator rejects milestone
* `addValidator(address)` → Admin adds validator
* `registerNGO(address)` → Admin registers NGO

---

## 📁 Project Structure

```
ngo-fund-tracker/
├── contracts/
│   └── NGOFundTracker.sol
├── backend/
│   ├── models/
│   ├── routes/
│   └── server.js
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── contexts/
    │   ├── pages/
    │   ├── services/
    │   └── App.jsx
```

---

## 📝 API Endpoints

### Users

* `POST /api/users/register` - Register user
* `GET /api/users/:walletAddress` - Get user
* `PUT /api/users/:walletAddress/role` - Update role

### NGOs

* `GET /api/ngos` - Get all NGOs
* `PUT /api/ngos/:walletAddress/trust-score` - Update trust score

### Milestones

* `POST /api/milestones` - Create milestone
* `PUT /api/milestones/:id/submit-proof` - Submit expense proof
* `PUT /api/milestones/:id/verify` - Verify milestone

### Transactions

* `POST /api/transactions` - Store transaction
* `GET /api/transactions` - Get transactions

### IPFS

* `POST /api/ipfs/upload` - Upload file to IPFS
* `POST /api/ipfs/upload-json` - Upload JSON
* `GET /api/ipfs/:hash` - Get IPFS file

---

## 🧪 Demo Mode

* Simulated donations & milestones.
* No contract deployment required.
* Useful for hackathon/demo presentation.

---

## 🚨 Notes

* Ensure MetaMask network matches contract deployment.
* Pinata JWT required for IPFS uploads.
* For production: add authentication, validation, rate limiting, and audit contracts.

---

## 🎨 Features

### Frontend

* Animated dashboards
* Real-time fund tracking
* IPFS file viewing
* Trust score visualization

### Backend

* RESTful API
* MongoDB persistence
* IPFS integration
* Milestone & transaction tracking

### Smart Contract

* Fund locking/release
* Milestone management
* Event emissions
* Transparent verification

---
## our ppt solution
[[https://www.genspark.ai/agents?id=616b85a8-3bbd-4bad-a2d5-647c87fd4f1f](https://pthilyae.gensparkspace.com/)](https://pthilyae.gensparkspace.com/)
---

## 🤝 Contributing

* Improve UI/UX
* Add features or multi-chain support
* Optimize smart contracts
* Add tests

---

## 📄 License

MIT License – Free for hackathons and learning.

---

## 🎓 Learning Resources

* [Ethers.js Docs](https://docs.ethers.org/)
* [Solidity Docs](https://docs.soliditylang.org/)
* [Pinata IPFS Guide](https://docs.pinata.cloud/)
* [Framer Motion](https://www.framer.com/motion/)

---




