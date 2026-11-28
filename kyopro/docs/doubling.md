## 概要

各頂点の次の行き先が 1 つ定まるとき、2 のべき乗回の遷移を前計算して、指定回数後の頂点を求める。頂点番号は `[0, n)`、行き先がない場合は `-1`。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `doubling db(n, k, f1, f2)` | 頂点数 `n`、最大遷移回数 `k ≥ 1` を基に表を作る。通常の頂点遷移では `f1` と `f2` の両方に、2 つの引数のうち第 2 引数を返す関数を渡す。 | `O(n log(k + 1))` |
| `db.set(i, x)` | 頂点 `i` の 1 回先を `x` に設定する。未設定なら `-1`。 | `O(1)` |
| `db.build()` | `2^j` 回の遷移をつないで前計算する。再構築する場合、`f1` の第 1 引数には構築済みの値が入り得る。 | `O(n log(k + 1))` |
| `db.query(v, x)` | `0 ≤ x ≤ k` に対して、`v` から `x` 回進んだ頂点を返す。途中で行き先がなくなれば `-1`。 | `O(log(k + 1))` |

`f1(old, dest)` は表に保存する値、`f2(cur, dest)` はクエリ中の次の頂点を返す。返り値には有効な頂点番号か `-1` を使う。使用メモリは `O(n log(k + 1))`。

```cpp
auto next_vertex = [](int, int dest) { return dest; };
doubling db(3, 10, next_vertex, next_vertex);
db.set(0, 1);
db.set(1, 2);
db.build();
auto v = db.query(0, 2);  // 2
```

実装は [doubling.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/others/doubling.cpp) を参照。
