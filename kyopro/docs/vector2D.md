## 概要

整数座標の 2 次元ベクトル。`x` と `y` は `long long`。各演算は `O(1)` で、差・積・外積の中間値が型の範囲に収まることを前提とする。

| API | 動作 |
| --- | --- |
| `vector2D()` / `vector2D(x, y)` | 零ベクトル、または座標 `(x, y)` のベクトルを作る。 |
| `vector2D(stx, sty, enx, eny)` | 始点から終点への変位 `(enx - stx, eny - sty)` を作る。 |
| `a + b` / `a - b` | 成分ごとの和・差を返す。 |
| `a * k` | 両成分を `k` 倍したベクトルを返す。 |
| `vectorproduct(a, b)` | 外積の絶対値を返す。 |
| `vectorproductcomp(a, b)` | 符号付き外積 `a.x * b.y - a.y * b.x` を返す。 |
| `comp(a, b)` | `x < 0` のグループを後ろに置き、同じグループでは外積の符号で比較する。 |

`comp` をソートに使う場合は、零ベクトルを除き、`x = 0` の正・負の方向が同時に現れる入力を避ける。例えば `comp(零ベクトル, 零ベクトル)` が真になるため、零ベクトルを含む場合は `std::sort` の比較関数に必要な条件を満たさない。

実装と使用例は [vector2D.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/geometry/vector2D.cpp)、[vector2D_yukicoder.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/vector2D_yukicoder.test.cpp) を参照。
