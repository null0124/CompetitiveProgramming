## 概要

Union-Find に各集合の要素を列挙する機能を加える。集合内の要素を循環リストでつなぐ。要素の範囲は `[0, n)`。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `set_enumerate sets(n)` | `n` 個の単独集合を作る。 | `O(n)` |
| `sets.size()` | 全要素数 `n` を返す。 | `O(1)` |
| `sets.size(x)` | `x` が属する集合の要素数を返す。 | 償却 `O(α(n))` |
| `sets.find(x)` | `x` が属する集合の代表元を返す。 | 償却 `O(α(n))` |
| `sets.same(x, y)` | 2 要素が同じ集合に属するかを返す。 | 償却 `O(α(n))` |
| `sets.unite(x, y)` | 2 つの集合を結合する。戻り値は `void`。 | 償却 `O(α(n))` |
| `sets.enumerate(x)` | `x` から始めて、同じ集合の要素を循環リスト順に返す。 | `O(集合の要素数)` |
| `sets.get_all()` | すべての集合を `vector<vector<int>>` で返す。 | `O(n)` |

`α` は逆 Ackermann 関数。列挙順は併合の順序に依存する。内部で `unionfind` を使い、使用メモリは `O(n)`。

実装と使用例は [set_enumerate.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/datastructure/set_enumerate.cpp)、[set_enumerate.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/set_enumerate.test.cpp) を参照。
