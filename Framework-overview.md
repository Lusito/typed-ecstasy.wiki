One of typed-ecstasy's main advantages is its clean API, which makes it easy to use the right way and hard to break it. Let us take a look at how to use it, step by step. Bear in mind this is just a guide, for a complete API reference, please refer to the [TypeDoc documentation](https://lusito.github.io/typed-ecstasy/index.html).

First, make sure you understand what an [Entity Component System](http://www.gamedev.net/page/resources/_/technical/game-programming/understanding-component-entity-systems-r3013) is.

Here is an UML class diagram that will help you understand typed-ecstasy's architecture.

![](https://github.com/Lusito/typed-ecstasy/blob/develop/architecture.png)

* **[Entity](https://lusito.github.io/typed-ecstasy/modules/_src_core_entity_.html)**: simple containers of components.
* **[Component](https://lusito.github.io/typed-ecstasy/modules/_src_core_component_.html)**: interface for your game Components to implement, they are supposed to be bags of data with no logic whatsoever.
* **[Family](https://lusito.github.io/typed-ecstasy/modules/_src_core_family_.html)**: used to represent a set of entities with a specific collection of components.
* **[Engine](https://lusito.github.io/typed-ecstasy/modules/_src_core_engine_.html)**: main class of the framework, manages all entities and systems.
* **[EntitySystem](https://lusito.github.io/typed-ecstasy/modules/_src_core_entitysystem_.html)**: allows you to implement game logic that may operate on entities of a given family.
* **[Signal](https://lusito.github.io/typed-signals/index.html)**: allows you send and connect to various signals.
