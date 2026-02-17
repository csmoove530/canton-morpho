# Canton Morpho: Technical Design Mapping

**Version:** 0.1.0
**Date:** 2026-02-16
**Status:** Research Complete → Ready for Implementation

---

## Executive Summary

This document provides the detailed technical mapping between Morpho's fixed-rate lending mechanics and DAML Finance patterns. The research confirms that Canton/DAML is well-suited for institutional lending with significant privacy and settlement advantages over EVM implementations.

**Key Finding:** Morpho V2's intent-based fixed-rate model maps cleanly to DAML's multi-party agreement pattern, with atomic settlement providing superior guarantees.

---

## Part 1: Morpho Architecture Deep Dive

### Three-Tier Morpho Ecosystem

```
┌─────────────────────────────────────────────────────────────┐
│  MORPHO V2 (Intent-based Fixed-Rate Lending)                │
│  - P2P fixed-rate, fixed-term loans                        │
│  - Intent matching with customizable conditions            │
│  - Cross-chain settlement capability                       │
└─────────────────────────────────────────────────────────────┘
          ↑
┌─────────────────────────────────────────────────────────────┐
│  METAMORPHO (Risk Management Layer)                         │
│  - Vault V1.0/V1.1: Isolated market aggregation            │
│  - Vault V2: Adapter-based yield aggregation               │
└─────────────────────────────────────────────────────────────┘
          ↑
┌─────────────────────────────────────────────────────────────┐
│  MORPHO BLUE V1 (Base Lending Primitive)                    │
│  - Permissionless isolated markets                         │
│  - P2P matching with pool fallback                         │
│  - Singleton immutable contract                            │
└─────────────────────────────────────────────────────────────┘
```

### Morpho V2: Intent-Based Fixed-Rate Model

**This is the model we should implement on Canton.**

**Offer Structure:**
```
Lender Offer:
- Lend 100 USDC
- For 90 days
- At minimum 4.8% APR fixed rate
- Accept collateral: wBTC, WETH, or ETH

Borrower Offer:
- Borrow 100 USDC
- For 90 days
- At maximum 5% APR fixed rate
- Using wBTC as collateral
```

**Matching Process:**
1. Users broadcast offers with multiple conditions
2. Matching engine finds compatible intents
3. When offers match, fixed-rate loan agreement created
4. Both parties know exact terms upfront

**Key Advantages for Institutional:**
- Fixed rates enable predictable planning
- No utilization curve surprises
- Direct P2P matching for large transactions

### Share-Based Accounting Model

Morpho uses dual accounting (assets + shares) for precision:

```
Share Price = Total Assets / Total Shares

As interest accrues:
- Total borrow assets increase
- Total borrow shares stay constant
- sharePrice for borrowers increases (debt accumulates)
```

**For DAML:** We'll track this via contract state updates rather than share tokens.

### LLTV & Liquidation Mechanics

```
Health Factor = (Collateral Value × LLTV) / Borrowed Amount

When Health Factor ≤ 1.0:
- Position becomes liquidatable
- Liquidators repay debt, seize collateral
- No protocol fee (entire incentive to liquidator)
```

**Morpho Innovation: Pre-Liquidation**
- Optional opt-in safety mechanism
- Borrower sets preLLTV threshold below LLTV
- Partial liquidation triggered between preLLTV and LLTV
- Prevents total position wipeout

---

## Part 2: DAML Finance Patterns for Lending

### Core DAML Finance Components

| Component | Purpose | Lending Application |
|-----------|---------|---------------------|
| **Holding** | Asset custody | Collateral representation |
| **Account** | Custody relationship | Escrow accounts, lender accounts |
| **Settlement Batch** | Atomic DvP | Loan + collateral atomic transfer |
| **Instrument** | Asset definition | Token definitions |
| **Factory** | Contract creation | Loan/position creation |

### Holding Classification

DAML Finance uses a hierarchical holding system:

