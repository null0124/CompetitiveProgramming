## 概要

互いに素な集合を管理する Union-Find。要素は `0` から `n - 1` までの整数。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `unionfind uf(n)` | `n` 個の要素をそれぞれ単独の集合として作る。 | `O(n)` |
| `uf.init(n)` | 現在の集合を初期化し、`n` 個の単独集合を作り直す。 | `O(n)` |
| `uf.find(a)` | `a` が属する集合の代表元を返す。途中の親を付け替える。 | 償却 `O(α(n))` |
| `uf.unite(a, b)` | 異なる集合なら併合して `true`、既に同じなら `false` を返す。 | 償却 `O(α(n))` |
| `uf.same(a, b)` | 2 要素が同じ集合に属するかを返す。 | 償却 `O(α(n))` |
| `uf.size(a)` | `a` が属する集合の要素数を返す。 | 償却 `O(α(n))` |

`α` は逆 Ackermann 関数。経路圧縮とサイズによる併合を使い、使用メモリは `O(n)`。併合で代表元が変わることがある。

実装と使用例は [unionfind.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/datastructure/unionfind.cpp)、[unionfind_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/unionfind_yosupo-judge.test.cpp) を参照。
