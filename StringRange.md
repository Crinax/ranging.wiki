# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / StringRange

## StringRange

Very simple usage generate sequence of characters from source: `Hello world!`
```javascript
new StringRange({ source: 'Hello, world!' });
```

So StringRange has at least three options: source, start and end. Let's try to use it =>
```javascript
new StringRange({
	source: 'Hello, world!',
	start: 5,
	end: 10,
});
```

Now our code generate characters from `,` to `l`. Looks like easy. But now we have characters going sequentially **one after another**.
Let's try to generate a range with **every second** value from the range from `,` to `l`.
Use option `step` for that.
```javascript
new StringRange({
	source: 'Hello, world!',
	start: 5,
	end: 10,
	step: 2,
});
```

So now we have characters: `,`, `w`, `r`. Not bad, not bad.

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new StringRange({
	source: 'Hello, world!',
	start: 5,
	end: 10,
	step: 2,
})];
// [',', 'w', 'r']
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new StringRange({
	source: 'Hello, world!',
	filter: (_, index) => (index % 2 === 0),
	map: (x) => x === 'l' ? 'X' : x,
})];
```

How do you think, what array we're getting? Check you're self =>
```javascript
['H', 'X', 'o', ' ', 'o', 'X', '!']

```

So, let's go on. What should we do if we want to get only a few values from a very large interval?
Let's take interval from `5` to **end of source** and generate only `10` values

```javascript
new StringRange({
	source: 'It is very big string!',
	start: 5,
	count: 10, // Yes, we should use it
});
```

So... It's all about of StringRange