# Entity
This page describes Entity class, which is a representation of an abstract entity in the game engine.

## Initialization
- `Entity(cs: CoordinateSystem)` &mdash; creates an entity in the given coordinate system.

## Attributes
- `cs: CoordinateSystem` &mdash; coordinate system of this Entity;
- `identifier: Identifier` &mdash; a unique identifier of this Entity, which is generated as soon as the Entity is created;
- `properties: dict[str: any]` &mdash; a table, which stores all properties (they have to be strings) and their descriptions.

## Methods
- `set_property(prop: str, value) &mdash; sets a property `prop` to `value`;
- `get_property(prop: str)` &mdash; returns value of the property `prop`, if it exists;
- `remove_property(prop: str)` removes a property, if it exists;

## Overloaded
- `Entity[prop]` &mdash; returns value of property `prop`, if it exists;
- `Entity[prop] = value` &mdash; sets value of property `prop` to `value`.