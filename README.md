# 🟧 OrangeVault Protocol

**OrangeVault** is a next-generation Bitcoin-native lending protocol built on the **Stacks Layer 2**. It enables permissionless, over-collateralized borrowing using STX as collateral while leveraging institutional-grade risk controls, autonomous liquidation engines, and a modular, upgradeable smart contract architecture.

---

## 🚀 System Overview

OrangeVault bridges the gap between Bitcoin’s security and modern decentralized finance (DeFi) primitives by enabling users to:

- **Deposit STX as collateral** into a decentralized vault
- **Borrow STX** against collateral with dynamic collateral ratios
- **Repay and manage loans** permissionlessly
- **Liquidate undercollateralized positions** through incentivized public actors
- **Access real-time protocol metrics** for transparent risk visibility

### Key Features

- 📐 **Over-Collateralized Borrowing**: Enforced via dynamic risk parameters
- ⚖️ **Autonomous Liquidation Engine**: Protects solvency through on-chain enforcement
- 🔐 **Bitcoin-Secured Layer 2**: Powered by the Stacks blockchain
- 🏛️ **Admin-Governed Risk Controls**: Adjustable protocol parameters
- 📊 **Transparent Data Layer**: On-chain tracking of user and protocol metrics

---

## 🧱 Contract Architecture

### 📄 Core Smart Contract: `orange-vault.clar`

All lending functionality is implemented in a single, modular Clarity contract which manages:

- **Collateral Management**: Deposit/Withdraw STX
- **Loan Issuance and Tracking**: Borrowing against collateral
- **Risk Parameters**: Global protocol metrics, thresholds, and ratios
- **Liquidation Logic**: Public function to liquidate unsafe positions
- **Protocol Fee and Metrics Accounting**
- **Administrative Functions**: Governance interface to update key parameters

#### 📂 Data Structures

- `user-positions` – Tracks each user's total collateral, total borrowed STX, and number of loans
- `loans` – Per-loan data (structure reserved for future loan-specific logic)
- `protocol constants` – Risk bounds, error codes, and fee limits
- `protocol variables` – Global metrics and risk configuration

---

## 🔄 Core Functions

### User-Facing Public Functions

| Function       | Description                                        |
|----------------|----------------------------------------------------|
| `deposit`      | Deposit STX as collateral                          |
| `borrow`       | Borrow STX against your collateral                 |
| `repay`        | Repay outstanding loan balance                     |
| `withdraw`     | Withdraw STX (subject to collateral ratio checks)  |
| `liquidate`    | Publicly liquidate undercollateralized users       |
| `get-user-position` | View user portfolio statistics                |
| `get-protocol-stats` | View protocol-wide risk metrics             |

### Admin-Only Public Functions

| Function                     | Description                             |
|------------------------------|-----------------------------------------|
| `set-minimum-collateral-ratio` | Update minimum required ratio         |
| `set-liquidation-threshold` | Update liquidation trigger ratio        |
| `set-protocol-fee`          | Set the protocol fee (0-10%)            |

---

## 🧠 Risk & Liquidation Logic

- **Minimum Collateral Ratio** (`min-collateral-ratio`) – Users must maintain this ratio to avoid liquidation.
- **Liquidation Threshold** (`liquidation-threshold`) – If the user's ratio falls below this value, any user can liquidate them.
- **Flash Liquidation** – Collateral is instantly transferred to the liquidator; debts and protocol states are cleared.
- **Interest Engine** – Placeholder logic exists (`calculate-interest`) for future integration of time-based interest accrual.

---

## 🛡️ Security Considerations

- 🔐 All state-altering actions (e.g., `borrow`, `repay`, `withdraw`) include **collateral safety checks**.
- 🧾 System employs **comprehensive error codes** for fault isolation.
- 📈 Future upgrades may include **oracle-based pricing**, **multi-collateral support**, and **NFT-based debt instruments**.

---

## 🧪 Testing & Deployment

### Prerequisites

- Clarity development environment (`clarinet`)
- Stacks CLI for interaction

### Run Locally

```bash
clarinet test
clarinet check
clarinet console
````

### Deployment Steps

1. Update constants and administrative address (`CONTRACT-OWNER`)
2. Compile using `clarinet build`
3. Deploy to testnet or mainnet via Hiro wallet or Stacks CLI

---

## ✅ Future Improvements

- 📡 Integration with Chainlink oracles via Stacks 2.1 for real-time pricing
- 🧮 Interest accrual engine based on block height differentials
- 🧱 NFT loan vaults and synthetic instruments
- 🪙 Multi-asset collateral (e.g., xBTC, USDA, aBTC)

---

## 📬 Contact & Contribution

For bug reports, feature requests, or contribution guidelines:

- 🛠 GitHub Issues: [Submit here](https://github.com/your-org/orangevault/issues)
- 🧑‍💻 Maintainers: `@yourname` on GitHub or `Stacks Discord`

---

## 📘 License

OrangeVault Protocol is open-sourced under the **MIT License**.
