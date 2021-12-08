# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / [TimeUnit]Range

## [TimeUnit]Range

### Introduction
This wiki page the same to all `[TimeUnit]Range`, where TimeUnit is one of `Millisecond`, `Second`, `Minute`, `Hour`, `Day`, `Month`, `Year`.

### Wiki

Very simple usage generate dates from `Date.now()` to `Infinity`
```javascript
new YearRange();
```

So [TimeUnit]Range has at least two options: start and end. Let's try to use it =>
```javascript
new MillisecondRange({
	start: new Date('2021-09-18T05:35:37.352Z'),
    end: new Date('2021-09-18T05:35:37.360Z'),
});
```

Now our code generate dates from `2021-09-18T05:35:37.352Z` to `2021-09-18T05:35:37.360Z`. Looks like easy. But now we have dates going sequentially **one after another**.
Let's try to generate a range with **every second** value from the range from `2021-09-18T05:35:37.352Z` to `2021-09-18T05:35:37.360Z`.
Use option `step` for that.
```javascript
new MillisecondRange({
	start: new Date('2021-09-18T05:35:37.352Z'),
    end: new Date('2021-09-18T05:35:37.360Z'),
	step: 2,
});
```

So now we have dates: `2021-09-18T05:35:37.352Z`, `2021-09-18T05:35:37.354Z`, `2021-09-18T05:35:37.356Z`, ..., `2021-09-18T05:35:37.360Z`. Not bad, not bad.

But here's the problem, we always get some kind of object, how do we get an array of these values? So answer is easy => use `...` operator.
```javascript
[...new MonthRange({
	start: new Date('2021-09-18T05:35:37.352Z'),
    end: new Date('2021-12-18T05:35:37.352Z'),
	step: 2,
})];

// [2021-09-18T05:35:37.352Z, 2021-11-18T05:35:37.352Z]
```

Do you remember array? We may filter array with the help `filter` method and change values with the help `map` method. Let's try to use it as options =>
```javascript
[...new DayRange({
	start: new Date('2021-09-18T05:35:37.352Z'),
    end: new Date('2021-09-28T05:35:37.352Z'),
	filter: (x) => (x.getDate() % 2 === 0),
	map: (x) => x.getDate(),
})];
```

How do you think, what array we're getting? Check you're self =>
```javascript
[18, 20, 22, 24, 26, 28]
```

So, let's go on. What should we do if we want to get only a few values from a very large interval?
Let's take interval from `2021-09-18T05:35:37.352Z` to `Infinity` and generate only `10` values
```javascript
new MinuteRange({
	start: new Date('2021-09-18T05:35:37.352Z'),
	count: 10, // Yes, we should use it
});
```

Imagine that you need to make a schedule for a whole month. Your lessons will take place only on Mondays at 14:00. You can do this as follows:
```javascript
new DayRange({
	start: new Date('2021-09-01T14:00:00.000Z'),
	end: new Date('2021-09-30T14:00:00.000Z'),
	weekdays: [1] // 0 - Sunday, 1 - Monday, etc.
});
```

In the same way, you can make a schedule only for leap years at a certain time and on a certain day. Let it be May 5 at 15:00. We will make 10 tasks.
```javascript
[...new YearRange({
	start: new Date('2021-05-05T15:00:00.000Z'),
	count: 10,
	leapYear: true,
})];
```

So... It's all about of `[TimeUnit]Range`