## September 14, 2024

I forgot how poorly TypeScript handles currying. In particular, currying doesn't mix well with generics and overload signatures. This means certain functions will have to be manually curried. I think this will actually work okay, because the functions fall into a few categories:

- Unary functions.
- Variadic functions: e.g. `compose`.
- Those that duplicate built-in JavaScript functionality: `add()`, `get()`, `map()`. There's no reason to use these in an uncurried form.
- Those that take `unknown` arguments: `equals()`, `is()`. These can be curried without any problems.
- Those that take concrete argument types: `leftpad`, `indent`, `prepend`.

I think it is possible to _un_-curry generic curried functions when all the type arguments can be bound early. E.g. I think `push<T>(item: T, array: T[]): T[]` can be created from `const push = <T>(item: T) => (array: T[]): T[] => ...`

