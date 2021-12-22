# [Ranging](https://github.com/Crinax/ranging/wiki) / [API](https://github.com/Crinax/ranging/wiki/API) / [Types](https://github.com/Crinax/ranging/wiki/OptionsTypes)

## OptionsTypes

Some name are equivalent. For example `RangeOptionsT` and `IRangeOptions`, The only difference is that the first is a type, and the second is an interface

### RangeOptionsT
Basic record: `RangeOptionsT<EdgeT, ItemT, DateT = EdgeT>`
1. `start`(`EdgeT`) - value from which to start generation
2. `end`(`EdgeT | DateT`) - value with wich generation ends
3. `step`(`number`) - value by wich `start` is increased each time
4. `count`(`number`) - value which shows number  of elements in range
5. `map`(`(item: ItemT; index: number) => any`) - function (method) which is applied to each element and replaces it with result of execution
6. `filter`(`(item: ItemT; index: number) => boolean`) - function (method) wich is applied to each element and return it if applying function returned true

**It's a base type. Some of the other types are built on its basis.**

### AnyRangeOptionsT

### CharRangeOptionsT
