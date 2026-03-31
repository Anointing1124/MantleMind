# MantleMind 🧠⚡

> **DeFi's first AI brain — scoring risk before it becomes your loss.**

MantleMind is an onchain AI risk oracle built natively on **Mantle Network** that monitors every DeFi protocol in real time, scores their risk across 14 dimensions, and protects users before disaster strikes.

![MantleMind Banner](https://img.shields.io/badge/Mantle-Network-00e5be?style=for-the-badge&logo=ethereum&logoColor=white)
![AI Powered](https://img.shields.io/badge/AI-Powered-ff6b35?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concept%20%2B%20Prototype-ffd60a?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 🚨 The Problem

In 2024 alone, **$2.8 billion** was lost to DeFi exploits, liquidity crunches, and protocol collapses — most of which were predictable.

Yet ordinary users have no early warning system:

- ❌ No real-time protocol risk monitoring
- ❌ No AI intelligence working in their favor
- ❌ 91% of users never read a smart contract audit
- ❌ Danger is only visible on Twitter — after funds are already gone

By the time a protocol collapse hits social media, it's too late.

---

## ✅ The Solution

MantleMind is an **AI agent deployed onchain on Mantle Network** that:

- Continuously watches every DeFi protocol on Mantle
- Scores risk across **14 dimensions** using 3 years of DeFi incident data
- Publishes live risk scores as a **permissionless onchain oracle feed**
- Delivers **plain-language alerts** — not raw data dumps
- Can **auto-withdraw funds** when risk crosses a user's personal threshold

> Instead of "utilization=0.91", MantleMind says:
> *"USDC utilization is critically high. If 2 more large borrowers enter, your withdrawal could be delayed 6–18 hours. Consider reducing exposure now."*

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    MantleMind Architecture               │
├──────────┬──────────────┬─────────────────┬─────────────┤
│  Layer 1 │   Layer 2    │    Layer 3      │   Layer 4   │
│  INGEST  │  AI SCORING  │  ORACLE PUBLISH │  ALERT+ACT  │
├──────────┼──────────────┼─────────────────┼─────────────┤
│ TVL      │ 14-dimension │ Onchain oracle  │ Wallet push │
│ Util %   │ risk model   │ Signed scores   │ alerts      │
│ Oracles  │ Fine-tuned   │ Permissionless  │ Auto-        │
│ Whales   │ on 3yrs data │ readable        │ withdrawal  │
└──────────┴──────────────┴─────────────────┴─────────────┘
```

**Four layers. Fully decentralized. No trusted intermediaries.**

---

## ⚙️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Chain** | Mantle Network (EVM) | Native deployment, low-fee oracle updates every block |
| **Smart Contracts** | Solidity | Oracle contract storing & publishing risk scores |
| **AI Model** | Fine-tuned LLM | Risk scoring across 14 dimensions |
| **Data Indexing** | The Graph | Live TVL, borrow rates, liquidation events |
| **Alerts** | Push Protocol + Telegram | Wallet-addressed onchain notifications |
| **Governance** | MNT-weighted | Community curation and dispute resolution |
| **Frontend** | React + ethers.js | Dashboard for wallet-connected users |

---

## 📊 Risk Scoring Dimensions

MantleMind evaluates each protocol across **14 dimensions**:

1. Liquidity Depth
2. Utilization Rate
3. Oracle Reliability & Deviation
4. Smart Contract Audit Coverage
5. Admin Key Activity
6. Whale Wallet Concentration
7. Historical Incident Record
8. Protocol Upgrade Proposals
9. Collateralization Ratio
10. Bad Debt Exposure
11. Liquidation Health
12. TVL Trend (7-day)
13. Governance Token Distribution
14. Cross-protocol Contagion Risk

---

## 🖥️ Features

### 🛡️ Real-Time Smart Contract Monitoring
Watches admin keys, upgrade proposals, and suspicious privileged transactions across all major Mantle protocols.

### 💧 Liquidity Crunch Prediction
Uses AI to forecast pool stress **4–12 hours ahead** — before withdrawal queues form.

### 🤖 Autonomous Protective Actions
With user permission, auto-withdraws funds when risk scores breach a personalized threshold.

### 📡 Permissionless Oracle Feed
Any protocol on Mantle can consume MantleMind risk scores to implement dynamic circuit breakers automatically.

### 🐳 Whale Wallet Surveillance
Tracks top holders of every protocol token. Coordinated exits trigger ecosystem-wide risk escalation alerts.

### 🗣️ Plain Language AI
Every risk score comes with a natural language explanation anyone can understand and act on.

---

## 🚀 Getting Started

### Prerequisites

```bash
node >= 18.0.0
npm >= 9.0.0
```

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/mantlemind.git

# Navigate into the project
cd mantlemind

# Install dependencies
npm install
```

### Environment Variables

Create a `.env` file in the root directory:

```env
MANTLE_RPC_URL=https://rpc.mantle.xyz
PRIVATE_KEY=your_deployer_private_key
ANTHROPIC_API_KEY=your_claude_api_key
THE_GRAPH_API_KEY=your_graph_api_key
PUSH_CHANNEL_ADDRESS=your_push_channel
```

### Deploy Oracle Contract

```bash
# Compile contracts
npx hardhat compile

# Deploy to Mantle testnet
npx hardhat run scripts/deploy.js --network mantle_testnet

# Deploy to Mantle mainnet
npx hardhat run scripts/deploy.js --network mantle_mainnet
```

### Run the Frontend

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the dashboard.

---

## 📁 Project Structure

```
mantlemind/
├── contracts/
│   ├── RiskOracle.sol          # Main oracle contract
│   ├── RiskScoreStorage.sol    # Score storage & history
│   └── interfaces/
│       └── IRiskOracle.sol     # Oracle interface
├── scripts/
│   ├── deploy.js               # Deployment script
│   └── updateScores.js         # AI score updater agent
├── ai/
│   ├── scorer.js               # Claude AI scoring engine
│   ├── dataFetcher.js          # Protocol data ingestion
│   └── prompts/
│       └── riskAnalysis.js     # AI prompt templates
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── ProtocolCard.jsx
│   │   │   └── RiskScore.jsx
│   │   └── App.jsx
│   └── package.json
├── test/
│   └── RiskOracle.test.js
├── .env.example
├── hardhat.config.js
└── README.md
```

---

## 🔗 Smart Contract — RiskOracle.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

/**
 * @title MantleMind Risk Oracle
 * @notice Stores AI-generated risk scores for Mantle DeFi protocols
 * @dev Deployed on Mantle Network — scores updated by authorized AI agent
 */
contract RiskOracle {
    struct RiskScore {
        uint8 score;          // 0-100 risk score
        uint256 timestamp;    // Last updated
        string explanation;   // AI plain-language explanation
    }

    mapping(address => RiskScore) public protocolScores;
    address public oracleUpdater;
    address public owner;

    event RiskScoreUpdated(
        address indexed protocol,
        uint8 score,
        uint256 timestamp
    );

    modifier onlyUpdater() {
        require(msg.sender == oracleUpdater, "Unauthorized");
        _;
    }

    constructor(address _updater) {
        owner = msg.sender;
        oracleUpdater = _updater;
    }

    function updateRiskScore(
        address protocol,
        uint8 score,
        string calldata explanation
    ) external onlyUpdater {
        require(score <= 100, "Score out of range");
        protocolScores[protocol] = RiskScore(
            score,
            block.timestamp,
            explanation
        );
        emit RiskScoreUpdated(protocol, score, block.timestamp);
    }

    function getRiskScore(address protocol)
        external view
        returns (uint8 score, uint256 timestamp, string memory explanation)
    {
        RiskScore memory r = protocolScores[protocol];
        return (r.score, r.timestamp, r.explanation);
    }
}
```

---

## 🗺️ Roadmap

- [x] Concept design & architecture
- [x] Interactive demo frontend
- [x] Animated explainer video
- [x] Risk oracle smart contract
- [ ] AI scoring engine (Claude integration)
- [ ] The Graph subgraph deployment
- [ ] Mantle testnet deployment
- [ ] Push Protocol alert integration
- [ ] Mainnet launch
- [ ] MNT governance integration

---

## 🏆 Submission

This project was built as a submission for the **Mantle AI Ecosystem Challenge**.

> *Design an AI Tool You'd Like to See on Mantle — What would you build if you could bring AI onchain?*

MantleMind answers that question directly: bring institutional-grade risk intelligence to every wallet on Mantle, powered by AI, secured by the network, and owned by the community.

---

## 👤 Author

Built by **Anointing** — independent Web3 builder across Mantle, StarkNet, and EVM ecosystems.

---

## 📄 License

MIT License — free to use, fork, and build on.

---

<div align="center">
  <strong>MantleMind · AI × Onchain · Built on Mantle Network</strong>
  <br>
  <em>DeFi's first AI brain — scoring risk before it becomes your loss.</em>
</div>
