In typed-ecstasy, [entities](https://lusito.github.io/typed-ecstasy/modules/_src_core_entity_.html) are simple bags of components grouped under a unique ID. All non zero entity IDs are considered valid.

### Creating and adding an entity
If you want to create an Entity, you need to ask your `Engine` for a new instance.

```typescript
let entity = engine.createEntity();
```

Entities need to be explicitly added to the engine so as to be processed by systems:

```typescript
engine.addEntity(entity);
```

The reason this is divided into two steps is to allow you to add all of your components to the entity before actually adding it to the engine.

Removing entities from the engine is rather simple.
Calling `engine.removeEntity()` or  `entity.destroy()` frees the entity ([possibly delayed](Special-considerations)).

```typescript
engine.removeEntity(entity); // or entity.destroy();
```

### Entity IDs
As said, each entity has a unique ID. You can get it using `entity.getId()`, which returns a `number`.
Entities will have invalid IDs until they're added to an engine.

Entities can be retrieved from the engine using their ID:

```typescript
let entity = engine.getEntity(id);
```
