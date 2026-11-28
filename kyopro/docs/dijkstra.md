## 概要

辺の重みが非負のグラフに対し、ダイクストラ法で 1 頂点から全頂点への最短距離を求める。

### `dijkstra(g, v, n, Inf)`

- `g` は `graph<T>`、`v` は始点、`n` は頂点数。
- `Inf` は到達不能を表す `T` の値。扱うすべての有限な最短距離より大きくする。緩和時の足し算が `T` の範囲に収まることも必要。
- 戻り値は長さ `n` の `vector<T>`。始点の距離は 0、到達不能な頂点の距離は `Inf`。
- 隣接リストの辺数を `m` として、時間 `O(n + m log(m + 1))`、追加メモリ `O(n + m)`。更新済みの古いキュー要素は取り出したときに捨てる。

実装は [dijkstra.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/dijkstra.cpp) を参照。使用例は [dijkstra_aoj.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/dijkstra_aoj.test.cpp)。
