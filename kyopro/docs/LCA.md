## 概要

連結な木の最近共通祖先（LCA）を求める。オイラーツアーで得た深さの列に Sparse Table を構築する。`graph<T>` と `sparsetable<int>` に依存する。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `LCA<T> lca(tree, n, root)` | `n` 頂点の木を頂点 `root` で根付けし、前計算する。深さには辺数を使う。 | `O(n log(n + 1))` |
| `lca.query(u, v)` | 頂点 `u` と `v` の最近共通祖先の頂点番号を返す。 | `O(1)` |
| `lca.depthq(v)` | 根から `v` までの辺数を返す。 | `O(1)` |
| `eulertour(now, bef, cnt, graph, d, vs, depth, id)` | 構築用の再帰関数。`now` は現在の頂点、`bef` は親、`d` は深さ。`vs` と `depth` に訪問列を追加し、`cnt` で訪問位置を進め、`id` に各頂点の初出位置を記録する。 | `O(n)` |

頂点番号は 0 始まり。距離は `depthq(u) + depthq(v) - 2 * depthq(query(u, v))` で求められる。使用メモリは `O(n log(n + 1))`。重み付き版も同じ型名・関数名を使うため、同じ翻訳単位では片方を選ぶ。

実装は [LCA.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/LCA.cpp) を参照。使用例は [LCA_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/LCA_yosupo-judge.test.cpp)。