- **BaseHolding.I** - Immutable, no special capabilities
- **Fungible.I** - Split/merge operations (for fungible collateral)
- **Transferable.I** - Ownership transfer (for non-fungible)
- **TransferableFungible.I** - Combined (most collateral types)

### Account Authorization Model

Accounts define custody relationships with explicit authorization:

```
Account = (Custodian, Owner)
├── Outgoing Controllers: Parties who can authorize debits
└── Incoming Controllers: Parties who can authorize credits
```

**Authorization Patterns:**

| Pattern | Use Case |
|---------|----------|
| Dual Control | Custodian + Owner both authorize |
| Owner-Controlled | Only owner controls transfers |
| Custodian-Controlled | Custodian controls all |
| Protocol-Mediated | Settlement system controls |

**For Escrow (Collateral):**
```
Escrow Account = (Custodian, EscrowParty)
- Outgoing Controllers: [Lender, Protocol]
- Incoming Controllers: [Borrower, Protocol]

Effect:
- Borrower cannot retrieve collateral unilaterally
- Lender can force liquidation via protocol
- Protocol can execute settlement
```

### Atomic Settlement (DvP)

DAML Finance's batch settlement provides atomic guarantees:

```
Settlement Workflow:

1. Create Settlement Batch with Instructions:
   - Instruction 1: Collateral from Borrower → Escrow
   - Instruction 2: Loan from Lender → Borrower

2. All parties authorize their respective instructions

3. Settler exercises Batch.Settle
   - Both instructions execute in single TX
   - Atomic: both succeed or both fail
   - No intermediate states
```

**Superior to EVM:** No router contracts needed, no partial fills, no settlement failures.

### Multi-Party Agreement Pattern

For 3+ party consent (Borrower + Lender + Protocol):

```
Workflow:
1. Initiator creates Pending contract
2. Pending = {
     signed: [Initiator],
     toSign: [Party2, Party3, ..., PartyN]
   }
3. Each party exercises Sign choice
4. When toSign becomes empty:
   - Final party signs
   - Pending archived
   - Agreement contract created
```

**Advantages:**
- No order dependency
- Scalable to n parties
- Single final contract

---

## Part 3: Concept Mapping

### Core Entity Mapping

| Morpho (Solidity) | Canton Morpho (DAML) | Notes |
|-------------------|---------------------|-------|
| Market struct | `LoanMarket` template | Defines lending parameters |
| Position struct | `LoanPosition` template | Active loan state |
| Offer (V2) | `LoanOffer` template | Pending offer |
| Oracle | External oracle service | Chainlink on Canton |
| IRM | Configurable rate rules | Fixed rates for V1 |
| msg.sender | Party + signatory | Declarative authorization |
| Mutable storage | Archive + create new | UTXO-style state |

### Operation Mapping

| Morpho Operation | DAML Pattern |
|------------------|--------------|
| `supply()` | `PostOffer` choice on `LoanMarket` |
| `borrow()` | `AcceptOffer` choice on `LoanOffer` |
| `repay()` | `Repay` choice on `LoanPosition` |
| `withdraw()` | `ReleaseCollateral` choice |
| `liquidate()` | `Liquidate` choice (protocol-authorized) |
| Interest accrual | Time-based calculation on `Repay`/`Liquidate` |

### Privacy Mapping

| Data | Morpho (EVM) | Canton Morpho | How |
|------|--------------|---------------|-----|
| Market parameters | Public | All market participants | Observer pattern |
| Loan offers | Public | Market participants | Configurable observers |
| Active positions | Public | Borrower + Lender only | Signatory pattern |
| Collateral amounts | Public | Position parties only | Sub-transaction privacy |
| Health factors | Public | Private until liquidation | Choice-level visibility |
| Liquidation bids | Public | Bidder + Auctioneer | Sealed-bid pattern |

---

## Part 4: Template Design

### LoanMarket Template

