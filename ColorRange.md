# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / ColorRange

## ColorRange

Very simple usage generate colors from `#000000` to `#FFFFFF`
```javascript
new ColorRange();
```

So ColorRange has at least two options: start and end. Let's try to use it =>
```javascript
new ColorRange({
	start: '#000000',
	end: '#00000F',
});
```

Now our code generate colors from `#000000` to `#00000F`. Looks like easy. But now we have colors going sequentially **one after another**.
Let's try to generate a range with **every second** value from the range from `#000000` to `#00000F`.
Use option `step` for that.
```javascript
new ColorRange({
	start: '#000000',
	end: '#00000F',
	step: 2,
});
```

So now we have colors: `#000000`, `#000002`, `#000004`, ..., `#00000C`, `#00000E`  Not bad, not bad.

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new ColorRange({
	start: '#000000',
	end: '#00000F',
	step: 2,
})];
/*
[
	`#000000`,
	`#000002`,
	`#000004`,
	`#000006`,
	`#000008`,
	`#00000A`,
	`#00000C`,
	`#00000E`,
]
*/
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new ColorRange({
	start: '#000000',
	end: '#00000F',
	filter: (_, index) => (index % 2 === 0),
	map: (x) => (x.replace('0', 'F')),
})];
```

How do you think, what array we're getting? Check you're self =>
```javascript
[
	`#F00000`,
	`#F00002`,
	`#F00004`,
	`#F00006`,
	`#F00008`,
	`#F0000A`,
	`#F0000C`,
	`#F0000E`,
]
```

So, let's go on. What should we do if we want to get only a few values from a very large interval?
Let's take interval from `#000000` to `#FFFFFF` and generate only `5` values

```javascript
new ColorRange({
	count: 5, // Yes, we should use it
});
```

So... It's all about of ColorRange