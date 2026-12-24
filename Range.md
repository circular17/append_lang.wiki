A range is a sequence of integers, from a start to an end.

## ✅ Available

* `0..=10` is the range from 0 to 10 included
* `0..<10` is the range from 0 to 10 excluded (up to 9)

If the end is before the start, the range is empty.

```scala
1..=3 loop @i { i print }
var r: range = 0..<10
r count \ print              // 10
1..=4 \ list \ print         // [1, 2, 3, 4]
1..=4 \ reduce 0; '+' \ print   // 10
```

A range has a lower priority than calculations and function calls: `0..<n + 1` is `0..<(n + 1)`.

## 💡 Ideas

Step:

* `0..<10 by 2` is the range 0, 2, 4, 6, 8

Descending ranges:

* `20..>=10` is the range from 20 down to 10 included
* `20..>10 by 2` is the range 20, 18, 16, 14, 12

Ranges with a number of elements:

* `10+..5` is the range from 10 with 5 elements (up to 14)
* `10-..5` is the range from 10 descending with 5 elements (down to 6)
