# TECHNICAL_SPEC — PioneerForge Season 1

## 1. Target Platform

Primary target:
- Solana Seeker
- Android
- Solana Mobile dApp environment

The app should use Solana Mobile Wallet Adapter (MWA) for wallet interaction.

Seed Vault Wallet is accessed through MWA. Do not embed private keys or seed phrases.

## 2. Proposed Stack

Initial implementation proposal:
- React Native + Expo
- TypeScript
- Solana Mobile Wallet Adapter
- Node.js + TypeScript backend
- PostgreSQL
- Solana mainnet/devnet as appropriate

Current package versions and supported APIs MUST be verified against official documentation before implementation.

Do not treat this file as permission to use stale SDK APIs.

## 3. Authentication

Wallet-based authentication only.

Preferred model:
1. Client requests authentication challenge/nonce.
2. Server returns a short-lived challenge.
3. Wallet signs the challenge.
4. Server verifies the signature.
5. Server creates an authenticated session.

Never store:
- private key
- seed phrase
- wallet secret

## 4. Access Verification

Access decision:
`Genesis NFT ownership OR Access Override`

Genesis ownership should be verified server-side against Solana.

Access Override is backend/admin data and must never be accepted from the client.

## 5. Pioneer Identity

Requirement:
- Solana Token-2022
- NonTransferable extension
- NFT-like single-unit identity
- One Pioneer per wallet

Important:
The exact mint/account construction, metadata approach, authorities, and SDK calls must be verified against current official Solana Token-2022 documentation before implementation.

The backend must prevent duplicate Pioneer creation for the same wallet.

## 6. Satellite IDs

Satellite ID is generated server-side or by an atomic database sequence.

Requirements:
- Monotonically increasing creation order
- Unique
- Never reused
- No fixed maximum

The ID must not depend on client-provided values.

## 7. Normal Mission

Client:
- renders mission
- collects gyroscope/input
- renders animation
- submits mission telemetry/result needed for validation

Server:
- creates attempt
- owns attempt state
- validates the submission
- determines final result
- calculates Pioneer Score
- awards score once

Do not perform full deterministic physics replay unless later required.

Use lightweight anti-cheat validation:
- attempt ownership
- attempt state
- mission configuration/version
- timing bounds
- required event/checkpoint sequence where applicable
- duplicate/replay prevention
- server-side score calculation

## 8. Mission Attempt

Each attempt has a unique `attemptId`.

State example:
- CREATED
- ACTIVE
- SUBMITTED
- SUCCESS
- FAILURE
- EXPIRED

The state machine must reject invalid transitions.

A finalized attempt cannot be finalized again.

## 9. Pioneer Score

Score is server-controlled.

The client may display score but cannot set it.

Score writes must be transactional and idempotent.

Recommended ledger model:
- score_events table
- unique source reference such as `attemptId`
- aggregate score on Pioneer record or computed from ledger

This provides an audit trail and prevents duplicate awards.

## 10. Global Progress

Global progress should be updated transactionally when a Pioneer performs the first qualifying activation.

Use a unique constraint on Pioneer identity / wallet so one Pioneer can contribute only once.

## 11. Special Launch

### Pool Creation

Admin configures:
- poolId
- total SKR quota
- entry tiers
- reward rate
- DSN receiving wallet
- explanation text
- status

Once active, economic parameters must not be mutable in a way that changes already-paid participants.

If a correction is required, create a new pool or explicit admin correction flow.

### Payment Verification

Backend verifies:
- transaction signature
- confirmation/finality appropriate to product policy
- source wallet
- SKR mint
- exact amount
- destination DSN wallet
- intended pool
- transaction not already consumed

Do not trust a client-provided payment result.

### Quota

Payment acceptance must be atomic.

Do not allow concurrent requests to oversubscribe the pool.

A transaction/row lock or equivalent database mechanism must reserve quota safely.

If a tier does not fit the remaining quota, reject it.

### Daily Participation

Use server UTC date.

Unique constraint:
`wallet + utcDate`

This prevents duplicate daily participation.

### Claim

Claim eligibility is server-controlled.

The backend must ensure:
- payment verified
- launch completed
- claim not already completed
- reward amount derived from immutable pool terms
- one claim per participation

The actual SKR reward must be sent by the project reward wallet and the resulting transaction signature recorded.

Do not mark a reward as paid before the blockchain transaction is actually confirmed according to the chosen confirmation policy.

## 12. Admin

Admin operations:
- Access Override
- Mission configuration
- Season configuration
- Special Launch pool creation
- Special Launch explanation text
- pool status controls

Every admin mutation must be authenticated, authorized, and audited.

Never expose arbitrary admin mutation endpoints to normal users.

## 13. Blockchain Boundaries

On-chain:
- Pioneer Identity
- Genesis ownership verification
- SKR payments
- SKR rewards

Backend:
- mission state
- score
- progress
- Special Launch state
- admin configuration
- eligibility

Do not put high-frequency gameplay state on-chain.

## 14. API Style

A simple REST API is sufficient for Season 1.

Possible endpoints:
- POST /auth/challenge
- POST /auth/verify
- GET /access
- POST /pioneer
- GET /pioneer
- GET /satellite
- POST /missions/:id/start
- POST /missions/:id/submit
- POST /missions/:id/recover
- GET /season
- GET /global-progress
- GET /special-launch/pools
- POST /special-launch/:poolId/payment/verify
- POST /special-launch/:participationId/complete
- POST /special-launch/:participationId/claim

Exact endpoint design may change during implementation.

## 15. Performance

Priorities:
- fast startup
- small assets
- low battery consumption
- low network chatter
- minimal backend complexity

Do not introduce microservices unless a concrete scaling requirement appears.
