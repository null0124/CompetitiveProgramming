## 概要

累積値を前計算する。区間の値を 2 つの累積値から復元できる演算に使う。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `cumulativesum<T> cs(a, e, f, rev)` | 配列 `a` から `cs[0] = e`、`cs[i + 1] = f(cs[i], a[i])` の順に構築する。`f` と `rev` は `T(T, T)` として呼べる関数。 | `O(n)` |
| `cs.query(l, r)` | `0 ≤ l ≤ r ≤ n` に対して `rev(cs[r], cs[l])` を返す。 | `O(1)` |

区間和なら `e = 0`、`f(x, y) = x + y`、`rev(x, y) = x - y`。区間 XOR なら `e = 0`、`f` と `rev` の両方に XOR を指定する。演算と値のコピーが定数時間なら上表の計算量で、使用メモリは `O(n)`。

実装は [cumulative-sum.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/others/cumulative-sum.cpp) を参照。使用例は [cumulative-sum_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/cumulative-sum_yosupo-judge.test.cpp)。
