#  LuckyBET – Decentralized Football Betting on BlockDAG

LuckyBET is a decentralized application (dApp) that brings **fairness, transparency, and speed** to football betting. Built on the **BlockDAG blockchain**, it eliminates centralized control, ensures trustless payouts, and integrates a **deflationary token model** through automatic burning.

## 🚀 Features

*  **Decentralized Football Betting** – no central authority, results verified via decentralized oracles.
*  **Smart Contracts** – automated bet placement, payouts, and commission handling.
*  **Deflationary Tokenomics** – 10% of LuckyBET’s commission is automatically burned.
*  **Instant Settlements** – payouts processed directly on-chain.
*  **Transparency** – all bets, odds, and outcomes are verifiable on BlockDAG.
*  **Wallet Integration** – connect your BlockDAG wallet seamlessly.

## 📂 Project Structure

```bash
LuckyBET/
│
├── contracts/          # Smart contracts (Solidity / Vyper)
│   ├── LuckyBet.sol    # Core betting contract
│   └── Token.sol       # BDAG-based token (with burn mechanism)
│
├── frontend/           # User interface (React/Next.js or plain HTML/JS)
│   ├── public/         
│   └── src/            
│
├── backend/            # Backend services (Node.js/Python)
│   ├── api/            # APIs for odds & results (via decentralized oracle)
│   └── utils/          
│
├── scripts/            # Deployment & testing scripts
│
├── tests/              # Smart contract and dApp tests
│
├── README.md           # Project documentation
└── package.json        # Dependencies & scripts
```



##  Tokenomics

* **Token Name**: LuckyBET Token (LBT)
* **Blockchain**: BlockDAG
* **Total Supply**: 1,000,000 LBT
* **Burn Mechanism**: 10% of platform commission automatically burned.
* **Utility**:

  * Placing bets
  * Staking for rewards
  * Governance (future DAO model)

### Distribution

* **50%** – Betting Liquidity
* **20%** – Team & Development
* **15%** – Marketing & Partnerships
* **10%** – Community Rewards
* **5%** – Reserve

---

## Installation & Setup

1. Clone the repo:

   ```bash
   git clone https://github.com/<your-org>/LuckyBET.git
   cd LuckyBET
   ```
2. Install dependencies:

   ```bash
   npm install
   ```
3. Deploy smart contracts:

   ```bash
   npx hardhat run scripts/deploy.js --network <network>
   ```
4. Start frontend:

   ```bash
   npm run dev
   ```
##  Security & Transparency

* **Audited Smart Contracts** (recommended before mainnet launch).
* **Decentralized Oracles** for unbiased football results.
* **Open Source** – community-driven development.

## Roadmap

*  MVP (betting smart contract + frontend)
*  Wallet connection & payouts
*  Integrate decentralized oracles
*  Launch Beta version with testnet betting
*  Mainnet release on BlockDAG

## Contribution

1. Fork the repo.
2. Create a feature branch.
3. Submit a PR.

---

## 📜 License

This project is licensed under the **MIT License**.
