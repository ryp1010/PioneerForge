# ARCHITECTURE — PioneerForge Season 1

## High Level

```text
Seeker Android
      |
React Native App
      |
      +---- Mobile Wallet Adapter ---- Seed Vault Wallet
      |
      +---- HTTPS API ---------------- Backend
                                      |
                                      +--- PostgreSQL
                                      |
                                      +--- Solana RPC
```

## Mobile App

Responsibilities:
- UI
- navigation
- Pixel Art rendering
- gyroscope/input
- mission interaction
- animation
- wallet requests through MWA
- displaying server state

The mobile app is not authoritative for:
- access override
- Pioneer ownership state
- Pioneer Score
- reward amounts
- payment verification
- daily participation eligibility

## Backend

Use a modular monolith for Season 1.

Suggested modules:
- auth
- access
- pioneer
- satellite
- missions
- score
- season
- special-launch
- blockchain verification
- admin
- audit

No microservices initially.

## Database

PostgreSQL.

Use transactions and unique constraints for critical invariants.

## Blockchain Service

A dedicated backend module should:
- query Solana
- verify NFT ownership
- verify SKR payment transactions
- submit/monitor project reward transactions if the chosen operational model supports server-side transaction submission

Private keys must be isolated from ordinary application logic. If a project-controlled reward wallet is server-controlled, its signing mechanism must use a secure production key-management solution. Never put a plaintext private key in source code or normal environment files.

## Admin

Admin panel may be a simple web application or protected backend interface.

It must support:
- Access Override
- Special Launch pool creation
- pool status
- custom explanation text
- configuration/audit visibility

## Consistency

Critical invariants:
- one Pioneer per wallet
- one Satellite per Pioneer
- unique Satellite ID
- one qualifying global activation per Pioneer
- one Special Launch participation per wallet per UTC day
- one blockchain payment consumed once
- one reward claim per participation
- one score award per finalized attempt

Use database constraints plus application logic.

## Error Handling

Client-facing messages should be simple.

Technical details go to server logs.

Never leak:
- private infrastructure details
- signing credentials
- raw secrets
- unnecessary blockchain internals
