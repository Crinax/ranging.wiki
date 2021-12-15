# [Ranging](https://github.com/Crinax/ranging/wiki) / [Usage](https://github.com/Crinax/ranging/wiki/Usage) / Methods for all ranges

## Methods for all ranges

Use `stringify` to convert range to string. Let's try it =>
```javascript
new NumberRange({ start: 10, end: 15 }).stringify;
// 101112131415
```

Do you remember `reduce` method from array? So let's try it on ranges =>
```javascript
new NumberRange({ start: 1, end: 10 }).reduce((a, b) => a + b, 0);
// 55
```

So... Use `length` to get length of range
```javascript
new NumberRange({ start: 1, end: 10 }).length;
// 10
```

You can use ranges in loop, use `iterator` to get iterator
```javascript
const numbers = new NumberRange({ start: 1, end: 10 });

for (let i of numbers.iterator)
	console.log(i);
// 1
// 2
// 3
// 4
// 5
// 6
// 7
// 8
// 9
// 10
```

