## 概要

連結な重み付き木の最近共通祖先（LCA）と根からの距離を求める。全辺の重みは正の整数とし、根からの累積距離が `int` の範囲に収まることを前提とする。`graph<T>` と `sparsetable<int>` に依存する。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `LCA<T> lca(tree, n, root)` | `n` 頂点の木を `root` から探索し、重み付き深さについて前計算する。 | `O(n log(n + 1))` |
| `lca.query(u, v)` | `u` と `v` の最近共通祖先の頂点番号を返す。 | `O(1)` |
| `lca.depthq(v)` | 根から `v` までの経路の重みの和を `int` で返す。 | `O(1)` |
| `eulertour(now, bef, cnt, graph, d, vs, depth, id)` | 構築用の再帰関数。現在の頂点 `now`、親 `bef`、重み付き深さ `d` を受け取り、`vs` と `depth` に訪問列を追加し、`cnt` で訪問位置を進め、`id` に初出位置を記録する。 | `O(n)` |

距離は `depthq(u) + depthq(v) - 2 * depthq(query(u, v))`。式の中間値にも十分な型を使う。重みが 0 以下の辺があると、重み付き深さの最小位置から祖先を特定できない場合がある。使用メモリは `O(n log(n + 1))`。重みなし版と同じ型名・関数名を使うため、同じ翻訳単位では片方を選ぶ。

実装は [LCA_weighted.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/LCA_weighted.cpp) を参照。使用例は [LCA_weighted_yukicoder.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/LCA_weighted_yukicoder.test.cpp)。
