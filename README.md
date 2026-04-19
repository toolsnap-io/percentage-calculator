# Percentage Calculator

A collection of methods to calculate percentages in programming and daily life.

## Common Percentage Formulas

- **Percentage of a number:** `(percentage / 100) × number`
- **What percent is X of Y:** `(X / Y) × 100`
- **Percentage change:** `((new - old) / old) × 100`
- **Percentage increase/decrease:** `old × (1 ± percentage/100)`

## Python Examples

```python
# What is 15% of 200?
def percent_of(percent, number):
    return (percent / 100) * number

print(percent_of(15, 200))  # 30.0

# What percent is 25 of 200?
def what_percent(part, whole):
    return (part / whole) * 100

print(what_percent(25, 200))  # 12.5

# Percentage change from 80 to 100
def percent_change(old, new):
    return ((new - old) / old) * 100

print(percent_change(80, 100))  # 25.0
```

## JavaScript Examples

```javascript
const percentOf = (pct, num) => (pct / 100) * num;
const whatPercent = (part, whole) => (part / whole) * 100;
const percentChange = (oldVal, newVal) => ((newVal - oldVal) / oldVal) * 100;

console.log(percentOf(15, 200));       // 30
console.log(whatPercent(25, 200));     // 12.5
console.log(percentChange(80, 100));   // 25
```

## Online Calculator

Need a quick percentage calculation? Try our free [Percentage Calculator](https://risetop.top/percentage-calculator.html) — supports all common percentage operations, no signup needed.

## License

MIT
