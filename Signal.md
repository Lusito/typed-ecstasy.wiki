I've come across this neat article about a good C++11 signal system:
[Performance of a C++11 Signal System](https://testbit.eu/cpp11-signal-system-performance/)
This allows for a bit more flexible signals than the ones Ashley provides.
I've replaced all occurences of the old `Signal` and `EventListener` with [typed-signals](https://github.com/Lusito/typed-signals), a TypeScript port of said article.
