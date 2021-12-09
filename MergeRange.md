# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / MergeRange

## MergeRange

So. Look => The simplest way to use it:
- Create two ranges
> ```javascript
> const numbers = new NumberRange({ start: 10, end: 15 });
> const chars = new CharRange({ start: 'A', end: 'Z' });
> ```

- Now, merge it
> ```javascript
> new MergeRange({ ranging: [numbers, chars] });
> ```

Looks like easy. Let's go on. Use count to get fixed length range
```javascript
new MergeRange({ ranges: [numbers, chars], count: 5 });
```

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new MergeRange({
	ranges: [numbers, chars],
	count: 5,
	step: 2,
})];
// [10, 12, 14, 'A', 'C']
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new MergeRange({
	ranges: [numbers, chars],
	count: 5,
	filter: (x) => (x % 2 === 0),
	map: (x) => typeof x === 'number' ? (x ** 2) : x,
})];
```

How do you think, what array we're getting? Check you're self =>
```javascript
[100, 144, 196]
```

So... It's all about MergeRange