## 概要

一点代入と区間の集約を行うセグメント木。集約には結合律を満たす二項演算 `f` と単位元 `e` を渡す。添字は 0 始まりで、区間は半開区間。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `segtree<T, F>(n, e, f)` / `get_segtree(n, e, f)` | 要素数 `n` の木を単位元で初期化する。後者は型を引数から推論する。 | `O(n)` |
| `seg.set(i, x)` | 初期化時に葉 `i` に `x` を書く。内部ノードの更新は `build()` で行う。 | `O(1)` |
| `seg.build()` | 葉の値を使って内部ノードを構築する。 | `O(n)` |
| `seg[i]` | 葉 `i` の値を返す。 | `O(1)` |
| `seg.update(i, x)` | 要素 `i` に `x` を代入し、祖先の集約値を更新する。 | `O(log n)` |
| `seg.query(l, r)` | `[l, r)` を要素の順番どおりに集約して返す。空区間なら `e` を返す。 | `O(log n)` |
| `seg.find_left(l, r, check, x, revf)` | `[l, r)` を左から探索して条件を最初に満たす添字を返す。見つからなければ `-1`。 | `O(log n)` |
| `seg.find_right(l, r, check, x, revf)` | 同じ探索を右から行う。 | `O(log n)` |
| `seg.find(start, end, l, r, k, check, checknum, b, revf)` | 上記 2 関数の再帰処理。探索範囲 `[start, end)` に対して、ノード `k` の区間 `[l, r)` を `b` が真なら左優先で探索する。 | `O(log n)` |

集約値 `s` の区間を見たとき、`check(s, x)` でその区間内に答えがあるかを判定する。答えがなければ区間全体を飛ばし、`x = revf(x, s)` とする。例えば非負の出現回数を保持する木で、左から `k` 番目（1 始まり）を探すには `check(s, x) = (s >= x)`、`revf(x, s) = x - s`、初期値 `x = k` とする。

計算量は `f`、`check`、`revf` および値のコピーが定数時間の場合。使用メモリは `O(n)`。

実装と使用例は [segtree.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/datastructure/segtree.cpp)、[binary_search_on_segtree_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/binary_search_on_segtree_yosupo-judge.test.cpp) を参照。
