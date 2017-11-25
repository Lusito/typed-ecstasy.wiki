[`EntitySystem`](https://lusito.github.io/typed-ecstasy/modules/_src_core_entitysystem_.html) derived classes contain the logic that process our game entities.

### Creating a custom EntitySystem
In addition to extending the [[built-in entitysystems|Built-in entitysystems]], you can extend [`EntitySystem`](https://lusito.github.io/typed-ecstasy/modules/_src_core_entitysystem_.html) itself.

These are the methods you can override.

```typescript
/**
 * Called when this EntitySystem is added to an Engine.
 *
 * @param engine The Engine this system was added to.
 */
protected addedToEngine(engine: Engine): void;

/**
 * Called when this EntitySystem is removed from an Engine.
 *
 * @param engine The Engine the system was removed from.
 */
protected removedFromEngine(engine: Engine): void;

/**
 * The update method called every tick.
 *
 * @param deltaTime The time passed since last frame in seconds.
 */
public abstract update(deltaTime: number): void;

/** @return Whether or not the system should be processed. */
public checkProcessing(): boolean;

/**
 * Sets whether or not the system should be processed by the Engine.
 *
 * @param processing true to enable, false to disable processing
 */
public setProcessing(processing: boolean): void;
```

For instance, let us say we want to change our entities' position according to their velocity. We can create a `MovementSystem` that takes care of it.

```typescript
class MovementSystem extends EntitySystem {
	private entities: Entity[];

	public constructor(priority = 0) {
		super(priority);
	}

	protected addedToEngine(engine: Engine): void {
		entities = engine.getEntitiesFor(Family.all(PositionComponent, VelocityComponent).get());
	}

	protected update(deltaTime: number): void {
		for (let entity: entities) {
			let position = entity.get<PositionComponent>(PositionComponent);
			let velocity = entity.get<VelocityComponent>(VelocityComponent);
			
			position.x += velocity.x * deltaTime;
			position.y += velocity.y * deltaTime;
		}
	}
};

```
Of course, the above can be simplified, by using the built-in [[IteratingSystem|Built-in-EntitySystems#iteratingsystem]]

### Adding EntitySystems to the Engine.
An Engine can never hold two systems of the same class. So when adding a system of the same class twice, the second will replace the first.

Do the following to register a system with the engine.

```typescript
engine.addSystem(new MovementSystem());
```

Arguments passed to emplaceSystem will be passed to the systems constructor.

You can also use `engine.addSystem()` if you want to create and destroy the system yourself.

### Removing an EntitySystem from the Engine
Anytime you want, you can unregister a system from the engine (which will effectively delete it, if have no shared_ptr to it).

```typescript
engine.removeSystem(MovementSystem);
```

### Updating all systems

A call to `engine.update(deltaTime);` will update all the registered entity systems according to their priority order. The lower the priority level, the sooner the system will be updated. Keep in mind that the systems will only be sorted on insertion, so if you change the priority of a system, make sure to call `engine.sortSystems()`.

### Retrieving an EntitySystem from the Engine.
A system can be retrieved from an engine reference by its class.

```typescript
let movementSystem = engine.getSystem(MovementSystem);
```

### Enabling/disabling EntitySystems without removing them.
You can enable/disable systems whenever you want. So, if what you need is to temporarily pause a system, you do not need to remove and later re-add it. When a system is disabled, it will not be updated by the engine.

```typescript
movementSystem.setProcessing(false);
``` 

### Built-in EntitySystems
typed-ecstasy comes with a few abstract [[built-in entitysystems|Built-in entitysystems]] that might make your life easier and avoid some boilerplate code.