# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / RandomCharRange

## RandomCharRange

So RandomCharRange has at least two options: start and end. Let's try to use it =>
```javascript
new RandomCharRange({
	start: 'A',
	end: 'F',
});
```

Now our code generate random characters from `A` to `F`. Looks like easy. But it infinity generator. Use count options for fixed length
```javascript
new RandomCharRange({
	start: 'A',
	end: 'F',
	count: 5,
});
```

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new RandomCharRange({
	start: 'A',
	end: 'F',
	count: 3,
})];
// [ 'A', 'F', 'E' ]
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new RandomCharRange({
	start: 'A',
	end: 'L',
	count: 5,
	filter: (x) => (x.codePointAt(0) % 2 === 0),
	map: (x) => (x.codePointAt(0)),
})];
```

Result:
```javascript
[66, 68, 74, 68, 74]
```

So... It's all about of RandomCharRange