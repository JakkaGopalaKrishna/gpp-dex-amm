# DEX AMM Project

## Overview
This project implements a simplified **Decentralized Exchange (DEX)** using the **Automated Market Maker (AMM)** model, inspired by Uniswap V2.  
It allows users to swap tokens, provide liquidity, and earn fees — all without order books or centralized intermediaries.

The DEX uses the **constant product formula (x * y = k)** to determine prices and ensure continuous liquidity.

---

## Features
- Initial and subsequent liquidity provision
- Liquidity removal with proportional share calculation
- Token swaps using constant product formula (x * y = k)
- 0.3% trading fee distributed to liquidity providers
- LP token minting and burning (internal accounting)
- Full Hardhat test suite (25+ tests)
- Dockerized setup for reproducible builds

---

## Architecture

### Smart Contracts
- **DEX.sol**
  - Core AMM logic
  - Liquidity management
  - Swap logic
  - Fee handling
- **MockERC20.sol**
  - Simple ERC20 tokens for testing

### Design Decisions
- Reserves are tracked internally (not via balanceOf)
- Fees remain inside the pool, increasing LP value
- First liquidity provider sets initial price
- Solidity 0.8+ overflow checks are relied upon
- Reentrancy protection via OpenZeppelin `ReentrancyGuard`

---

## Mathematical Implementation

### Constant Product Formula
The AMM maintains the invariant:

```
x * y = k
```

Where:
- `x` = reserve of Token A
- `y` = reserve of Token B
- `k` = constant value

After each swap, `k` increases slightly due to fees.

---

## Fee Calculation

A **0.3% trading fee** is applied on every swap.

Formula:
```
amountInWithFee = amountIn * 997
amountOut = (amountInWithFee * reserveOut) /
            (reserveIn * 1000 + amountInWithFee)
```

- 99.7% of input is used for pricing
- 0.3% remains in the pool
- Fees are earned by liquidity providers

---

## LP Token Minting

### Initial Liquidity
For the first provider:
```
liquidityMinted = sqrt(amountA * amountB)
```

### Subsequent Liquidity
Liquidity is minted proportionally:
```
liquidityMinted = (amountA * totalLiquidity) / reserveA
```

Liquidity removal returns assets proportionally:
```
amountA = (liquidityBurned * reserveA) / totalLiquidity
amountB = (liquidityBurned * reserveB) / totalLiquidity
```

---

## Setup Instructions

### Prerequisites
- Node.js (v18+)
- Docker & Docker Compose
- Git

---

### Installation (Docker – Recommended)

```bash
git clone <your-repo-url>
cd dex-amm
docker-compose up -d
docker-compose exec app npm run compile
docker-compose exec app npm test
docker-compose exec app npm run coverage
```

To stop Docker:
```bash
docker-compose down
```

---

### Running Locally (Without Docker)

```bash
npm install
npm run compile
npm test
npm run coverage
```

---

## Contract Addresses
_Not deployed to a public testnet for this assignment._

---

## Known Limitations
- Single trading pair only
- No slippage protection (minAmountOut)
- No deadline parameter
- No price oracle (TWAP)
- Direct token transfers to contract are not tracked as reserves

---

## Security Considerations
- Reentrancy protection using `ReentrancyGuard`
- Input validation for zero values
- Overflow/underflow protection via Solidity 0.8+
- Fee retained inside pool to prevent value leakage
- No external price dependencies
- Events emitted for all critical state changes

---

## Conclusion
This project demonstrates a complete AMM-based DEX with correct mathematical modeling, secure smart contract practices, extensive testing, and Dockerized deployment — closely reflecting how real-world DeFi protocols operate.
