# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / RandomDateRange

## RandomDateRange

So RandomDateRange has at least two options: start and end. Let's try to use it =>
```javascript
new RandomDateRange({
	start: new Date('2021-09-01T14:00:00.000Z'),
	end: new Date('2025-09-01T14:00:00.000Z'),
});
```

Now our code generate random characters from `2021-09-01T14:00:00.000Z` to `2025-09-01T14:00:00.000Z`. Looks like easy. But it infinity generator. Use count options for fixed length
```javascript
new RandomDateRange({
	start: new Date('2021-09-01T14:00:00.000Z'),
	end: new Date('2021-12-01T14:00:00.000Z'),
	count: 5,
});
```

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new RandomDateRange({
	start: new Date('2021-09-01T14:00:00.000Z'),
	end: new Date('2021-09-01T16:00:00.000Z'),
	count: 3,
})];
// [2021-09-01T14:10:20.201Z, 2021-09-01T14:34:08.841Z, 2021-09-01T15:00:42.077Z]
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new RandomDateRange({
	start: new Date('2021-09-01T14:00:00.000Z'),
	end: new Date('2021-09-01T16:00:00.000Z'),
	count: 5,
	filter: (x) => (x.getTime() % 2 === 0),
	map: (x) => x.getTime(),
})];
```

Result:
```javascript
[1630508818888, 1630509073738, 1630508996860, 1630510619488, 1630510140242]
```

Imagine that you need to make a schedule for a whole month. Your lessons will take place only on Mondays at 14:00. You can do this as follows:
```javascript
new RandomDateRange({
	start: new Date('2021-09-01T14:00:00.000Z'),
	end: new Date('2021-12-30T14:00:00.000Z'),
	count: 5,
	weekdays: [1], // 0 - Sunday, 1 - Monday, etc.
});
```

In the same way, you can make a schedule only for leap years at a random time and on a random day. We will make 10 tasks.
```javascript
new RandomDateRange({
	start: new Date('2021-05-05T15:00:00.000Z'),
	end: new Date('2060-05-05T15:00:00.000Z')
	count: 10,
	leapYear: true,
});
```

So... It's all about of RandomDateRange