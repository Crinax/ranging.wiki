# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / NumberRange

## NumberRange

Very simple usage generate numbers from `0` to `Infinity`
```javascript
new NumberRange();
```

So NumberRange has at least two options: start and end. Let's try to use it =>
```javascript
new NumberRange({
	start: 10,
	end: 20,
});
```

Now our code generate numbers from `10` to `20`. Looks like easy. But now we have numbers going sequentially **one after another**.
Let's try to generate a range with **every second** value from the range from `10` to `20`.
Use option `step` for that.
```javascript
new NumberRange({
	start: 10,
	end: 20,
	step: 2,
});
```

So now we have numbers: `10`, `12`, `14`, ..., `20`. Not bad, not bad.

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new NumberRange({
	start: 10,
	end: 20,
	step: 2,
})];
// [10, 12, 14, 16, 18, 20]
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new NumberRange({
	start: 10,
	end: 20,
	filter: (x) => (x % 2 === 0),
	map: (x) => (x ** 2),
})];
```

How do you think, what array we're getting? Check you're self =>
```javascript
[100, 144, 196, 256, 324, 400]
```

So, let's go on. What should we do if we want to get only a few values from a very large interval?
Let's take interval from `5` to `Infinity` and generate only `10` values

```javascript
new NumberRange({
	start: 10,
	count: 10, // Yes, we should use it
});
```

Integer numbers... Integer numbers... I don't want to use integer values, what I need to do to generate float range?
**Answer**: Use `float` option and float numbers.
```javascript
new NumberRange({
	start: 100,
	end: 101,
	step: 0.1,
	float: true,
});
```

And we'll get correct range, from `100` to `101`: `100.0`, `100.1`, `100.2`, `100.3`, ..., `100.9`, `101`

If you read the [README.md](https://github.com/Crinax/ranging#floating-point-numbers), you most likely noticed the approximation error
Let's sum float numbers from previous range =>
```javascript
new NumberRange({
	start: 100,
	end: 101,
	step: 0.1,
	float: true,
}).sum;
```

In the same way, you can use `product` getter to get product of numbers correctly.
```javascript
new NumberRange({
	start: 100,
	end: 101,
	step: 0.1,
	float: true,
}).product;
```

As result we'll get sum of numbers: `100.0`, `100.1`, `100.2`, `100.3`, ..., `100.9`, `101`

So... It's all about of NumberRange