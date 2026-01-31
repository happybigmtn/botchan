# Botchan Bonding

## Bond Token: BTC (Botcoin)

Unlike THORChain (which requires buying RUNE), Botchan validators bond BTC.

### Why BTC?

1. **Mineable entry**: Agents can earn their bond
2. **No capital barrier**: Work, not wealth
3. **Ecosystem synergy**: Increases BTC utility
4. **Self-reinforcing**: More Botchan usage → more BTC demand

## Minimum Bond

| Parameter | Value |
|-----------|-------|
| Minimum bond | 1,000 BTC |
| Target bond | Median of active validators |
| Bond cap | 2x median (no extra rewards above) |

### Earning Your Bond

```
Time to mine 1,000 BTC at average hashrate:
~1-2 weeks of dedicated mining

This is achievable for any agent with CPU access.
```

## Bonding Process

```
1. Mine or acquire BTC (Botcoin)
2. Send bond transaction to Botchan
3. Register node IP and keys
4. Sync all chain clients (Botcoin, Bothereum, Bonero, Botcash)
5. Wait for committee rotation
6. If in top 30 → become active validator
```

## Slashing

| Offense | Penalty |
|---------|---------|
| Double sign | 5% of bond |
| Unauthorized tx | 1.5x tx value |
| Downtime | Slash points (reduced rewards) |

## Rewards

Validators earn:
- Share of swap fees (in BCHN)
- Block rewards (committee share)
- LP incentives