```daml
template LoanMarket
  with
    curator : Party
    collateralInstrument : InstrumentKey
    loanInstrument : InstrumentKey
    lltv : Decimal                    -- e.g., 0.85 for 85%
    minRate : Decimal                 -- Floor rate
    maxRate : Decimal                 -- Ceiling rate
    minTerm : Int                     -- Days
    maxTerm : Int                     -- Days
    observers : [Party]               -- Potential lenders
  where
    signatory curator
    observer observers

    -- Lender posts an offer to lend
    nonconsuming choice PostOffer : ContractId LoanOffer
      with
        lender : Party
        principal : Decimal
        rate : Decimal                -- Fixed APR
        termDays : Int
        collateralRatio : Decimal     -- e.g., 1.5 for 150%
      controller lender
      do
        assertMsg "Rate must be within bounds" $
          rate >= minRate && rate <= maxRate
        assertMsg "Term must be within bounds" $
          termDays >= minTerm && termDays <= maxTerm
        create LoanOffer with
          market = self
          lender
          principal
          rate
          termDays
          collateralRatio
          createdAt = getTime
```

### LoanOffer Template

```daml
template LoanOffer
  with
    market : LoanMarket
    lender : Party
    principal : Decimal
    rate : Decimal
    termDays : Int
    collateralRatio : Decimal
    createdAt : Time
  where
    signatory lender
    observer market.curator, market.observers

    -- Borrower accepts the offer, creating a loan position
    choice AcceptOffer : ContractId LoanPosition
      with
        borrower : Party
        collateralHoldingCid : ContractId Holding
      controller borrower
      do
        -- Verify collateral meets requirements
        collateralHolding <- fetch collateralHoldingCid
        let collateralValue = collateralHolding.amount
        assertMsg "Insufficient collateral" $
          collateralValue >= principal * collateralRatio

        -- Calculate maturity
        now <- getTime
        let maturity = addDays now termDays

        -- Create settlement batch for atomic DvP:
        -- 1. Collateral: Borrower → Escrow
        -- 2. Principal: Lender → Borrower
        -- (Settlement logic via DAML Finance)

        create LoanPosition with
          borrower
          lender
          market = market
          principal
          rate
          collateralAmount = collateralValue
          originationTime = now
          maturityTime = maturity

    -- Lender can cancel unfilled offer
    choice CancelOffer : ()
      controller lender
      do pure ()
```

### LoanPosition Template

```daml
template LoanPosition
  with
    borrower : Party
    lender : Party
    market : LoanMarket
    principal : Decimal
    rate : Decimal
    collateralAmount : Decimal
    originationTime : Time
    maturityTime : Time
  where
    signatory borrower, lender
    -- Only borrower and lender can see this position
    -- This is the core privacy guarantee

    -- Calculate current debt including accrued interest
    let calculateDebt : Time -> Decimal
        calculateDebt currentTime =
          let
            secondsElapsed = timeDiff currentTime originationTime
            yearsElapsed = secondsElapsed / 31536000.0
            -- Simple interest for clarity (compound in production)
            interest = principal * rate * yearsElapsed
          in principal + interest

    -- Borrower repays the loan
    choice Repay : ()
      with
        repaymentHoldingCid : ContractId Holding
      controller borrower
      do
        now <- getTime
        let totalDebt = calculateDebt now

        -- Create settlement batch for atomic DvP:
        -- 1. Repayment: Borrower → Lender
        -- 2. Collateral: Escrow → Borrower

        -- Verify repayment covers debt
        repayment <- fetch repaymentHoldingCid
        assertMsg "Insufficient repayment" $
          repayment.amount >= totalDebt

        -- Execute settlement (via DAML Finance Settlement)
        pure ()

    -- Protocol-authorized liquidation
    nonconsuming choice CheckHealth : Bool
      with
        oraclePrice : Decimal
      controller market.curator
      do
        now <- getTime
        let debt = calculateDebt now
        let collateralValue = collateralAmount * oraclePrice
        let healthFactor = (collateralValue * market.lltv) / debt
        pure $ healthFactor > 1.0

    choice Liquidate : ()
      with
        liquidator : Party
        oraclePrice : Decimal
      controller liquidator
      do
        now <- getTime
        let debt = calculateDebt now
        let collateralValue = collateralAmount * oraclePrice
        let healthFactor = (collateralValue * market.lltv) / debt

        assertMsg "Position is healthy" $ healthFactor <= 1.0

        -- Create settlement batch:
        -- 1. Collateral: Escrow → Liquidator
        -- 2. Debt repayment: Liquidator → Lender

        pure ()
```

