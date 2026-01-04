# Variants

Variants are **curated rulesets per game**. They are not random modifier piles. A variant is meant to feel like a “real mode” for that game.

## Variant vs Modifier

- **Variant**: A defined ruleset for a specific game (example: Blackjack “Debt”).
- **Modifier**: A Custom-only toggle or tweak applied on top of a variant (example: “Turbo”).

If you’re in Ranked, you’re always playing a **shipped, stable variant**. No modifiers.

## Variant tiers

Cardian treats variants like this:

- **Shipped (Stable)**: Allowed in Ranked and SVS when the game is eligible.
- **Shipped (Beta)**: Casual/Custom only until promoted.
- **Experimental**: Patreon-gated, Casual/Custom only.
- **Template/Dev**: Disabled by default, for development only.

## Mode eligibility rules (baseline)

- **Casual**: Anything allowed (except Patreon-gated content if you don’t have access).
- **Custom**: Shipped + Experimental variants, plus compatible modifiers.
- **Ranked**: Shipped + Stable variants only.
- **SVS**: Shipped variants only (typically Stable).

## Current variants by game

### Blackjack
- Standard
- Debt

### Poker
- Standard
- Pressure

### Pyramid
- Standard
- Cascade

### Gin Rummy (Experimental)
- Standard
- Quick Play
- Hollywood

### Mao (Experimental)
- Standard
- Simple
- Chaos

## How variants are stored

A game setup should always be representable as:

- `gameId`
- `variantId`
- `modifiers[]` (Custom only)
- optional AI settings (where allowed)

If you can’t represent it with those fields, it should not exist.