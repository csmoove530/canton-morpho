# PRD: Canton Morpho - Privacy-Preserving Fixed-Rate Lending

**Version:** 0.1.0 (Draft)
**Status:** Design Phase
**Author:** [Your Name]
**Date:** 2026-02-16

---

## Executive Summary

Canton Morpho is a privacy-preserving fixed-rate lending protocol built on the Canton blockchain using DAML. It brings the battle-tested mechanics of Morpho's lending protocol to institutional users who require privacy, regulatory compliance, and deterministic settlement.

**Why Canton?**
- Native sub-transaction privacy (only stakeholders see their relevant data)
- $6T+ in tokenized assets already on Canton
- Atomic DvP/PvP eliminates counterparty risk
- Regulatory-compliant selective disclosure

**Why Morpho?**
- Proven lending primitive with $2B+ TVL on Ethereum
- Fixed-rate model ideal for institutional planning
- Minimal governance, maximum efficiency
- Clear separation of concerns (markets vs vaults)

---

## Problem Statement

### Current State
Institutional lending in DeFi faces three critical barriers:

1. **Privacy** - All loan terms, collateral amounts, and positions are public on EVM chains. Competitors can see your positions and front-run liquidations.

2. **Regulatory Uncertainty** - No on-chain mechanism for selective disclosure to auditors/regulators while maintaining privacy from competitors.

3. **Liquidation MEV** - Public health factors enable liquidation hunting and MEV extraction, increasing costs for borrowers.

### Desired State
A lending protocol where:
- Loan terms are visible only to borrower, lender, and authorized auditors
- Collateral amounts and health factors remain confidential
- Liquidations happen via sealed-bid auctions, not public hunting
- Fixed rates enable predictable institutional planning
- All actions settle atomically with no counterparty risk

---

## Goals & Non-Goals

### Goals
- [ ] Implement core bilateral lending with fixed rates
- [ ] Achieve full privacy for loan positions (only stakeholders see data)
- [ ] Support collateral custody and atomic settlement
- [ ] Enable sealed-bid liquidation auctions
- [ ] Provide selective disclosure for regulatory compliance
- [ ] Integrate with existing Canton tokenized assets

### Non-Goals (v1)
- Variable rate lending (future consideration)
- Cross-chain bridging
- Governance tokens
- Yield aggregation strategies
- Mobile/retail-focused UX

---

## Design Principles

### 1. Privacy by Default
Every design decision assumes data is private unless explicitly shared. Canton's sub-transaction privacy means parties only see the portions of transactions they're stakeholders in.

### 2. Semantic Redesign, Not Translation
DAML and Solidity have fundamentally different paradigms:

| Ethereum/Solidity | Canton/DAML |
|-------------------|-------------|
| Global mutable state | Immutable contracts with state transitions |
| Everyone replicates everything | Only stakeholders replicate relevant state |
| Public by default | Private by design |
| `msg.sender` checks | Declarative signatory/controller |
| Account model | Contract-as-UTXO model |

We redesign Morpho's semantics for DAML rather than attempting line-by-line translation.

### 3. Minimal Viable Complexity
Start with the simplest possible lending flow (bilateral fixed-rate loan) and layer complexity only when validated.

### 4. Leverage Existing Primitives
Use DAML Finance library for:
- Holdings and custody
- Settlement and DvP
- Asset lifecycle management

### 5. Institutional-First
Design for institutional requirements:
- Audit trails with selective disclosure
- Deterministic settlement times
- Integration with existing Canton tokenized assets

---

## Architecture Overview

### Core Templates

```
┌─────────────────────────────────────────────────────────────┐
│                      LoanMarket                             │
│  - Defines market parameters (assets, LLTV, IRM)            │
│  - Curator controls market configuration                    │
│  - Observers: potential lenders, regulators (optional)      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      LoanOffer                              │
│  - Lender posts capital with terms                          │
│  - Fixed rate, maturity, collateral requirements            │
│  - Visible only to market participants                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     LoanPosition                            │
│  - Active loan between borrower and lender                  │
│  - Signatories: borrower, lender (only they see it)         │
│  - Collateral held in escrow via DAML Finance Holdings      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Liquidation Auction                      │
│  - Sealed-bid auction for underwater positions              │
│  - Bids visible only to auction participants                │
│  - Winner receives collateral atomically                    │
└─────────────────────────────────────────────────────────────┘
```

### Privacy Model

| Data | Who Can See |
|------|-------------|
| Market parameters | All market participants |
| Loan offers | Market participants (configurable) |
| Active positions | Borrower + Lender only |
| Collateral amounts | Borrower + Lender + Custodian |
| Health factors | Borrower + Lender (private until liquidation) |
| Liquidation bids | Individual bidder + Auction operator |
| Regulatory reports | Parties + Designated auditors |

### Key Flows

**Loan Origination (Fixed Rate)**
```
1. Curator creates LoanMarket with parameters
2. Lender posts LoanOffer (rate, amount, maturity)
3. Borrower exercises AcceptOffer choice
4. System atomically:
   - Transfers loan amount to borrower
   - Locks collateral in escrow
   - Creates LoanPosition contract
```

