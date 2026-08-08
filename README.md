# 🔐 Fhenix Private Voting

A privacy-preserving voting DApp built as part of my journey exploring **Fhenix Confidential Computing** and **CoFHE**.

The goal is to demonstrate how blockchain applications can provide verifiable voting while keeping individual votes confidential.

> 🚧 This project is currently under active development.

---

## 🧠 What is this?

Traditional blockchain voting has a major privacy problem:

```text
Vote
 ↓
Blockchain
 ↓
Everyone can inspect the vote
```

This project explores a different approach:

```text
User
 ↓
Select Candidate
 ↓
Encrypt Vote
 ↓
CoFHE
 ↓
Private Smart Contract
 ↓
Encrypted Vote Count
 ↓
Private Results
```

The objective is to keep individual voting information confidential while still using blockchain technology for verifiability.

---

## 🚀 Project Goals

- Build a functional voting DApp
- Explore Fhenix Confidential Computing
- Use CoFHE for encrypted computation
- Keep individual votes private
- Connect a React frontend to Solidity smart contracts
- Deploy and test on an EVM-compatible network
- Document the development process publicly

---

## 🏗️ Project Structure

```text
Private-Voting/
│
├── private-voting-dapp/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── private-voting-contracts/
│   ├── contracts/
│   ├── test/
│   ├── scripts/
│   ├── ignition/
│   ├── hardhat.config.ts
│   └── package.json
│
└── README.md
```

### Frontend

`private-voting-dapp`

Built with:

- React
- TypeScript
- Vite
- Tailwind CSS
- Wagmi
- Viem

### Smart Contracts

`private-voting-contracts`

Built with:

- Solidity
- Hardhat
- CoFHE
- Fhenix Confidential Computing
- OpenZeppelin

---

## 🔐 Privacy Architecture

The application separates public election information from confidential voting information.

### Public information

- Election title
- Election description
- Candidate names
- Election status
- Number of candidates

### Confidential information

- Individual votes
- Encrypted vote counts
- Private voting information

The confidential layer will be implemented using **CoFHE**.

---

## 🛠️ Development

### Prerequisites

- Node.js 18+
- npm
- Git
- A Web3 wallet such as MetaMask

---

## 📦 Frontend Setup

Navigate to the frontend:

```bash
cd private-voting-dapp
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

---

## ⚙️ Smart Contract Setup

Navigate to the contracts project:

```bash
cd private-voting-contracts
```

Install dependencies:

```bash
npm install
```

Compile the contracts:

```bash
npx hardhat compile
```

Run tests:

```bash
npx hardhat test
```

---

## 🧩 CoFHE

This project uses the CoFHE ecosystem to explore confidential computation.

Core packages include:

```text
@cofhe/sdk
@cofhe/hardhat-plugin
@fhenixprotocol/cofhe-contracts
```

CoFHE enables applications to work with encrypted values while performing computations without exposing the underlying data.

---

## 🗺️ Development Roadmap

### Phase 1 — Frontend

- [x] Project setup
- [x] React application
- [x] Routing
- [x] Home page
- [x] Vote page
- [x] Results page
- [x] About page
- [x] Wallet connection UI

### Phase 2 — Smart Contracts

- [x] Hardhat project setup
- [x] Solidity configuration
- [x] CoFHE dependencies
- [ ] Private voting contract
- [ ] Election creation
- [ ] Candidate management
- [ ] Encrypted voting
- [ ] Encrypted vote counting
- [ ] Results handling

### Phase 3 — Integration

- [ ] Connect frontend to contracts
- [ ] Connect CoFHE SDK
- [ ] Encrypt votes from the frontend
- [ ] Submit encrypted votes
- [ ] Display voting status
- [ ] Retrieve results

### Phase 4 — Deployment

- [ ] Deploy contracts
- [ ] Configure frontend
- [ ] Test on testnet
- [ ] Deploy frontend
- [ ] Publish demo
- [ ] Write technical documentation

---

## 🎨 Design

The UI follows a **60/30/10 color strategy** inspired by the Fhenix ecosystem.

### Primary

```text
#FFFFFF
```

### Supporting

```text
#D7907B
#6C4B5E
```

### Accent

```text
#B3679B
#087E8B
```

The goal is to maintain a clean interface while using the accent colors to highlight important actions and privacy-related elements.

---

## 📸 Screenshots

Screenshots and development progress will be added as the project evolves.

---

## 🧪 Current Status

**Status:** 🚧 In Development

The frontend foundation and Hardhat/CoFHE environment have been established.

The next major milestone is implementing and testing the confidential voting smart contract.

---

## 🎯 Why I'm Building This

I'm using this project to learn by building with Fhenix rather than only reading documentation.

The project is also part of my public developer journey where I document what I learn, the problems I encounter, and how I solve them.

---

## 👨‍💻 Developer

**Pedro**

Frontend Developer → Web3 / Confidential Computing

GitHub: [@pedrobaba](https://github.com/pedrobaba)

---

## 🔗 Project

[View the repository on GitHub](https://github.com/pedrobaba/Private-Voting.git)

---

## 🙏 Acknowledgements

Built while learning and exploring the Fhenix ecosystem and CoFHE.

- [Fhenix](https://www.fhenix.io/)
- [CoFHE Documentation](https://cofhe-docs.fhenix.zone/)

---

## 📄 License

This project is currently for educational and experimental purposes.
