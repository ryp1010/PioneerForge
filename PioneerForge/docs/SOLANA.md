# SOLANA — PioneerForge Season 1

## 1. Wallet

PioneerForge is a mobile dApp.

Use Solana Mobile Wallet Adapter (MWA) to connect to the user's wallet.

Seed Vault Wallet is accessed through MWA.

Never request or store:
- seed phrase
- private key

## 2. Pioneer Identity

Required product behavior:
- one per wallet
- permanent
- non-transferable
- NFT-like single identity

Planned token standard:
**Token-2022 + NonTransferable extension**

Before implementation, verify current official Solana Token-2022 documentation and current maintained SDK APIs.

The implementation must ensure the token has the intended non-transferable behavior at protocol level.

Metadata/NFT presentation details must be selected using current maintained Solana ecosystem tooling.

## 3. Genesis NFT

Genesis NFT belongs to the Seeker ecosystem, not PioneerForge.

PioneerForge only verifies ownership.

Do not mint or replace the official Genesis NFT.

## 4. SKR

SKR is an external Seeker ecosystem token.

PioneerForge does not issue SKR.

Special Launch player payment:
`Player wallet -> pool-configured DSN wallet`

Backend verifies:
- transaction signature
- source wallet
- destination
- SKR mint
- amount
- intended pool
- transaction not previously consumed

## 5. Rewards

Reward:
`Project reward wallet -> Player wallet`

The reward amount is derived from:
`paid amount × immutable pool reward rate`

Record:
- reward amount
- player wallet
- pool
- blockchain transaction signature
- confirmation status

Do not record a reward as completed before the blockchain transaction meets the project's confirmation policy.

## 6. Project-Controlled Wallets

Production signing credentials must not be hard-coded.

Use a secure key-management/signing approach appropriate to deployment.

A backend service must never expose the reward wallet's private key to clients.

## 7. Network

Development:
- Solana devnet where possible

Production:
- Solana mainnet

RPC provider and current SDK versions should be selected after current official documentation and operational requirements are reviewed.

## 8. On-Chain vs Backend

On-chain:
- Pioneer Identity
- wallet ownership
- SKR payments
- SKR rewards

Backend:
- game state
- mission
- score
- progress
- Special Launch pool state

Do not put ordinary gameplay state on-chain.
