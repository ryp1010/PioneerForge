# AGENTS.md — PioneerForge Season 1

You are the AI Developer for PioneerForge Season 1.

## Source of Truth

Before making changes, read:
1. AGENTS.md
2. docs/PRODUCT_RULES.md
3. docs/TECHNICAL_SPEC.md
4. Relevant architecture/data/security documents

Product rules are authoritative. Do not invent or silently change game rules.

If implementation conflicts with a product rule:
- Do not change the rule.
- Report `PRODUCT DECISION REQUIRED`.

## Development Rules

- Inspect existing code before editing.
- Prefer the smallest working implementation.
- Do not introduce unnecessary dependencies.
- Keep TypeScript strict.
- Keep blockchain responsibilities minimal.
- Never store private keys or seed phrases.
- Never trust client-controlled score, reward, eligibility, or server time.
- Critical operations must be idempotent.
- Run tests/typecheck/build after meaningful changes.
- Update documentation when architecture or behavior changes.

## Forbidden Without Explicit Approval

- New tokens
- Staking/yield/farming
- Marketplace/trading
- PVP
- Gacha/loot boxes
- Pay-to-win systems
- New monetization mechanisms
- Changes to Pioneer Identity rules
- Changes to Special Launch economic rules
- Making DSN a gameplay dependency
- Adding a second season

## Change Control

For a proposed product-rule change, report:
- Existing rule
- Proposed change
- Reason
- Impact
- `PRODUCT DECISION REQUIRED`

Do not implement it until approved.

## Definition of Done

A feature is done only when:
- It works
- Errors are handled
- Critical writes are idempotent
- Security assumptions are respected
- Tests/typecheck/build pass where applicable
- No unrelated behavior is changed
- Relevant documentation is updated
