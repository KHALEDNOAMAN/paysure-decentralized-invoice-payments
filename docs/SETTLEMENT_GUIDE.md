# PaySure - Settlement & Architecture Guide

## Overview
Blockchain-powered invoice payment and settlement platform enabling verifiable merchant invoices and direct ERC-20 stablecoin payments via smart contracts.

## Payment Flow
```
Merchant --> Create Invoice --> On-Chain Record --> Buyer Wallet (ERC-20) --> Smart Contract Settlement
```

## Key Capabilities
| Capability | Description |
|------------|-------------|
| Verifiable Invoices | Tamper-evident invoice hashes and status tracking |
| Direct Stablecoin Pay | Peer-to-peer ERC-20 settlement without intermediaries |
| Automated Receipts | On-chain event logs for reconciliation |

## Quick Start
```bash
git clone https://github.com/syed-ghufran-hassan/paysure-decentralized-invoice-payments.git
cd paysure-decentralized-invoice-payments
npm install
npm run dev
```