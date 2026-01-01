# Merkle Airdrop

A decentralized token airdrop system built using **Merkle Trees** to efficiently and securely distribute tokens to eligible users on Ethereum.

This project demonstrates how large airdrop datasets can be verified **on-chain with minimal gas cost** using cryptographic proofs.

---

## 🚀 Features

- Merkle Tree–based whitelist verification
- Gas-efficient on-chain claim validation
- Secure ERC-20 token distribution
- Protection against double claims
- Fully decentralized verification (no backend required)

---

## 🧠 How It Works

1. A list of eligible addresses and claim amounts is used to generate a **Merkle Tree** off-chain.
2. The **Merkle Root** is stored in the smart contract.
3. Users submit their **Merkle Proof** when claiming tokens.
4. The contract verifies the proof on-chain before transferring tokens.

This approach allows thousands of users to be verified with **constant on-chain storage**.

---

## 🏗️ Architecture

- **Off-chain**
  - Merkle tree generation
  - Proof generation for each user

- **On-chain**
  - Merkle root storage
  - Proof verification
  - Token transfer logic

---

## 🛠️ Tech Stack

- **Solidity** — Smart contract development  
- **Ethereum** — Blockchain network  
- **Foundry** — Testing and deployment  
- **OpenZeppelin** — ERC-20 and security utilities  
- **Merkle Proofs** — Cryptographic verification  

---

## 📦 Install & Setup

### Prerequisites
- [Foundry](https://getfoundry.sh/)
- Git

---

### 1️⃣ Install Foundry
```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

### 2️⃣ Clone the Repository
```bash
git clone https://github.com/jaineet06/Merkle-Airdrop.git
cd Merkle-Airdrop
```

### 3️⃣ Install Dependencies
```bash
make install
```

### 4️⃣ Build Contracts
```bash
forge build
```

---
    
## ⚠️ Disclaimer

This project is provided **for educational and research purposes only**, the author assume **no responsibility** for any loss or damage

Use at your **own risk**.

---

## 🔗 Links
[![portfolio](https://img.shields.io/badge/my_portfolio-000?style=for-the-badge&logo=ko-fi&logoColor=white)](https://jaineet.vercel.app/)
[![linkedin](https://img.shields.io/badge/linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jaineet-shah-5894a731b)

---

✨ Made with ❤️ and ☕ (chai) ✨