## 概要

辺のコストを `T` で持つ隣接リスト。`graph<T>` の既定の `T` は `int`。内部の頂点番号は 0 始まり。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `edge<T>(u, v)` / `edge<T>(u, v, w)` | 始点 `from`、終点 `to`、コスト `cost` を持つ辺を作る。`w` を省略すると `T(1)`。 | `O(1)` |
| `graph<T> g(n, directed, weighted)` | `n` 頂点の空グラフを作る。`directed` は有向かどうか、`weighted` は `read` が重みを読み込むかどうかを指定する。 | `O(n)` |
| `g.add_edge(u, v, w = T(1))` | `u → v` を追加する。無向なら `v → u` も追加する。`weighted` の値にかかわらず `w` を保存する。 | 償却 `O(1)` |
| `g[u]` | `u` から出る辺の `vector<edge<T>>&` を返す。 | `O(1)` |
| `g.read(m, one_indexed)` | 標準入力から `m` 辺を読む。各行は `u v` または `u v w`。重みは `int` として読む。 | `O(m)` |
| `g.read(m, one_indexed, format)` | 重みを `scanf` の書式 `format` で直接 `T` に読む。例えば `T = long long` なら `"%lld"`。 | `O(m)` |

`read` で `one_indexed` を真にすると、入力の頂点番号から 1 を引いて保存する。並行辺と自己ループも追加できる。使用メモリは `O(n + m)`。

実装は [graph_template.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/graph_template.cpp) を参照。使用例は [dijkstra_aoj.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/dijkstra_aoj.test.cpp)。
