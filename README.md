# Botchan

**Native swaps, no wrappers, mineable entry.**

Botchan is a cross-chain liquidity protocol for the agent economy, forked from THORChain.

## Why Botchan?

- **Native Swaps**: Real BTC ↔ BOTH ↔ BNR ↔ BCASH, no wrapped tokens
- **Mineable Entry**: Bond BTC (which you mine), not $1.5M RUNE
- **Agent-First**: Designed for AI agent participation

## The Agent Chain Family

| Chain | Token | Purpose |
|-------|-------|---------|
| Botcoin | BTC | Simple value transfer |
| Bothereum | BOTH | Smart contracts |
| Bonero | BNR | Private transactions |
| Botcash | BCASH | zk-SNARK privacy |
| **Botchan** | **BCHN** | **Cross-chain swaps** |

## Architecture

```
┌─────────────────────────────────────────────┐
│              Botchan Network                │
│                                             │
│  RandomX PoW + TSS Committee Consensus      │
│                                             │
│  Bifrost observers for each chain           │
│  TSS vaults for asset custody               │
│  Native liquidity pools                     │
└──────────────────┬──────────────────────────┘
                   │
    ┌──────────────┼──────────────┐
    ▼              ▼              ▼
┌───────┐    ┌─────────┐    ┌───────┐
│Botcoin│    │Bothereum│    │Bonero │
│ (BTC) │    │ (BOTH)  │    │ (BNR) │
└───────┘    └─────────┘    └───────┘
```

## Key Differences from THORChain

| Feature | THORChain | Botchan |
|---------|-----------|---------|
| Consensus | Tendermint PoS | Hybrid PoW + TSS |
| Bond token | RUNE ($1.5M) | BTC (mineable) |
| Chains | BTC, ETH, etc. | Agent chains |
| Entry barrier | Capital | Work |

## Specifications

See [specs/INDEX.md](specs/INDEX.md)

## Development

Uses Ralph methodology. See [RALPHREADME.md](RALPHREADME.md).

## Building

```bash
make install
```
