## 概要

入次数が 0 の頂点をキューで処理し、有向グラフのトポロジカル順序を求める。

### `topological_sort(g, v)`

- `g` は有向の `graph<T>`、`v` は頂点数。頂点番号は `[0, v)`。辺の重みは使わない。
- 戻り値は処理した頂点の `vector<int>`。DAG ではすべての頂点が入り、各辺の始点が終点より先に現れる。
- 閉路があると返る頂点数が `v` より少なくなるため、長さで検出できる。
- 辺数を `m` として、時間 `O(v + m)`、追加メモリ `O(v)`。

実装は [topological_sort.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/topological_sort.cpp) を参照。
