# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / ZipRange

## ZipRange

So. Look => The simplest way to use it:
- Create two ranges
> ```javascript
> const numbers = new NumberRange({ start: 10, end: 15 });
> const chars = new CharRange({ start: 'A', end: 'Z' });
> ```

- Now, merge it
> ```javascript
> new ZipRange({ keys: chars, values: numbers });
> ```

Looks like easy. Let's go on. Use count to get fixed length range
```javascript
new ZipRange({
	keys: chars,
	values: numbers,
	count: 5,
});
```

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new ZipRange({
	keys: chars,
	values: numbers,
	count: 5,
	step: 2,
})];
// [{ B: 11 }, { D: 13 }, { F: 15 }]
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new ZipRange({
	keys: chars,
	values: numbers,
	count: 5,
	filter: (_, index) => (index % 2 === 0),
	map: (x) => Object.values(x),
})];
```

How do you think, what array we're getting? Check you're self =>
```javascript
[[ 10 ], [ 12 ], [ 14 ]]
```

Okay, we understand how to get a part of the object, but what if we need to get the whole object completely? There is a `dict` getter for this
```javascript
new ZipRange({
	keys: chars,
	values: numbers,
	count: 5,
	step: 2,
}).dict;
// { B: 11, D: 13, F: 15 }
```

So... It's all about ZipRange