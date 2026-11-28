## 概要

有向グラフを強連結成分に分解する。元グラフの DFS 終了順を使い、辺を逆向きにしたグラフを探索する（Kosaraju 法）。

| API | 動作 |
| --- | --- |
| `stronglyconnectedcomponents<T> scc(n, g)` | `n` 頂点の有向グラフ `g` をコピーし、逆向きグラフ `gg` を構築する。 |
| `scc.dfs(now, st, visited)` | 内部用。未訪問の隣接頂点を再帰的に探索し、終了時に頂点をスタック `st` に積む。 |
| `scc.build()` | 成分番号・成分サイズ・成分内の頂点リストと 2 種類のグラフを構築する。インスタンスごとに一度呼ぶ。 |
| `scc[v]` | 頂点 `v` の成分番号を返す。 |
| `scc.size()` / `scc.size(i)` | 成分数、または成分番号 `i` に属する頂点数を返す。 |

`vert[i]` は成分 `i` の頂点列。`sg` は成分内の辺を元の頂点番号で保持する。`cg` は成分間の辺を成分番号で保持し、辺の重複を残す。`cg` の内部頂点数は元グラフと同じ `n` なので、有効な成分番号の範囲には `size()` を使う。

頂点数を `n`、辺数を `m` とすると、構築前の準備は `O(n + m)`、取得は `O(1)`、全体のメモリは `O(n + m)`。逆向き探索はスタックに積んだ時点で訪問済みにしないため、同じ頂点の隣接リストを繰り返し走査し得る。逆向きグラフの最大出次数を `Δ` とすると、`build` の時間の上界は `O(n + m(1 + Δ))`。

実装は [scc.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/scc.cpp) を参照。使用例は [scc_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/scc_yosupo-judge.test.cpp)。
