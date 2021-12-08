# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / CharRange

## NumberRange

Very simple usage generate characters from `A` to `Z`
```javascript
new CharRange();
```

So CharRange has at least two options: start and end. Let's try to use it =>
```javascript
new CharRange({
	start: 'A',
	end: 'F',
});
```

Now our code generate characters from `A` to `F`. Looks like easy. But now we have characters going sequentially **one after another**.
Let's try to generate a range with **every second** value from the range from `A` to `F`.
Use option `step` for that.
```javascript
new NumberRange({
	start: 'A',
	end: 'F',
	step: 2,
});
```

So now we have characters: `A`, `C`, `E`. Not bad, not bad.

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new NumberRange({
	start: 'A',
	end: 'F',
	step: 2,
})];
// ['A', 'C', 'E']
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new CharRange({
	start: 'A',
	end: 'L',
	filter: (_, index) => (index % 2 === 0),
	map: (x) => (x.codePointAt(0)),
})];
```

How do you think, what array we're getting? Check you're self =>
```javascript
[65, 67, 69, 71, 73, 75]
```

So, let's go on. What should we do if we want to get only a few values from a very large interval?
Let's take interval from `A` to `Z` and generate only `5` values

```javascript
new CharRange({
	start: 'A',
	count: 5, // Yes, we should use it
});
```

So... It's all about of CharRange