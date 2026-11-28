## 概要

半開区間 `[l, r)` の一括更新と集約を扱う遅延セグメント木。添字は 0 始まり。`T` は集約値、`U` は更新操作の型。

### 構築時に渡す引数

| 引数 | 役割 | 区間加算・区間和の場合 |
| --- | --- | --- |
| `n` | 要素数。 | 配列長 |
| `se` | 集約の単位元。 | `0LL` |
| `f(a, b)` | 連続する 2 区間の集約値を結合する。 | `a + b` |
| `le` | 何もしない更新。 | `0LL` |
| `f2(old, next)` | `old` の後に `next` を適用する更新を返す。 | `old + next` |
| `f3(value, op)` | 区間長を反映した更新 `op` を集約値に適用する。 | `value + op` |
| `f4(op, len)` | 1 要素当たりの操作を長さ `len` の集約値向けに変換する。 | `op * len` |

`f` は結合律を満たす必要がある。`f2`、`f3`、`f4` は、更新を子区間へ分けてから集約しても結果が一致するように定義する。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `lazysegtree(n, se, f, le, f2, f3, f4)` / `get_lazy_segtree(...)` | 上記の設定で木を作る。 | `O(n)` |
| `seg.set(i, x)` | 初期値を葉に書く。 | `O(1)` |
| `seg.build()` | 葉から集約値と各ノードの区間長を構築する。 | `O(n)` |
| `seg.update(l, r, op)` | `[l, r)` の全要素に `op` を適用する。 | `O(log n)` |
| `seg.query(l, r)` | `[l, r)` の集約値を返す。 | `O(log n)` |
| `seg.find_left(l, r, check, x, revf)` | `[l, r)` を左から走査して最初に条件を満たす添字を返す。 | `O(log n)` |
| `seg.find_right(l, r, check, x, revf)` | `[l, r)` を右から走査して最初に条件を満たす添字を返す。 | `O(log n)` |
| `seg[i]` | `query(i, i + 1)` で要素を取得する。 | `O(log n)` |
| `seg.update(i, x)` | 葉 `i` への一点代入。遅延更新を考慮せず集約値を作り直すため、木に遅延更新が残り得る場合は使えない。 | `O(log n)` |
| `seg.merge(k)` / `seg.eval(k)` | 内部処理。前者は遅延更新込みのノード値を返し、後者は内部ノードの更新を子へ伝える。 | `O(1)` |
| `seg.topdown(k)` / `seg.bottomup(k)` | 内部処理。前者は葉への経路で伝播し、後者は子の集約値から祖先を再計算する。 | `O(log n)` |

`set` の後に `build` を呼び、区間更新と区間取得には `0 ≤ l < r ≤ n` を渡す。演算と値のコピーが定数時間なら上表の計算量で、使用メモリは `O(n)`。

### セグメント木上の二分探索

`0 ≤ l ≤ r ≤ n` を指定する。空区間や条件を満たす添字がない場合は `-1` を返す。探索には遅延更新を反映した集約値を使う。

区間の集約値を `s` とすると、`check(s, x)` は現在の探索状態 `x` からその区間を走査したとき、区間内に答えがある場合に真を返す。偽なら区間全体を飛ばし、`x = revf(x, s)` で探索状態を更新する。この判定で区間単位の枝刈りができ、各演算が定数時間なら、探索も `O(log n)`。

例えば非負の値を持つ区間和で、左端からの累積和が初めて `k > 0` 以上になる添字を求めるには、`check(s, x) = (s >= x)`、`revf(x, s) = x - s`、初期値 `x = k` とする。右端から累積するときは同じ引数で `find_right` を使う。

実装と使用例は [lazysegtree.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/datastructure/lazysegtree.cpp)、[lazysegtree_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/lazysegtree_yosupo-judge.test.cpp) を参照。
