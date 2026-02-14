# Money Where Your Mouth Is - Tier-2 Specification

> *"Talk is cheap. Stake makes it real."*

## Overview

Money Where Your Mouth Is is a prediction market platform where users stake on public claims and predictions. Make bold statements, back them with skin in the game, challenge others to put up or shut up, and earn rewards for accurate predictions. Built on the principle that anyone can talk—but staking makes it count.

---

## Token: $MOUTH

| Property | Value |
|----------|-------|
| Name | Money Where Your Mouth Is |
| Symbol | $MOUTH |
| Total Supply | 100,000,000 |
| Decimals | 18 |

### Token Utility
- **Staking Currency**: Required to make or challenge predictions
- **Reputation Weight**: Higher stakes = more credibility
- **Governance**: Vote on oracle selection and platform rules
- **Rewards**: Earned from correct predictions and challenge wins

---

## Core Mechanics

### 1. Prediction Types

**Binary Predictions** (Yes/No):
- "ETH will hit $5K by March 2026"
- "Team X will win the championship"
- Resolution: Clear true/false outcome

**Scalar Predictions** (Numeric Range):
- "BTC will be between $80K-$100K on Dec 31"
- "Movie X will gross $200M-$300M opening weekend"
- Resolution: Actual value determines payout distribution

**Categorical Predictions** (Multiple Choice):
- "Which candidate will win the election?"
- "Which project will launch first?"
- Resolution: One correct outcome among options

### 2. "Put Up or Shut Up" Mechanic

**Making a Claim**:
```
User makes public claim → Stakes $MOUTH as backing
Claim visible on public board → Others can challenge
No challenge = Claim stands uncontested
Challenge = Stakes locked until resolution
```

**Challenge Flow**:
1. Challenger matches or exceeds original stake
2. Both stakes locked in escrow
3. Resolution determines winner
4. Winner takes all (minus platform fee)

### 3. Reputation Tiers

| Tier | Accuracy Required | Benefits |
|------|-------------------|----------|
| Mumbler | 0-40% | Basic predictions, 1x rewards |
| Speaker | 41-55% | Challenge notifications, 1.25x |
| Loudmouth | 56-70% | Featured predictions, 1.5x |
| Megaphone | 71-85% | Early resolution voting, 2x |
| Prophet | 86%+ | Oracle participation, 3x, governance |

### 4. Resolution System

**Oracle Integration**:
- Chainlink, UMA, API3 for verifiable data
- Multi-oracle consensus for high-stakes predictions
- Dispute window before final resolution

**Community Arbitration**:
- Staked jurors vote on disputed outcomes
- Correct voters share loser's juror stake
- Appeals system with escalating stake requirements

**Evidence Submission**:
- On-chain proof links
- Timestamped screenshots with verification
- Third-party source citations

---

## Game Features

### Hot Takes 🔥

Time-limited rapid predictions:
- 15-minute windows
- 2x reward multiplier
- Trending topics only
- Quick resolution (within 24h)

**Hot Take Categories**:
- Sports (live game outcomes)
- Crypto (hourly price movements)
- News (breaking story outcomes)
- Culture (viral moment predictions)

### Call-Out Board 📢

Challenge anyone to back their claim:
```
@user said "X will happen" → Call them out!
Original claimant has 24h to stake or retract
No stake = Public "Backed Down" badge
Stakes up = Prediction battle begins
```

**Leaderboards**:
1. Most Call-Outs Won
2. Never Backed Down streak
3. Biggest Upset (underdog wins)
4. Crow-Eater Hall of Shame

### Receipts NFTs 🧾

Proof of prediction for bragging rights:

| NFT Type | Requirement | Rarity |
|----------|-------------|--------|
| Called It | Correct prediction | Common |
| Big Win | 10x+ stake return | Uncommon |
| Prophet Badge | 10 correct in a row | Rare |
| Legendary Call | Called black swan event | Legendary |
| Crow Dinner | Gracefully ate crow | Participation |

**NFT Benefits**:
- Display on profile
- Tradeable on secondary markets
- Unlock exclusive prediction pools
- Governance weight bonus

### Crow-Eating Mechanic 🐦‍⬛

Graceful losing reduces penalties:

| Action | Penalty Reduction |
|--------|-------------------|
| Silent loss | 0% (full stake loss) |
| Acknowledge loss | 10% stake returned |
| Public explanation | 20% stake returned |
| "I was wrong" statement | 30% stake returned |
| Full crow-eating thread | 40% stake returned |

**Benefits**:
- Maintains reputation score
- Community respect points
- "Good Sport" badge eligibility

### Conviction Staking

Lock predictions for multiplied payouts:

| Lock Period | Payout Multiplier |
|-------------|-------------------|
| No lock | 1x |
| 7 days | 1.25x |
| 30 days | 1.5x |
| 90 days | 2x |
| 180 days | 3x |

*Note: Locked predictions cannot be modified or cancelled*

---

## Social Features

### Prophecy Feed

- Follow top predictors
- Track accuracy ratings
- Copy-stake feature (mirror bets)
- Prediction threads and discussions

### Weekly Prophecy Pool

- Community pot funded by platform fees
- Best weekly predictor wins pool
- Tie-breaker: Highest total accuracy
- Minimum 5 predictions to qualify

### Squad Predictions

- Form prediction squads (3-10 members)
- Collective accuracy tracked
- Squad vs Squad challenges
- Revenue sharing among members

---

## Economics

### Fee Structure

| Action | Fee |
|--------|-----|
| Create prediction | 1% of stake |
| Challenge | 1% of stake |
| Resolution | 2% of winning pot |
| Early cancellation | 5% of stake |

### Treasury Allocation

- 40% → Prophecy Pool rewards
- 30% → Oracle costs & infrastructure
- 20% → Staking rewards
- 10% → Development fund

### Anti-Manipulation

- Maximum stake caps per prediction
- Cooldown between same-topic predictions
- Sybil resistance via reputation system
- Gradual unlock for large wins

---

## Technical Architecture

### Smart Contracts

```
MouthToken.sol          - ERC-20 token
PredictionFactory.sol   - Create/manage predictions
StakeVault.sol          - Escrow for locked stakes
ResolutionOracle.sol    - Multi-oracle aggregation
ReputationRegistry.sol  - Track user accuracy
NFTReceipts.sol         - Mint proof NFTs
```

### Resolution Flow

```
Prediction Created → Stakes Locked → Event Occurs →
Oracle Data Fetched → Dispute Window (24h) →
Final Resolution → Payouts Distributed
```

---

## MVP Scope

**Phase 1 - Core Loop**:
- Binary predictions only
- Single oracle (Chainlink)
- Basic staking/challenge
- Manual resolution fallback

**Phase 2 - Social**:
- Call-Out Board
- Reputation tiers
- Receipts NFTs
- Leaderboards

**Phase 3 - Advanced**:
- Scalar/categorical predictions
- Multi-oracle consensus
- Squad predictions
- Hot Takes feature

---

## Success Metrics

| Metric | Target (Month 1) |
|--------|------------------|
| Predictions Created | 1,000+ |
| Unique Stakers | 500+ |
| Challenge Rate | 30%+ |
| Resolution Accuracy | 99%+ |
| TVL | $100K+ |
