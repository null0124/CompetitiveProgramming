## 概要

Yen 法で、始点から終点への単純路を短いものから最大 `k` 本求める。辺の削除を両方向に行い、経路を頂点列で区別するため、並行辺のない非負重みの無向グラフを使う。

### `ksp(g, n, start, goal, k, path, ans, Inf)`

- `g` はグラフ、`n` は頂点数、`start` と `goal` は始点・終点、`k ≥ 1` は求める本数。
- `path` は経路、`ans` は距離の出力先。新しい計算では空のコンテナを渡す。両方とも長さ `k` にリサイズされる。
- 有効な `ans[i]` には `i + 1` 番目の経路の距離が入り、対応する `path[i]` に頂点列が入る。途中で候補が尽きた場合の残りの距離は `-1`。初回から到達不能の場合は `ans[0] == Inf`。距離を見てから経路を使う。
- `Inf` には有限な経路のコストより大きい値を指定する。`T` は不足時の `-1` を表現できる型とする。

### `dijkstra(gh, path, v, g, n, Inf, deleted, r)`

内部で使うダイクストラ法。`gh` の `v` から各頂点への距離を返し、終点 `g` への経路を `path` に入れる。`deleted[u][w]` が真の辺 `u → w` と、`r` に含まれる頂点を行き先とする辺は除外する。単独で使う場合は `path` を空にしてから渡す。到達判定には戻り値の `dist[g]` を使う。内部の優先度付きキューは古い候補を取り出したときにも隣接辺を走査する。隣接リストの辺数を `m`、最大出次数を `Δ` とすると、空の `path` から始める 1 回の時間の上界は `O(n + m(1 + Δ) log(n + m + 1))`。

`ksp` は最初に 1 回、その後は確定した経路の分岐候補ごとにダイクストラ法を呼ぶ。呼び出し回数は最大 `1 + (k - 1)(n - 1)`。この他に候補経路のコピーや優先度付きキューでの比較があり、辺の除外には `O(n²)` の行列を使う。

実装は [kth-shortest-path_yen.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/kth-shortest-path_yen.cpp) を参照。使用例は [kth-shortest-path_yen_yukicoder.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/kth-shortest-path_yen_yukicoder.test.cpp)。