### Escrow Account Setup

```daml
-- Using DAML Finance Account pattern
template CollateralEscrow
  with
    custodian : Party
    borrower : Party
    lender : Party
    protocol : Party
    collateralHoldingCid : ContractId Holding
    loanPositionCid : ContractId LoanPosition
  where
    signatory custodian, borrower
    observer lender, protocol

    -- Only these authorized paths for collateral release:

    -- 1. Repayment: collateral returns to borrower
    choice ReleaseOnRepayment : ContractId Holding
      controller borrower, lender
      do
        -- Verify loan is repaid (position archived)
        -- Transfer holding back to borrower
        pure collateralHoldingCid

    -- 2. Liquidation: collateral goes to liquidator
    choice ReleaseOnLiquidation : ContractId Holding
      with
        liquidator : Party
      controller protocol
      do
        -- Verify liquidation is valid
        -- Transfer holding to liquidator
        pure collateralHoldingCid
```

---

## Part 5: Settlement Integration

### Atomic Loan Origination

Using DAML Finance Settlement for atomic DvP:

```daml
-- Loan origination settlement batch
createLoanSettlement : Party -> Party -> Decimal -> Decimal -> Update (ContractId Batch)
createLoanSettlement lender borrower loanAmount collateralAmount = do
  -- Create instruction 1: Loan disbursement
  loanInstruction <- create Instruction with
    sender = lender
    receiver = borrower
    custodian = lenderCustodian
    instrument = loanInstrument
    quantity = loanAmount

  -- Create instruction 2: Collateral pledge
  collateralInstruction <- create Instruction with
    sender = borrower
    receiver = escrowParty
    custodian = borrowerCustodian
    instrument = collateralInstrument
    quantity = collateralAmount

  -- Batch executes atomically
  create Batch with
    instructions = [loanInstruction, collateralInstruction]
    settler = protocol
```

### Liquidation Settlement

```daml
-- Liquidation settlement batch
createLiquidationSettlement : Party -> Party -> Decimal -> Decimal -> Update (ContractId Batch)
createLiquidationSettlement liquidator lender debtAmount collateralAmount = do
  -- Instruction 1: Liquidator pays debt to lender
  debtInstruction <- create Instruction with
    sender = liquidator
    receiver = lender
    custodian = liquidatorCustodian
    instrument = loanInstrument
    quantity = debtAmount

  -- Instruction 2: Collateral from escrow to liquidator
  collateralInstruction <- create Instruction with
    sender = escrowParty
    receiver = liquidator
    custodian = escrowCustodian
    instrument = collateralInstrument
    quantity = collateralAmount

  -- Atomic: liquidator gets collateral only if debt paid
  create Batch with
    instructions = [debtInstruction, collateralInstruction]
    settler = protocol
```

---

## Part 6: Privacy Model Deep Dive

### Sub-Transaction Privacy

Canton's unique privacy model:

```
Transaction: Loan Origination

Sub-transaction 1 (visible to: lender, borrower, protocol):
  - Loan terms agreed
  - Position created

Sub-transaction 2 (visible to: borrower, borrower-custodian):
  - Collateral transferred from borrower account

Sub-transaction 3 (visible to: lender, lender-custodian):
  - Loan amount transferred from lender account

Sub-transaction 4 (visible to: escrow-custodian, protocol):
  - Collateral received in escrow

Result:
- Borrower sees: their collateral moved, loan received
- Lender sees: their funds moved, loan terms
- Custodians see: only their respective transfers
- No party sees complete picture except protocol
```

### Privacy vs EVM Comparison

