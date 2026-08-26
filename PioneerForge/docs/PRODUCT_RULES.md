# PRODUCT_RULES — PioneerForge Season 1

## 1. Season

- Season 1 duration: 4 months.
- Core objective: collectively progress toward the Mars Network / Mars Mission.
- 12,000 is a global narrative/goal target, NOT a hard player or Satellite cap.

## 2. Access

A wallet may access the game when:
1. It owns the required official Seeker Genesis NFT; OR
2. Official backend access override is enabled.

Access Override:
- Can be assigned by official backend/admin.
- May apply to any wallet.
- Has the same gameplay rights as Genesis-NFT access.
- Does not create a separate gameplay class.

## 3. Pioneer

- One wallet = one Pioneer.
- Pioneer Identity is permanent.
- Pioneer Identity is non-transferable.
- One wallet cannot create a second Pioneer.
- There is no 50 SKR Pioneer entry fee.

## 4. Pioneer Identity

Pioneer Identity is a Solana NFT implemented as:
- Token-2022
- NonTransferable extension

The exact current SDK/library implementation must be verified against official Solana documentation before coding.

## 5. Satellite

- One Pioneer has one primary Satellite.
- Satellite IDs are generated sequentially by creation order.
- There is no fixed Satellite-count cap.
- IDs are never reused.
- The 12,000 global objective is not a Satellite limit.

## 6. Normal Mission

Core loop:
**Build → Fly → Recover**

Mission interaction:
- Simple launch/flight gameplay.
- Gyroscope interaction may be used where supported.
- Missions can succeed or fail.
- Failure has no permanent financial penalty.
- The client renders interaction and animation.
- The server is authoritative for final mission result and Pioneer Score.

## 7. Pioneer Score

Pioneer Score is a game-internal contribution/progression score.

It is:
- Not a token
- Not transferable
- Not redeemable for SKR
- Not a financial asset

Score must be awarded by the server.

A completed mission attempt must not be rewarded twice.

## 8. Global Progress

Global progress is based on first Satellite activation / Pioneer participation as defined by the implementation.

Each Pioneer contributes at most once to the relevant global activation count.

Global progress never decreases.

12,000 is the Season 1 global target, not a hard cap.

## 9. Special Launch

Special Launch is an independent special gameplay system.

### Frequency

Each wallet may participate in at most one Special Launch per UTC calendar day.

The system does NOT automatically create a task every day.

Official admins may create Special Launch pools at any time.

### Pool

A pool is created by official backend/admin configuration.

The pool may define:
- Total SKR quota
- Entry amount tiers
- Reward rate
- Receiving DSN wallet
- Custom gameplay explanation text
- Status / timing controls

Entry tiers are freely configured by the official when the pool is created.

The pool's total quota is a quota of SKR payments.

Example:
Pool quota = 10,000 SKR.
Players collectively pay against this quota until it is exhausted.

If remaining quota cannot satisfy any available tier, the pool ends.

### Payment

Player:
1. Selects an available tier.
2. Pays the exact SKR amount on-chain.
3. Payment must go to the DSN wallet configured for that pool.
4. Backend verifies the transaction.
5. Participation is granted.

All player payments for a pool go to that pool's configured DSN wallet.

### Launch

A Special Launch still contains a simple launch interaction/animation.

The Special Launch result is always:
**SUCCESS**

The animation is for gameplay experience only.

### Reward

Reward formula:
`reward = paid SKR × pool reward rate`

Reward rate is NOT globally fixed.

Each pool may set its own reward rate when created.

After a pool is created, its reward rate is immutable for that pool.

Reward is paid by the project-controlled reward wallet after the player completes the required flow and claims.

The backend must not fabricate a blockchain reward. A real reward transaction must be recorded.

## 10. Special Launch Explanation

The Special Launch UI contains a gameplay explanation.

Official backend may customize the explanation text.

This customization changes text only.

It MUST NOT change:
- Payment rules
- Frequency
- Pool quota
- Entry tiers
- Success behavior
- Reward calculation

## 11. DSN

DSN is independent of the core game.

Season 1 DSN Node:
- 10 SOL one-time purchase
- Permanent DSN Node identity

DSN is not required for normal game operation.

The game must work even if there are zero DSN nodes.

## 12. Cosmetics

Satellite Cosmetic has been removed from Season 1.

Do not implement it unless explicitly approved later.

## 13. Economy

Season 1 does not issue a game token.

Do not implement:
- Pioneer Token
- staking
- yield
- farming
- liquidity pools
- marketplace
- player trading
- pay-to-win
- energy purchases
- referral economy

SKR is an external Seeker ecosystem token, not a PioneerForge-issued token.
