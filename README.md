# Canton Morpho

**Privacy-Preserving Fixed-Rate Lending on Canton**

A DAML implementation of fixed-rate lending mechanics inspired by the Morpho protocol, designed for institutional users who require privacy, regulatory compliance, and deterministic settlement.

## Overview

Canton Morpho brings battle-tested DeFi lending primitives to the Canton blockchain, leveraging Canton's native sub-transaction privacy to enable:

- **Private Loan Positions** - Only borrower and lender see loan terms
- **Confidential Collateral** - Collateral amounts hidden from competitors
- **Sealed-Bid Liquidations** - No public liquidation hunting or MEV
- **Selective Disclosure** - Regulatory compliance without public exposure
- **Atomic Settlement** - All-or-nothing execution with no counterparty risk

## Why Canton + Morpho?

| Feature | EVM Morpho | Canton Morpho |
|---------|------------|---------------|
| Loan terms | Public | Private (borrower + lender only) |
| Collateral amounts | Public | Hidden from competitors |
| Health factors | Public (enables liquidation hunting) | Private until liquidation |
| Regulatory compliance | Manual off-chain KYC | Selective on-chain disclosure |
| Settlement | Probabilistic finality | Deterministic atomic |

## Status

🚧 **Design Phase** - See [PRD](docs/PRD-canton-morpho.md) for full specification.

## Architecture

```
LoanMarket → LoanOffer → LoanPosition → Repayment/Liquidation
     │            │             │
     │            │             └── Only borrower + lender see
     │            └── Market participants can see offers
     └── Curator controls parameters
```

## Implementation Phases

1. **Core Bilateral Loan** - Simple two-party fixed-rate lending
2. **Market Matching** - CLOB-style order book for offers
3. **Oracle Integration** - Chainlink for price feeds and automated liquidation
4. **Vault Aggregation** - Multi-market allocation (MetaMorpho equivalent)

## Getting Started

*Coming soon - Canton DevNet setup instructions*

## Documentation

- [Product Requirements Document](docs/PRD-canton-morpho.md)
- [DAML Finance Reference](https://docs.daml.com/daml-finance/index.html)
- [Canton Network Overview](https://www.canton.network/)

## Contributing

This project is in early design phase. We welcome feedback on:

- Privacy model design
- Liquidation mechanism
- Oracle integration approach
- Phase prioritization

Please open issues or PRs with your thoughts.

## License

TBD

---

*Inspired by [Morpho](https://morpho.org/) | Built on [Canton](https://www.canton.network/)*
