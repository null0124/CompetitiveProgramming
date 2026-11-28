## 概要

非負の重みを持つ無向木を 2 回 DFS して、直径の長さと頂点列を求める。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `diameter(g, cost, cur = 0)` | `cur` を起点に 2 回探索する。呼び出し前に `cost` を 0 で初期化する。直径が正なら `cost` に長さを設定し、端点から端点までの頂点列を返す。 | 最悪 `O(n²)` |
| `diameter1(g, cur, bef, cnt, ma, idx)` | 内部用の DFS。`cur` は現在の頂点、`bef` は親、`cnt` は探索起点からの距離。既知の最大値 `ma` を超えたら距離と頂点 `idx` を更新する。 | `O(n)` |
| `diameter2(g, cur, bef, ret, route, cnt, cost)` | 内部用の DFS。`route` に現在の経路を保持し、より遠い葉に着くたびに `cost` と返却用の経路 `ret` を更新する。 | 最悪 `O(n²)` |

経路を更新するたびに頂点列をコピーするため、最悪時間は二次。追加メモリは `O(n)`。頂点が 1 個の場合や全辺の重みが 0 の場合、`cost = 0` で呼び出すと空の頂点列が返る。

実装は [tree-diameter.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/tree-diameter.cpp) を参照。使用例は [tree-diameter_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/tree-diameter_yosupo-judge.test.cpp)。
