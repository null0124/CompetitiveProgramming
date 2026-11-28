## 概要

Binary Indexed Tree（Fenwick Tree）で、数列の一点加算と区間和を扱う。要素番号は 0 始まりで、区間は半開区間 `[l, r)`。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `BIT<T> bit(n)` | 長さ `n` の全要素を 0 で初期化する。 | `O(n)` |
| `bit.add(i, x)` | `0 ≤ i < n` の要素 `i` に `x` を加える。 | `O(log n)` |
| `bit.sum(r)` | `0 ≤ r ≤ n` に対して `[0, r)` の和を返す。 | `O(log n)` |
| `bit.sum(l, r)` | `0 ≤ l ≤ r ≤ n` に対して `[l, r)` の和を返す。 | `O(log n)` |
| `bit.LSB(x)` | 正の整数 `x` の最下位の 1 ビットが表す値を返す。`x = 0` なら 0。 | `O(1)` |

`T` は 0 で初期化でき、加減算ができる型。加減算を定数時間とすると、使用メモリは `O(n)`。

```cpp
BIT<long long> bit(5);
bit.add(0, 4);
bit.add(2, 7);
auto sum = bit.sum(1, 4);  // 7
```

実装と使用例は [BIT.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/datastructure/BIT.cpp)、[BIT_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/BIT_yosupo-judge.test.cpp) を参照。
