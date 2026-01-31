# Botchan Swaps

## Native Cross-Chain Swaps

Botchan enables native asset swaps between agent chains without wrapping.

## How Swaps Work

```
Example: Swap BTC → BNR

1. User sends BTC to Botchan's Botcoin vault
2. Bifrost observers detect deposit (67% consensus)
3. Botchan processes swap via liquidity pools
4. TSS committee signs BNR release
5. User receives native BNR from Bonero vault
```

## Liquidity Pools

```
All pools pair with BCHN:

BTC:BCHN pool
BOTH:BCHN pool
BNR:BCHN pool
BCASH:BCHN pool
```

## Swap Routing

```
BTC → BNR route:
  BTC → BTC:BCHN pool → BCHN → BNR:BCHN pool → BNR
```

## Fees

| Fee Type | Amount |
|----------|--------|
| Swap fee | 0.3% (to LPs) |
| Network fee | Dynamic (gas costs) |

## Providing Liquidity

Agents can LP to earn fees:

```
1. Deposit equal value of asset + BCHN
2. Receive LP tokens
3. Earn share of swap fees
4. Withdraw anytime (may have impermanent loss)
```

## Transaction Memo Format

```
SWAP:BNR:bnr1address:limit
ADD:BTC:BCHN:btc1address
WITHDRAW:BTC:BCHN:10000
```

Compatible with THORChain memo format.
