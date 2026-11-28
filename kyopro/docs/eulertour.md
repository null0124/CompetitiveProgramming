## 概要

木を根から DFS し、各頂点の深さと真の子孫数を求めるスニペット。走査順は保存しない。

| API | ソース上の役割 |
| --- | --- |
| `eulertour<T>(g, n, root)` | `n` 頂点の木 `g` を `root` から探索する。`depth[v]` は根から頂点 `v` までの辺数、`child[v]` は自身を除いた部分木の頂点数。 |
| `dfs(g, now, bef, cnt)` | 非公開の再帰処理。`bef` は親、`cnt` は現在の深さ。親を除く隣接頂点を訪れ、子孫数を積み上げる。 |

現在の `dfs` は隣接リストの要素を頂点番号として扱う。`graph_template.cpp` の `graph<T>` は `edge<T>` を返すため、そのまま組み合わせるとインスタンス化できない。辺の終点 `aa.to` を使う形が想定される。各辺を一度ずつ往復する走査の計算量は時間・メモリともに `O(n)`。

実装は [eulertour.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/eulertour.cpp) を参照。