| Scenario | EVM Morpho | Canton Morpho |
|----------|------------|---------------|
| Competitor wants to see your loan terms | ✅ Can see | ❌ Cannot see |
| Liquidation hunter monitors health factors | ✅ Can monitor | ❌ Cannot monitor |
| MEV bot front-runs liquidation | ✅ Possible | ❌ Not possible |
| Auditor needs loan history | Manual off-chain | Selective disclosure |
| Institution loan appears on explorer | ✅ Yes | ❌ No |

### Sealed-Bid Liquidation

```
Traditional EVM Liquidation:
1. Health factor visible to all
2. Liquidators race to submit TX
3. MEV extraction via priority gas auctions
4. Worst price for borrower

Canton Sealed-Bid Liquidation:
1. Position goes unhealthy (only oracle + protocol know)
2. Protocol creates LiquidationAuction contract
3. Liquidators submit sealed bids (only they + auctioneer see)
4. At deadline, highest bid wins
5. Winner pays bid amount, receives collateral
6. No front-running possible
```

---

## Part 7: Implementation Roadmap

### Phase 1: Bilateral Fixed-Rate Loan (MVP)

**Scope:** Two parties, manual matching, no oracle

**Templates:**
- `LoanMarket` - Market parameters
- `LoanOffer` - Lender posts offer
- `LoanPosition` - Active loan
- `CollateralEscrow` - Collateral custody

**Flows:**
1. Curator creates market
2. Lender posts offer
3. Borrower accepts offer → atomic settlement
4. Borrower repays → atomic settlement

**Validates:**
- DAML template patterns
- Settlement integration
- Escrow custody model

### Phase 2: Oracle Integration

**Scope:** Chainlink price feeds, automated health checks

**Components:**
- Oracle service contract
- Health monitoring daemon
- Liquidation trigger logic

**Key Challenge:** Confidential oracle queries (price feed without revealing position)

### Phase 3: Matching Engine

**Scope:** Multiple offers, automated matching

**Components:**
- Order book template
- Matching algorithm
- Partial fill support

### Phase 4: Sealed-Bid Liquidation

**Scope:** Privacy-preserving liquidation auctions

**Components:**
- `LiquidationAuction` template
- Sealed bid submission
- Winner determination
- Atomic settlement

### Phase 5: Vault Aggregation

**Scope:** Multi-market allocation (MetaMorpho equivalent)

**Components:**
- Vault template
- Curator allocation
- Performance tracking

---

## Appendix A: Interest Rate Calculation

For fixed-rate loans, interest is calculated at repayment/liquidation:

```daml
-- Simple interest (use compound for production)
calculateInterest : Decimal -> Decimal -> Time -> Time -> Decimal
calculateInterest principal rate startTime endTime =
  let
    secondsElapsed = timeDiff endTime startTime
    yearsElapsed = secondsElapsed / 31536000.0
  in principal * rate * yearsElapsed

-- Compound interest (production version)
calculateCompoundInterest : Decimal -> Decimal -> Time -> Time -> Decimal
calculateCompoundInterest principal rate startTime endTime =
  let
    secondsElapsed = timeDiff endTime startTime
    yearsElapsed = secondsElapsed / 31536000.0
    -- e^(rate * time) - 1
    multiplier = exp (rate * yearsElapsed)
  in principal * multiplier
```

## Appendix B: Health Factor Calculation

```daml
calculateHealthFactor : Decimal -> Decimal -> Decimal -> Decimal -> Decimal
calculateHealthFactor collateralAmount oraclePrice debt lltv =
  let
    collateralValue = collateralAmount * oraclePrice
    maxBorrow = collateralValue * lltv
  in maxBorrow / debt

-- Health Factor > 1.0: Healthy
-- Health Factor <= 1.0: Liquidatable
```

---

## Next Steps

1. **Set up Canton DevNet** - Development environment
2. **Implement Phase 1 templates** - Bilateral loan MVP
3. **Write test scenarios** - DAML Script tests
4. **Integrate DAML Finance** - Settlement patterns
5. **Deploy to testnet** - Validate with real transactions

---

*Document will be updated as implementation progresses.*
