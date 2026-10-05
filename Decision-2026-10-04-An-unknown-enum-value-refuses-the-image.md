# An unknown enum value refuses the image

*Decided on 2026-10-04.*

## Context

A reader met a cave-generator value it did not know and mapped it to the default one; every `auto` written in a document had silently become `cellular`.

## Options

- **Clamp to a safe value**: the image opens, and runs something nobody asked for.
- **Decide per field**: flexible, and one more thing to remember per field.
- **Refuse, with the reason**: the image does not open, and says which field and which value.

## Decision

A reader refuses an image that holds an enum value it does not know, naming the field and the value.

## Consequences

`RecipeCodec` clamps `caveKind` and does not bound `noiseKind` today (LplPlugin#368).
