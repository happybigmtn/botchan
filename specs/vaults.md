# Botchan Vault System

## Overview

Botchan uses THORChain-style vaults for cross-chain asset custody.

## Vault Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Botchan Vaults                           │
│                                                             │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐   │
│  │ Botcoin Vault │  │Bothereum Vault│  │ Bonero Vault  │   │
│  │    (BTC)      │  │    (BOTH)     │  │    (BNR)      │   │
│  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘   │
│          │                  │                  │            │
│          └──────────────────┴──────────────────┘            │
│                             │                               │
│              TSS Committee (20/30 threshold)                │
└─────────────────────────────────────────────────────────────┘
```

## Threshold Signature Scheme (TSS)

- No single party has complete private key
- Requires 20/30 committee members to sign
- Key shares rotate with committee changes
- Works across all supported chains

## Vault Lifecycle

| State | Description |
|-------|-------------|
| InitVault | Newly created, not yet active |
| Active | Processing transactions |
| Retiring | Migrating funds to new vault |
| Inactive | Empty, pruned |

## Security Model

- **Economic security**: Validators have BTC at stake
- **Cryptographic security**: TSS prevents single point of failure
- **Observation security**: 67% consensus to validate deposits
