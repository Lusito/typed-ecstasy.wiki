## No ComponentMappers
ComponentMappers in Ashley where created to avoid the costly call to ComponentType.getFor(Class).
In C++ it's possible to avoid this completely by using template functions, which do all the work during compile time.
So not having these ComponentMappers is not slower in typed-ecstasy. It's just easier to use, and could even be faster:

```typescript
entity.get(PositionComponent);
```

## typed-signals vs Ashley Signals & Event Listeners

I've come across this neat article about a good C++11 signal system:
[Performance of a C++11 Signal System](https://testbit.eu/cpp11-signal-system-performance/)
This allows for a bit more flexible signals than the ones Ashley provides.
I've replaced all occurences of the old `Signal` and `EventListener` with [typed-signals](https://github.com/Lusito/typed-signals), a TypeScript port of said article.

## Pooling
Currently no pooling is in place, but it will most like come soon.