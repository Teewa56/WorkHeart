# WorkHeart - Onchain Proof of Service Mini App

![WorkHeart Logo](https://via.placeholder.com/150x50?text=WorkHeart)

WorkHeart is a Mini App built on **Base** that provides an onchain proof of service system. It enables users to create and complete volunteer tasks, earn NFT badges, and build a verifiable volunteer history.

## 🌟 Overview

**Proof of Heart** (a play on "Proof of Work" and "Proof of Humanity") is a decentralized application that:

- Tracks volunteer work onchain
- Issues soulbound tokens (SBTs) as proof of service
- Creates a public, verifiable impact profile
- Encourages participation in open-source and community projects

## 🚀 Core Features

| Feature | Description |
|---------|-------------|
| **Volunteer Dashboard** | View available tasks, track hours, and claim badges |
| **Task Discovery** | Browse open volunteering opportunities |
| **Proof Submission** | Submit verification (photo/QR/geo-tag) for task completion |
| **Soulbound Badges** | Mint non-transferable NFT badges for milestones |
| **Organization Portal** | NGOs can post tasks and verify completions |
| **Impact Profile** | Wallet-native resume of service history |

## 📊 Volunteer Scoring System

- **Volunteer Score**: Increases with each completed task
- **Hour Tracking**: Total volunteered hours recorded onchain
- **Badge Tiers**: Different levels based on contribution volume

## 🛠️ Technology Stack

### Smart Contracts
- **Solidity** with **Hardhat** for development and testing
- **OpenZeppelin** contracts for security standards
- **Base** blockchain for low-cost transactions

### Frontend
- **React.js** with **MiniKit** for wallet-native UI
- **OnchainKit** for wallet interactions
- **Paymaster** for gasless transactions

### Backend & Infrastructure
- **Node.js** + **Express** for backend services
- **IPFS**/**Pinata** for decentralized storage of badge metadata
- **Vercel**/**Netlify** for frontend hosting

## 📂 Project Structure

```
WorkHeart/
├── contracts/               # Smart contracts
│   ├── VolunteerRegistry.sol  # Tracks volunteer data
│   ├── TaskManager.sol        # Manages volunteer tasks
│   └── SoulboundBadge.sol     # Handles SBT minting
├── frontend/               # React application
│   ├── public/             # Static assets
│   └── src/                # Application code
│       ├── components/     # UI components
│       ├── pages/          # Application pages
│       └── hooks/          # Custom React hooks
└── backend/                # Node.js backend
    ├── controllers/        # Route controllers
    └── models/            # Data models
```

## 🔄 Workflow

1. **Organization** creates a volunteer task
2. **Volunteer** completes the task and submits proof
3. **Organization** verifies completion
4. **System** logs hours and mints SBT badge
5. **Volunteer** accumulates score and badges

## 🏆 Badge System

- **Bronze**: 1-5 completed tasks
- **Silver**: 6-15 completed tasks
- **Gold**: 16-30 completed tasks
- **Platinum**: 30+ completed tasks

## 🚀 Getting Started

### Prerequisites
- Node.js v16+
- Hardhat
- MetaMask or other Web3 wallet

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-repo/workheart.git
   cd workheart
   ```

2. Install dependencies:
   ```bash
   # For contracts
   cd contracts && npm install

   # For frontend
   cd ../frontend && npm install

   # For backend
   cd ../backend && npm install
   ```

3. Configure environment variables:
   ```bash
   cp .env.example .env
   # Fill in your configuration
   ```

### Running Locally
1. Start local blockchain:
   ```bash
   cd contracts
   npx hardhat node
   ```

2. Deploy contracts:
   ```bash
   npx hardhat run scripts/deploy.js --network localhost
   ```

3. Start frontend:
   ```bash
   cd ../frontend
   npm start
   ```

4. Start backend:
   ```bash
   cd ../backend
   npm run dev
   ```

## 📜 Smart Contract Details

### VolunteerRegistry.sol
Tracks volunteer hours and completed tasks:
```solidity
struct Volunteer {
    uint256 totalHours;
    uint256[] taskIdsCompleted;
    uint256 volunteerScore;
    bool isRegistered;
}

function registerVolunteer() external;
function logHours(address volunteer, uint256 taskId, uint256 hours) external;
function getVolunteerStats(address volunteer) external view returns (Volunteer memory);
```

### TaskManager.sol
Manages volunteer tasks:
```solidity
struct Task {
    uint256 id;
    string description;
    address org;
    uint256 rewardHours;
    bool isActive;
}

function createTask(string memory desc, uint256 hours) external;
function completeTask(address volunteer, uint256 taskId) external;
```

### SoulboundBadge.sol
Non-transferable achievement badges:
```solidity
function mintBadge(address to, uint256 taskId, string memory metadataURI) external;
function _beforeTokenTransfer(address from, address to, uint256 tokenId) internal override;
```

## 🤝 Contributing
We welcome contributions! Please fork the repository and submit pull requests.

## 📄 License
This project is licensed under the MIT License.

## 🌐 Resources
- [Base Documentation](https://docs.base.org)
- [MiniKit Documentation](https://docs.minikit.xyz)
- [OnchainKit Documentation](https://docs.onchainkit.xyz)

---

**WorkHeart** - Building verifiable onchain reputations for community contributors. ❤️