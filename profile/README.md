# 🚗 Convoy

### Community-Driven Web3 Ride-Hailing Platform

> **Own the journey. Shape the network. Share the rewards.**

Convoy is reimagining urban mobility through decentralized governance, transparent economics, and progressive incentives. Built on Web3 principles, we're creating a ride-hailing platform where riders and drivers—not corporations—hold the power.

---

## 🌟 What Makes Convoy Different

- **🗳️ True Community Governance** - Token holders decide fees, features, disputes, and platform evolution
- **🎫 NFT Mobility Passports** - Your ride history unlocks progressive perks and voting power
- **🤝 Decentralized Fleet Funding** - Community-backed vehicle financing democratizes fleet ownership
- **💰 Fair Economics** - Maximum 10% platform fee (vs 25-30% traditional platforms)
- **🌐 Web-First** - No app stores, no gatekeepers, instant updates

---

## 🏗️ Architecture

### Platform Stack

- **Frontend**: Progressive Web App (React + TypeScript)
- **Blockchain**: Base or Polygon L2 (under evaluation)
- **Smart Contracts**: Solidity, Hardhat, OpenZeppelin
- **Backend**: Node.js microservices on Kubernetes
- **Storage**: IPFS for dispute evidence and metadata
- **Oracles**: Chainlink for real-world data feeds

### Key Repositories

| Repository         | Description                                           | Status            |
| ------------------ | ----------------------------------------------------- | ----------------- |
| `convoy-contracts` | Smart contracts (governance, payments, staking, NFTs) | 🟡 In Development |
| `convoy-web`       | Progressive Web App (PWA) for riders and drivers      | 🟡 In Development |
| `convoy-backend`   | Microservices (matching, payments, location)          | 🟡 In Development |
| `convoy-docs`      | Technical documentation and guides                    | 🟢 Active         |
| `convoy-sdk`       | JavaScript/TypeScript SDK for integrations            | 🔴 Planned        |
| `convoy-subgraph`  | The Graph indexer for blockchain data                 | 🔴 Planned        |

---

## 💎 Core Token: $CVY

The $CVY token powers the entire Convoy ecosystem:

- **💳 Payments** - Primary currency for rides (stablecoins also accepted)
- **🗳️ Governance** - Vote on fees, features, and platform decisions
- **🔒 Staking** - Drivers stake $CVY to ensure quality and accountability
- **📈 Value Accrual** - Platform growth benefits token holders

---

## 🎯 Key Features

### NFT Mobility Passports

Soulbound NFTs that evolve with your journey:

- **Bronze** (0-25 rides): 10% fee, 1x voting power
- **Silver** (26-100 rides): 8% fee, 1.25x voting power, priority pickup
- **Gold** (101-500 rides): 6% fee, 1.5x voting power, free cancellations
- **Platinum** (500+ rides): 4% fee, 2x voting power, VIP perks

### Decentralized Fleet Funding

**Model 1: Maintenance Funding** (Driver owns vehicle)

- Driver: 70% | Community: 20% | Platform: 10%

**Model 2: Vehicle Purchase** (Community buys vehicle)

- Driver: 60% | Community: 30% | Platform: 10%

### Community Governance

Vote on everything that matters:

- ✅ Fee structures and commission rates
- ✅ Driver stake requirements
- ✅ Dispute resolutions
- ✅ Feature prioritization
- ✅ Geographic expansion
- ✅ Treasury allocation

---

## 🚀 Getting Started

### For Developers

```bash
# Clone the monorepo
git clone https://github.com/convoy-protocol/convoy-monorepo.git
cd convoy-monorepo

# Install dependencies
npm install

# Run local development environment
npm run dev
```

### For Contributors

We welcome contributions! Check out:

- [Contributing Guidelines](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Development Setup](docs/DEVELOPMENT.md)
- [Open Issues](https://github.com/orgs/convoy-protocol/projects/1)

### For Community Members

- 🌐 **Website**: [convoy.xyz](https://convoy.xyz)
- 📚 **Docs**: [docs.convoy.xyz](https://docs.convoy.xyz)
- 🗣️ **Forum**: [gov.convoy.xyz](https://gov.convoy.xyz)
- 💬 **Discord**: [discord.gg/convoy](https://discord.gg/convoy)
- 🐦 **Twitter**: [@ConvoyRides](https://twitter.com/ConvoyRides)

---

## 🛣️ Roadmap

### Q1 2024: Foundation

- ✅ Core smart contracts development
- ✅ PWA prototype
- 🟡 Testnet deployment
- 🟡 Security audits

### Q2 2024: Beta Launch

- 🔴 Mainnet deployment
- 🔴 Pilot program (3 cities)
- 🔴 $CVY token launch
- 🔴 Initial governance proposals

### Q3-Q4 2024: Growth

- 🔴 NFT Mobility Passports live
- 🔴 Fleet funding pilot (10 vehicles)
- 🔴 Expand to 15+ cities
- 🔴 Mobile-optimized PWA enhancements

### 2025: Scale

- 🔴 Cross-chain integration
- 🔴 International expansion
- 🔴 Advanced features (scheduling, corporate accounts)
- 🔴 Full DAO autonomy

---

## 🔐 Security

Security is paramount. We implement:

- ✅ Multi-sig treasury (5-of-9 signers)
- ✅ Regular audits by leading firms (Trail of Bits, OpenZeppelin)
- ✅ Bug bounty program (up to $500k rewards)
- ✅ Timelocks on governance proposals
- ✅ Circuit breakers in critical contracts

**Found a vulnerability?** Please report it to security@convoy.xyz

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Smart contracts are licensed under GPL-3.0 to ensure they remain open and auditable.

---

## 🤝 Community & Governance

Convoy is built by the community, for the community. Every decision is transparent and democratic.

**Active Proposals**: [gov.convoy.xyz/proposals](https://gov.convoy.xyz/proposals)

**Governance Stats**:

- 📊 Total Proposals: TBD
- ✅ Passed: TBD
- ❌ Rejected: TBD
- 🗳️ Active Voters: TBD

---

## 💪 Built With

<p align="center">
  <img src="https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Ethereum-3C3C3D?style=for-the-badge&logo=ethereum&logoColor=white" />
  <img src="https://img.shields.io/badge/IPFS-65C2CB?style=for-the-badge&logo=ipfs&logoColor=white" />
  <img src="https://img.shields.io/badge/Hardhat-FFF100?style=for-the-badge&logo=hardhat&logoColor=black" />
</p>

---

## 📞 Contact

- **General Inquiries**: hello@convoy.xyz
- **Partnerships**: partners@convoy.xyz
- **Security**: security@convoy.xyz
- **Press**: press@convoy.xyz

---

<p align="center">
  <strong>Join the Convoy. Own the journey.</strong>
</p>

<p align="center">
  <a href="https://convoy.xyz">Website</a> •
  <a href="https://docs.convoy.xyz">Documentation</a> •
  <a href="https://gov.convoy.xyz">Governance</a> •
  <a href="https://discord.gg/convoy">Discord</a> •
  <a href="https://twitter.com/ConvoyRides">Twitter</a>
</p>
