# Identifier
This page describes all details of Identifier class, which provides identifiers for all Entities in the game engine.

## Initialization
- `Identifier()` - creates a new object of `Identifier` class.

## Attributes
- `Identifier.identifiers(set)` &mdash; a set, which stores `value`s of **all** `Identifier` objects, that were created until this moment.
- `value: int` &mdash; value of this `Identifier` object, which is a 64-bit integer.

## Methods
- `get_value()` &mdash; returns value of this `Identifier` object;
- `__generate__()` &mdash; a private method, that generates unused values, when needed.