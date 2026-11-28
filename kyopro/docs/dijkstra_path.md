## 概要

ダイクストラ法で全頂点への最短距離を計算し、指定した終点への経路を復元する。

### `dijkstra(gh, path, v, g, n, Inf, f)`

| 引数 | 意味 |
| --- | --- |
| `gh` | 非負の重みを持つ `graph<T>`。 |
| `path` | 経路の出力先である `vector<int>&`。呼び出し前に空にする。 |
| `v` / `g` / `n` | 始点・終点・頂点数。 |
| `Inf` | 到達不能を表す `T` の値。扱うすべての有限な最短距離より大きくする。 |
| `f` | 真なら距離が同じ緩和で直前の頂点番号が小さい方を選ぶ。経路全体の辞書順を最小化する指定ではない。 |

戻り値は長さ `n` の距離配列で、到達不能な頂点の値は `Inf`。到達できる場合、`path` に始点から終点までが入る。到達できないときも `path` に終点が入るので、到達判定には `dist[g]` を使う。

重み 0 の辺がある場合は `f = false` にする。`f = true` では同距離の頂点同士が互いを直前の頂点として選び、経路復元が止まらないことがある。距離を加算する途中でオーバーフローしない型と `Inf` を使う。

隣接リストの辺数を `m` として、時間 `O(n + m log(m + 1))`、追加メモリ `O(n + m)`。

実装は [dijkstra_path.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/dijkstra_path.cpp) を参照。使用例は [dijkstra_path_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/dijkstra_path_yosupo-judge.test.cpp)。