**Repayment**
```
1. Borrower exercises Repay choice on LoanPosition
2. System atomically:
   - Transfers principal + interest to lender
   - Releases collateral to borrower
   - Archives LoanPosition
```

**Liquidation**
```
1. Oracle reports price that makes position unhealthy
2. System creates LiquidationAuction (sealed-bid)
3. Liquidators submit bids (private to each)
4. At auction close, highest bidder wins
5. System atomically:
   - Transfers bid amount to lender
   - Transfers collateral to winner
   - Archives LoanPosition
```

---

## Technical Specifications

### DAML Template Sketches

```daml
template LoanMarket
  with
    curator : Party
    collateralAsset : InstrumentKey
    loanAsset : InstrumentKey
    lltv : Decimal  -- Liquidation Loan-to-Value
    irmOracle : Party
    observers : [Party]
  where
    signatory curator
    observer observers

    choice CreateOffer : ContractId LoanOffer
      with
        lender : Party
        principal : Decimal
        rate : Decimal
        maturityDays : Int
      controller lender
      do
        create LoanOffer with
          market = self
          lender
          principal
          rate
          maturityDays
          ..

template LoanPosition
  with
    borrower : Party
    lender : Party
    collateralHolding : ContractId Holding
    principal : Decimal
    rate : Decimal
    originationTime : Time
    maturityTime : Time
  where
    signatory borrower, lender
    -- Only borrower and lender can see this position

    choice Repay : ()
      controller borrower
      do
        -- Calculate interest
        -- Transfer principal + interest to lender
        -- Release collateral to borrower
        pure ()

    choice Liquidate : ()
      with
        liquidator : Party
        oraclePrice : Decimal
      controller liquidator
      do
        -- Verify position is underwater
        -- Create sealed-bid auction
        pure ()
```

### Oracle Integration

- **Primary:** Chainlink on Canton (already partnered)
- **Fallback:** Pyth Network decentralized feeds
- **Privacy:** TEE-based computation for confidential price verification

### Settlement

Leverage DAML Finance for atomic settlement:
- `Daml.Finance.Settlement` for DvP
- `Daml.Finance.Holding` for collateral custody
- `Daml.Finance.Account` for party accounts

---

## Implementation Phases

### Phase 1: Core Bilateral Loan
**Scope:** Simple two-party fixed-rate loan with manual matching

- `LoanMarket` template with basic parameters
- `LoanOffer` template for lender offers
- `LoanPosition` template for active loans
- Basic repayment flow
- Manual liquidation (no oracle, admin-triggered)

**Validates:**
- DAML template patterns for lending
- Collateral custody with Holdings
- Atomic settlement mechanics

### Phase 2: Market Matching
**Scope:** Order book for automated offer matching

- CLOB-style matching engine
- Multiple offers per market
- Partial fills support
- Position aggregation

### Phase 3: Oracle & Automated Liquidation
**Scope:** Price feeds and health monitoring

- Chainlink oracle integration
- Health factor computation
- Automated liquidation triggers
- Sealed-bid auction implementation

### Phase 4: Vault Aggregation
**Scope:** MetaMorpho-equivalent for yield optimization

- Curator-managed allocation across markets
- Risk-adjusted portfolio management
- Multi-market exposure

---

## Success Metrics

| Metric | Target |
|--------|--------|
| Core templates deployed on Canton DevNet | Phase 1 complete |
| Bilateral loan flow works end-to-end | Phase 1 validation |
| No data leakage between parties | Privacy audit passed |
| Oracle integration functional | Phase 3 complete |
| Liquidation auction completes atomically | Phase 3 validation |

---

## Open Questions

1. **Interest Accrual Model:** Should interest accrue continuously (requiring periodic position updates) or be calculated at repayment/liquidation?

2. **Liquidation Threshold Privacy:** How to allow liquidators to know *something* needs liquidating without revealing exact health factors?

3. **Cross-Market Collateral:** Should collateral be usable across multiple markets (capital efficiency) or isolated (simplicity)?

4. **Regulatory Disclosure Interface:** What's the UX for selectively disclosing position data to auditors?

5. **Oracle Manipulation Resistance:** How to prevent oracle manipulation in a privacy-preserving context?

---

## References

- [Morpho Blue Whitepaper](https://docs.morpho.org/)
- [DAML Finance Documentation](https://docs.daml.com/daml-finance/index.html)
- [Canton Network Overview](https://www.canton.network/)
- [Multi-Party Agreement Pattern](https://docs.daml.com/daml/patterns/multiparty-agreement.html)
- [EquiLend 1Source on Canton](https://www.equilend.com/)

---

## Feedback Requested

We're seeking feedback on:

1. **Privacy Model** - Is the stakeholder-based privacy model sufficient for institutional requirements?
2. **Liquidation Design** - Does sealed-bid auction provide enough efficiency vs. public liquidation?
3. **Oracle Trust** - Is Chainlink + TEE sufficient, or do we need additional decentralization?
4. **Phase Prioritization** - Should any phase be re-ordered based on market demand?

Please open issues or PRs with your thoughts.

---

*This PRD is a living document and will be updated as the design evolves.*
