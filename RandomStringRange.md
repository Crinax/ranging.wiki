# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / RandomStringRange

## RandomStringRange

So RandomStringRange has at least three options: source, start and end. Let's try to use it =>
```javascript
new RandomStringRange({
	source: 'Hello, world!',
	start: 0,
	end: 12,
});
```

Now our code generate random numbers from `A` to `F`. Looks like easy. But it infinity generator. Use count options for fixed length
```javascript
new RandomStringRange({
	source: 'Hello, world!',
	start: 0,
	end: 12,
	count: 5,
});
```

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new RandomStringRange({
	source: 'Hello, world!',
	start: 0,
	end: 12,
	count: 3,
})];
// ['l', 'o', 'H']
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new RandomStringRange({
	source: 'Hello, world!',
	start: 0,
	end: 12,
	count: 5,
	filter: (x) => (x.codePointAt(0) % 2 === 0),
	map: (x) => (x.codePointAt(0)),
})];
```

Result:
```javascript
[72, 44, 108, 108, 108]
```

So... It's all about of RandomStringRange