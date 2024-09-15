## September 14, 2024

I forgot how poorly TypeScript handles currying. In particular, currying doesn't mix well with generics and overload signatures. This means certain functions will have to be manually curried. I think this will actually work okay, because the functions fall into a few categories:

- Unary functions.
- Variadic functions: e.g. `compose`.
- Those that duplicate built-in JavaScript functionality: `add()`, `get()`, `map()`. There's no reason to use these in an uncurried form.
- Those that take `unknown` arguments: `equals()`, `is()`. These can be curried without any problems.
- Those that take concrete argument types: `leftpad`, `indent`, `prepend`.

I think it is possible to _un_-curry generic curried functions when all the type arguments can be bound early. E.g. I think `push<T>(item: T, array: T[]): T[]` can be created from `const push = <T>(item: T) => (array: T[]): T[] => ...`

[TypeScript playground for today](https://www.typescriptlang.org/play/?ts=5.4.5#code/JYOwLgpgTgZghgYwgAgPICMBWEFmQbwChlkB9AHgA1kIAPSEAEwGc0scwAaNAVzAD4AFGAAWwZgC5klbjCmDaUygEpkAXn68wyqaj6EAvoUKhIsRCgCqzaAWLIQcALYQpzMFFABze3C+uHHid0aF9GRigIZklkd08QHxJgRikQIJCoewAHCDAYgAVcgG0AXUNjU2h4JGRCvCISRxc3D29ywgQAexB3ZH88NWRyABVuAGkaeggmVgBrCABPTphkYaF5hakx1Q1kQU6sKWGdVaKxkvVNA8wijbLCRhwAGzhI5BgeEFxgbuQeGygghO1lCjwQLzeHy+YB+ID+AOYQKkIKgpWMXR6eFo6nh0ERygAdE44FlBP1BAAiZIU5SqZhwGHMGDAKKBYLQNGEf7QIEE0hk3KUpoQGl0hniZmsuJtbmAwn88kUvwi2mxcVMlmsNLszKEMALHLISyOKALcgAQW4ACFNINBHApOadporcZCFDvr8KJbkFbuABhISvLyO2QARmRJrNPptsgATJHXma-chAyd-e7Pp64d7rUGoCHkD6YBGjVGLXmTq6PTCvRb84WnY7M9DYWR7QWpHAQAtuAT+zAel2e6UTt2FnYSJEwDwoHDB8wCZFGDwkIJ7bJne97cpuMHlO1+bKgdxFcLRWrGZLWNKEoQjwCT31BRTz7vYpdYgSwJ1LFkclA-pwDYQJilemqxK0d4Pjyqr0uBrIoui3S9DYAxDKMyATHQDAsMgGzLKs6yLFs3A8FkjAMgEggAG5wE8PABMMZwlFuzHnFu+yHKsJzDJ+RDtDWbYYu43ZgCMQh0QxTEnECn58Q0yDTrOcJybsUmMYegjHu+aGUjkeQUtwekAAzGS+57cGpmgUla9GPFAlHMCIopweq15GgCQA)