# SECURITY — PioneerForge Season 1

## Threat Model

Assume the mobile client is fully compromised by a malicious user.

Therefore the client must not be trusted for:
- access override
- score
- reward amount
- payment verification
- daily date
- final mission authority
- Pioneer ownership state

## Identity

Pioneer Identity uses Token-2022 NonTransferable.

Backend must still enforce:
- one Pioneer per wallet
- one mint record per Pioneer

## Authentication

Use wallet signatures over server-generated nonces.

Nonces must:
- expire
- be single-use
- be bound to the wallet/challenge context

Prevent signature replay.

## Mission Anti-Cheat

The goal is lightweight server validation, not full physics replay.

Validate:
- authenticated Pioneer
- valid attemptId
- mission version
- attempt state
- reasonable duration
- required interaction/checkpoint data
- result transition
- no duplicate finalization

Server calculates score.

Never accept a client-provided score as authoritative.

## Score

Use an immutable score-event reference.

Example:
`score_event(source_type=MISSION_ATTEMPT, source_id=attemptId)`

A unique constraint prevents duplicate awards.

## Special Launch Payment Security

Never trust:
- client-provided transaction amount
- client-provided recipient
- client-provided token mint
- client-provided confirmation
- client-provided pool balance

Verify the actual transaction on Solana.

Payment consumption must be idempotent.

## Pool Quota Race Condition

Two players may pay simultaneously.

The backend must reserve quota atomically.

Possible implementation:
- database transaction
- row-level lock on pool
- check remaining quota
- reserve amount
- commit

Do not perform a non-atomic:
`read remaining -> accept -> write remaining`

## Daily Participation

Server uses UTC date.

Unique constraint:
`wallet_address + utc_date`

Client time is never trusted.

## Claim Security

Claim must verify:
- participation exists
- payment is verified
- launch is completed
- claim is not already processed
- reward amount is derived from pool terms

Use an atomic state transition.

## Reward Transfer

Project-controlled signing infrastructure must be isolated.

Do not:
- place private keys in source code
- send private keys to clients
- log private keys
- expose signing APIs publicly

## Admin Security

All admin endpoints require authentication and authorization.

Every admin mutation must be logged.

High-impact operations should have explicit confirmation.

Economic terms of a pool should become immutable once participants have paid.

## Logging

Never log:
- private keys
- seed phrases
- authentication secrets
- sensitive session tokens

Log enough information to audit:
- wallet
- action
- object ID
- transaction signature
- result
- timestamp

## Security Principle

Blockchain protects ownership and payment.

Backend protects game state.

Client provides the game experience.

Never reverse these trust boundaries.
