typed-ecstasy comes with a few Entity Systems that will spare you from typing boilerplate code.

- [IteratingSystem](#iteratingsystem) 
  - Iterate over a Family of entities
- [IntervalSystem](#intervalsystem)
  - Run code at a constant interval
- [IntervalIteratingSystem](#intervaliteratingsystem)
  - Iterate over a Family of entities at a constant interval
- [SortedIteratingSystem](#sortediteratingsystem)
  - Iterate over a sorted Family of entities

### IteratingSystem

Most of the time, you will only need to iterate over a family of entities. In that case you can just extend the [`IteratingSystem`](https://lusito.github.io/typed-ecstasy/modules/_src_systems_iteratingsystem_.html) class and override its `processEntity()` method.

```typescript
class MovementSystem extends IteratingSystem {
	public constructor() {
		super(Family.all(PositionComponent, VelocityComponent).get());
	}
	protected processEntity(entity: Entity, deltaTime: number): void {
		let position = entity.get<PositionComponent>(PositionComponent);
		let velocity = entity.get<SpyComponent>(SpyComponent);
			
		position.x += velocity.x * deltaTime;
		position.y += velocity.y * deltaTime;
	}
}
```

### IntervalSystem

Sometimes you might want to make a system not run every tick, but at constant intervals. Rather than messing about with `setProcessing()` you can extend the [`IntervalSystem`](https://lusito.github.io/typed-ecstasy/modules/_src_systems_intervalsystem_.html) class and implement its `updateInterval()` method.

```typescript
class MovementSystem extends IntervalSystem {
	private entities: Entity[];

	public constructor(interval: number) {
		super(interval);
	}

	protected updateInterval(): void {
		for (let entity of this.entities) {
			//...
		}
	}

	protected addedToEngine(engine: Engine): void {
		entities = this.engine.getEntities();
	}
}

```

### IntervalIteratingSystem

It is also possible to have the best of both worlds (`IteratingSystem` and `IntervalSystem`) thanks to [`IntervalIteratingSystem`](https://lusito.github.io/typed-ecstasy/modules/_src_systems_intervaliteratingsystem_.html). In this case, you will need to implement its `processEntity()` method.

### SortedIteratingSystem

Whenever you need to iterate over a family of entities in a specific order, [`SortedIteratingSystem`](https://lusito.github.io/typed-ecstasy/modules/_src_systems_sortediteratingsystem_.html) will be your friend. You simply need to specify the family a comparator and implement the `processEntity()` method.

Let's say we're writing a `RenderingSystem` that processes entities with a `RenderableComponent` and a `PositionComponent`. The `z` value of the position will determine the order in which entities are processed, the system will sort them for you automatically.


```typescript

function comparator(a: Entity, b: Entity): number {
	let ac = a.get<PositionComponent>(PositionComponent);
	let bc = b.get<PositionComponent>(PositionComponent);
	if (!ac || !bc)
		return 0;
	return ac.z - bc.z;
}

class RenderingSystem extends SortedIteratingSystem {
	public constructor() {
		super(Family.all(RenderableComponent, PositionComponent).get(), comparator);
	}

	protected processEntity(entity: Entity, deltaTime: number): void {
		// Render the entity
	}
}
```