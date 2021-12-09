# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / RandomNumberRange

## RandomNumberRange

So NumberRange has at least two options: start and end. Let's try to use it =>
```javascript
new RandomNumberRange({
	start: 10,
	end: 20,
});
```

Now our code generate random numbers from `10` to `20`. Looks like easy. But it infinity generator. Use count options for fixed length
```javascript
new RandomNumberRange({
	start: 10,
	end: 20,
	count: 10,
});
```

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new RandomNumberRange({
	start: 10,
	end: 20,
	count: 10,
})];
// [16, 19, 19, 17, 19, 16, 13, 18, 10, 20]

```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new RandomNumberRange({
	start: 10,
	end: 20,
	count: 5,
	filter: (x) => (x % 2 === 0),
	map: (x) => (x ** 2),
})];
```

How do you think, what array we're getting? Check you're self =>
```javascript
[256, 196, 256, 324, 256]
```
I was joking. It is random :D

Integer numbers... Integer numbers... I don't want to use integer values, what I need to do to generate float range?
**Answer**: Use `float` option and float numbers.
```javascript
new RandomNumberRange({
	start: 100,
	end: 101,
	count: 5,
	float: true,
});
```

And we'll get correct random range, from `100` to `101`.

If you read the [README.md](https://github.com/Crinax/ranging#floating-point-numbers), you most likely noticed the approximation error
Let's sum float numbers from previous range =>
```javascript
new RandomNumberRange({
	start: 100,
	end: 101,
	count: 5,
	float: true,
}).sum;
```

In the same way, you can use `product` getter to get product of numbers correctly.
```javascript
new RandomNumberRange({
	start: 100,
	end: 101,
	count: 5,
	float: true,
}).product;
```

As result we'll get sum of random numbers from `100` to `101`.

So... It's all about of RandomNumberRange.