# DATA_MODEL — PioneerForge Season 1

This is a logical model, not a final migration script.

## users

- id
- wallet_address (unique)
- access_override
- created_at
- updated_at

## pioneers

- id
- wallet_address (unique)
- pioneer_mint (unique)
- satellite_id (unique)
- created_at
- updated_at

## satellites

- satellite_id (PK)
- pioneer_id (unique)
- name
- activated_at
- created_at
- updated_at

## missions

- id
- code
- type
- version
- config_json
- active
- created_at
- updated_at

## mission_attempts

- attempt_id (PK)
- pioneer_id
- mission_id
- mission_version
- status
- started_at
- submitted_at
- finalized_at
- result
- score_awarded
- created_at

Unique/idempotency:
- attempt_id
- one finalization per attempt

## score_events

- id
- pioneer_id
- source_type
- source_id
- amount
- created_at

Unique:
- source_type + source_id for score-awarding events

## season_progress

- pioneer_id (PK)
- progress
- updated_at

## global_progress

- key (PK)
- value
- updated_at

## special_launch_pools

- pool_id (PK)
- total_quota_skr
- consumed_quota_skr
- entry_tiers_json
- reward_rate
- dsn_wallet
- explanation_text
- status
- created_at
- activated_at
- ended_at

For economic immutability:
- Do not modify quota, entry tiers, reward rate, or DSN destination after participants have paid.
- Prefer closing the pool and creating a new pool for material economic changes.

## special_launch_participations

- id
- pool_id
- wallet_address
- utc_date
- entry_amount_skr
- reward_amount_skr
- payment_status
- launch_status
- claim_status
- payment_tx
- reward_tx
- created_at
- updated_at

Unique:
- wallet_address + utc_date
- payment_tx
- reward_tx where present

## admin_audit_logs

- id
- admin_id
- action
- target_type
- target_id
- before_json
- after_json
- created_at

## Important Database Invariants

Use DB constraints wherever practical.

Do not rely only on application checks for:
- duplicate Pioneer
- duplicate Satellite
- duplicate payment
- duplicate daily participation
- duplicate score event
- duplicate claim
- pool oversubscription
