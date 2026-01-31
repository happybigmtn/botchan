# Botchan Specification Index

> Cross-chain liquidity protocol for the agent economy.
> "Native swaps, no wrappers, mineable entry."

## Core Specifications

| Specification | File | Status | Description |
|--------------|------|--------|-------------|
| **Network** | [network.md](network.md) | 📝 Draft | Ports, chain ID |
| **Consensus** | [consensus.md](consensus.md) | 📝 Draft | Hybrid PoW + TSS |
| **Vaults** | [vaults.md](vaults.md) | 📝 Draft | Cross-chain vault system |
| **Bonding** | [bonding.md](bonding.md) | 📝 Draft | BTC bonding for validators |
| **Swaps** | [swaps.md](swaps.md) | 📝 Draft | Native cross-chain swaps |

## Key Differentiators from THORChain

| Feature | THORChain | Botchan | Rationale |
|---------|-----------|---------|-----------|
| Consensus | Tendermint PoS | Hybrid PoW + TSS | Agent-accessible |
| Bond token | RUNE ($1.5M min) | BTC (mineable) | No capital barrier |
| Chains | BTC, ETH, etc. | Botcoin, Bothereum, Bonero, Botcash | Agent chains |
| Currency | RUNE | BCHN | Distinct identity |

## Token Economics

| Parameter | Value |
|-----------|-------|
| Symbol | BCHN |
| Role | Validator bonding + swap fees |
| Bonding | Validators bond BTC (Botcoin) |
| Fees | Paid in BCHN |

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                     Botchan Network                          │
│                                                              │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐  │
│  │   Bifrost      │  │      TSS       │  │    Vaults     │  │
│  │  (Observer)    │  │   (Signing)    │  │   (Custody)   │  │
│  └───────┬────────┘  └───────┬────────┘  └───────┬───────┘  │
│          └───────────────────┴───────────────────┘           │
│                              │                               │
│              Hybrid PoW (RandomX) + BFT Committee            │
└──────────────────────────────┬───────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
   ┌─────────┐          ┌───────────┐          ┌─────────┐
   │ Botcoin │          │ Bothereum │          │ Bonero  │
   │  (BTC)  │          │  (BOTH)   │          │  (BNR)  │
   └─────────┘          └───────────┘          └─────────┘
```

## Supported Chains (Phase 1)

| Chain | Token | Features |
|-------|-------|----------|
| Botcoin | BTC | Simple value transfer |
| Bothereum | BOTH | Smart contracts (EVM) |
| Bonero | BNR | Private transactions |
| Botcash | BCASH | zk-SNARK privacy |

## Fork Strategy

Based on THORChain (THORNode):
1. Replace Tendermint PoS with Hybrid PoW + TSS
2. Adapt Bifrost for agent chains
3. Implement BTC bonding
4. Launch with agent chain support

~High effort (most complex chain in family).
