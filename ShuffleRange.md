# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / ShuffleRange

## ShuffleRange

Let's create three ranges: numbers, chars and merged range
```javascript
const numbers = new NumberRange({ start: 10, end: 15 });
const chars = new CharRange({ start: 'A', end: 'Z' });
const merged = new MergeRange({ ranges: [numbers, chars] });
```

The simplest way to use ShuffleRange =>
```javascript
new ShuffleRange({ range: merged });
```

Looks like easy. Let's go on. Use count to get fixed length range
```javascript
new ShuffleRange({ range: merged, count: 5 });
```

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new ShuffleRange({
	range: merged,
	count: 5,
})];
// [11, 'A', 'B', 'C', 'D', 12]
```

Have you noticed this? ShuffleRange has one specific effect - the chance that the element at the beginning of the `shuffle` also occurs at the beginning of the transmitted range is very high. To fix this, there is a special parameter `picking`. Let's try to use it =>

```javascript
[...new ShuffleRange({
	range: merged,
	count: 5,
	picking: 3,
})];
// [11, 10, 14, 'A', 15, 'C']
```

The larger this number is, the higher the probability that this event will have a small probability.

o you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new ShuffleRange({
	range: merged,
	count: 5,
	picking: 3,
	filter: (_, index) => (index % 2 === 0),
	map: (x) => String(x),
})];
```

Result
```javascript
['11', '12', '15', 'D', 'C', 'G']
```

So... It's all about ShuffleRange