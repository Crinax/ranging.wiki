# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / RandomColorRange

## RandomColorRange

So RandomColorRange has at least two options: start and end. Let's try to use it =>
```javascript
new RandomColorRange({
	start: '#000000',
	end: '#00000F',
});
```

Now our code generate random characters from `A` to `F`. Looks like easy. But it infinity generator. Use count options for fixed length
```javascript
new RandomColorRange({
	start: '#000000',
	end: '#00000F',
	count: 5,
});
```

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new RandomColorRange({
	start: '#000000',
	end: '#00000F',
	count: 3,
})];
// ['#00000F', '#000006', '#000002']
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new RandomColorRange({
	start: '#000000',
	end: '#0000F0',
	count: 5,
	filter: (x) => (parseInt(x.slice(1), 16) % 2 === 0),
	map: (x) => (parseInt(x.slice(1), 16)),
})];
```

Result:
```javascript
[220, 96, 184, 222, 210]
```

So... It's all about of RandomColorRange