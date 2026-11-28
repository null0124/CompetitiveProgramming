## 概要

更新対象となる点を事前登録する 2 次元セグメント木。`x` は `0` から `n - 1` までの添字。`y` は整数座標のまま渡せる。集約には和などの可換・結合的な二項演算 `f` と、その単位元 `e` を使う。`segtree` に依存する。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `segtree2D<T, F>(n, e, f)` / `get_segtree2D(n, e, f)` | `x` 方向の木と、各ノードの座標登録先を用意する。 | `O(n)` |
| `seg.preset(x, y)` | 後で更新する点 `(x, y)` を登録する。 | 償却 `O(log(n + 1))` |
| `seg.build()` | 登録済みの `y` をノードごとにソート・重複除去し、内部のセグメント木を単位元で構築する。 | `O(n + P log(n + 1) log(P + 1))` |
| `seg.update(x, y, a)` | 事前登録済みの点の値を `f(現在値, a)` に更新する。和を選んだ場合は一点加算。 | `O(log(n + 1) log(P + 2))` |
| `seg.query(lx, rx, ly, ry)` | 長方形 `[lx, rx) × [ly, ry)` に入る点を集約する。`y` の境界は登録されていなくてもよい。 | `O(log(n + 1) log(P + 2))` |

`P` は `preset` の呼び出し回数。登録を済ませてから `build` を一度呼び、更新と取得を行う。演算と値のコピーが定数時間なら上表の計算量で、使用メモリは `O(n + P log(n + 1))`。

実装と使用例は [segtree_2D.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/datastructure/segtree_2D.cpp)、[segtree_2D_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/segtree_2D_yosupo-judge.test.cpp) を参照。
