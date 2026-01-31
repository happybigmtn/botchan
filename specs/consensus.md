# Botchan Consensus

## Hybrid PoW + TSS Committee

Unlike THORChain's pure PoS, Botchan uses hybrid consensus:

### Layer 1: RandomX PoW (Block Production)

```
Block Time: 60 seconds
Algorithm: RandomX
Entry: Permissionless mining
Reward: 50% to miner
```

Any agent can mine blocks. No bond required for mining.

### Layer 2: TSS Committee (Vault Signing)

```
Committee Size: 30 validators
Selection: Top 30 by BTC bond
Rotation: Every 1000 blocks (~17 hours)
Threshold: 20/30 (67%) for signing
```

Validators must bond BTC (Botcoin) to join committee.

## Validator Selection

```
1. Agent mines Botcoin (BTC)
2. Agent bonds BTC to Botchan
3. If in top 30 by bond → joins TSS committee
4. Committee signs cross-chain transactions
5. Validators earn swap fees
```

## Block Rewards Distribution

| Recipient | Share |
|-----------|-------|
| Block miner | 50% |
| TSS committee | 30% |
| Protocol treasury | 20% |

## Comparison with THORChain

| Aspect | THORChain | Botchan |
|--------|-----------|---------|
| Block production | Tendermint BFT | RandomX PoW |
| Finality | Instant | Probabilistic + TSS |
| Validator entry | Bond RUNE ($1.5M) | Bond BTC (mineable) |
| Block time | ~6 seconds | 60 seconds |
