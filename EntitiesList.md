# EntitiesList
This page describes details of EntitiesList class, which is an implementation of a list of entities in the game engine.

## Initialization
- `EntitiesList(entities: list[Entity])` &mdash; creates an object from list of entities.

## Attributes:
- `elements: list[Entity]` &mdash; a list of entities.

## Methods:
- `append(entity: Entity)` &mdash; adds `entity` to the list;
- `remove(entity: Entity)` &mdash; removes `entity` from the list, if it is there;
- `get(id: Identifier) -> Entity` &mdash; returns an entity from the list with given `id`, if it is there;
- `exec(func)` &mdash; uses `func` with all elements of the list.

## Overloaded:
- `EntitiesList[id: Identifier]` &mdash; returns an entity by id, if it exists;