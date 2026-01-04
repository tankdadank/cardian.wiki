# Custom

Custom mode lets you build a ruleset without turning the bit into a mess.

A Custom ruleset is built from:

1) **Game**
2) **Variant** (optional)
3) **Modifiers** (optional)

Variants are optional because a Custom game can run on the game’s default ruleset without picking a special variant.

## What Custom mode can do

- Pick a game (variant optional)
- Add compatible modifiers
- Save presets
- Run the same custom ruleset again without reconfiguring

## What Custom mode cannot do

- It does not affect Ranked rating.
- It cannot start SVS matches.
- It cannot force Ranked-only restrictions off.

## Validation rules (important)

Custom mode must validate all of this:

- Modifiers are **game-scoped** (no cross-game modifiers)
- Modifiers must be compatible with the base game ruleset or the selected variant
- Experimental games are blocked unless you have the Patreon role
- The final ruleset must be deterministic (same inputs = same rules)

## Presets

A Custom preset should store:

- game
- variant (optional)
- modifiers
- any optional UI preferences that don’t change outcomes

Presets should not store anything that makes the game unfair or inconsistent.

## Practical examples

### Example 1: Custom Blackjack (no variant)
- Game: Blackjack
- Modifiers: Fast Deal, Single Deck

### Example 2: Custom Blackjack (variant)
- Game: Blackjack
- Variant: Debt
- Modifiers: Fast Deal, Single Deck

### Example 3: Custom Poker (variant)
- Game: Poker
- Variant: Pressure
- Modifiers: Turbo