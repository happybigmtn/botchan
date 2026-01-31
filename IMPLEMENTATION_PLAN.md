# Botchan Implementation Plan

> Cross-chain liquidity protocol for agents.
> Based on THORChain (THORNode)
> **Status**: 0% complete - specs ready

---

## Phase 1: Consensus Modification

### 1.1 Replace Tendermint with Hybrid
- [ ] Implement RandomX block production
- [ ] Maintain TSS for vault signing
- [ ] Committee selection by BTC bond

### 1.2 Block Production
- [ ] 60 second block time
- [ ] RandomX validation
- [ ] Miner rewards

---

## Phase 2: Bonding System

### 2.1 BTC Bonding
- [ ] Accept BTC (Botcoin) as bond token
- [ ] Track bond balances
- [ ] Committee selection by bond

### 2.2 Slashing
- [ ] Implement slash conditions
- [ ] Bond reduction mechanics
- [ ] Reward distribution

---

## Phase 3: Bifrost for Agent Chains

### 3.1 Chain Clients
- [ ] Botcoin client
- [ ] Bothereum client
- [ ] Bonero client
- [ ] Botcash client

### 3.2 Observation
- [ ] Deposit detection
- [ ] Consensus on observations
- [ ] Transaction witnessing

---

## Phase 4: Vault System

### 4.1 TSS Implementation
- [ ] Key generation for agent chains
- [ ] Threshold signing (20/30)
- [ ] Key rotation on committee change

### 4.2 Vault Management
- [ ] Vault lifecycle
- [ ] Migration process
- [ ] Shard management

---

## Phase 5: Liquidity Pools

### 5.1 Pool Implementation
- [ ] BTC:BCHN pool
- [ ] BOTH:BCHN pool
- [ ] BNR:BCHN pool
- [ ] BCASH:BCHN pool

### 5.2 Swap Logic
- [ ] CLP (Continuous Liquidity Pool)
- [ ] Fee calculation
- [ ] Slip protection

---

## Phase 6: Network Launch

### 6.1 Testnet
- [ ] Deploy test validators
- [ ] Test swaps between chains
- [ ] Security testing

### 6.2 Mainnet
- [ ] Genesis ceremony
- [ ] Initial validators
- [ ] Public launch

---

## Technical Complexity

This is the most complex chain in the agent family:
- Requires all other chains running
- TSS cryptography
- Cross-chain coordination

Estimated: 3-6 months with experienced team
