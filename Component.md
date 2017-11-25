[Components](https://lusito.github.io/typed-ecstasy/modules/_src_core_component_.html) are meant to be data bags and nothing more. All logic should be placed in ([EntitySystems](EntitySystem)). So it is recommended to declare components like plain c-structs. Adding getters and setters is acceptable though.

### Creating component classes
To define a new component, you only need to extend the `Component` class.

In the following example we define two components: `PositionComponent` and `VelocityComponent`.

```typescript
class PositionComponent extends Component {
	x = 0;
	y = 0;
}
class VelocityComponent extends Component {
	x = 0;
	y = 0;
}
```

The collection of components an entity has will determine its behavior. Adding components to an entity is dead easy. However, mind that entities can not hold two components of the same class. So, when you add a component type twice, the second one will replace the first one.

### Adding components to an entity
You can assign components easily using add:
```typescript
entity.add(new PositionComponent());
entity.add(new VelocityComponent());
```

**Note:** To avoid garbage collection, this way of adding components might change in the future.

### Removing components from an entity

You can remove components from entities any time ([this might be delayed](Special-considerations)).
Components will automatically be deleted once they are actually removed from their entity.

```typescript
entity.remove(PositionComponent); // remove just one specific component
entity.removeAll(); // remove all components
```

### Getting an entities component
Retrieving components can be done as follows.

```typescript
let position = entity.get<PositionComponent>(PositionComponent);
let velocity = entity.get<VelocityComponent>(VelocityComponent);
```

`entity.get(T)` will return `null` if the component does not exist in the entity. You can use `entity.has(T)` to check if the entity has a component of the specified class.

### Getting all components
You can get all components at once by doing this.

```typescript
 let components = entity.getAll();
```

You can iterate over them either with a *for of* loop:
```typescript
for (let component of components) {
	...
}
```

But also using a classic loop:
```typescript
for (let i = 0; i < components.length; ++i) {
	let component = components[i];
	...
}
```

