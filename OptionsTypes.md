# [Ranging](https://github.com/Crinax/ranging/wiki) / [API](https://github.com/Crinax/ranging/wiki/API) / [Types](https://github.com/Crinax/ranging/wiki/OptionsTypes)

## OptionsTypes

Some name are equivalent. For example `RangeOptionsT` and `IRangeOptions`, The only difference is that the first is a type, and the second is an interface

### RangeOptionsT

It's a base type. Some of the other types are built on its basis.
```typescript
interface IRangeOptions<EdgeT, ItemT, DateT = EdgeT> {
	start?: EdgeT;
	end?: EdgeT | DateT;
	step?: number;
	count?: number;
	map?: (item: ItemT, index: number) => any;
	filter?: (item: ItemT, index: number) => boolean;
}

type RangeOptionsT = IRangeOptions;
```

### AnyRangeOptionsT

```typescript
interface IAnyRangeOptions extends RangeOptionsT<any, any> { }

/*
interface IAnyRangeOptions {
	start?: any;
	end?: any;
	step?: number;
	count?: number;
	map?: (item: any, index: number) => any;
	filter?: (item: any, index: number) => boolean;
}
*/

type RangeOptionsT = IAnyRangeOptions;
```