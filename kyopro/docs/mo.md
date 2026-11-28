## 概要

Mo 法で、更新のない長さ `n > 0` の列に対する `q` 個の区間クエリをまとめて処理する。現在の区間を 1 要素ずつ伸縮し、元のクエリ順に結果を保存する。区間は 0 始まりの半開区間 `[l, r)`。

| API | 動作 |
| --- | --- |
| `mo<AddLeft, DelLeft, Rem, AddRight, DelRight, T> m(n, q)` | クエリと結果の格納先を確保し、現在区間を `[0, 0)`、状態 `ret` を `T(0)` にする。`AddRight` と `DelRight` は省略時に左と同じ型、`T` は `int`。 |
| `m.insert(l, r)` | 0 始まりの半開区間を 1 件登録する。合計 `q` 件登録する。 |
| `m.read(oneindexed)` | 標準入力から `q` 区間を読む。真なら 1 始まりの閉区間の左端から 1 を引く。偽なら 0 始まりの半開区間として読む。 |
| `m.build()` | 左端のブロック番号と右端でクエリをソートする。 |
| `m.run(add_left, add_right, del_left, del_right, rem)` | 区間の両端を動かし、各クエリを処理する。 |
| `m.run(add, del, rem)` | 左右で共通の追加・削除関数を使う。 |
| `m.allrun(oneindexed, add_left, add_right, del_left, del_right, rem)` | `read → build → run` をまとめて行う。 |
| `m.allrun(oneindexed, add, del, rem)` | 左右共通版は余分な引数を渡す実装になっており、呼び出すとコンパイルできない。`read`、`build`、`run(add, del, rem)` を順に呼ぶ。 |
| `m[i]` | 元の登録順で `i` 番目の答えを返す。 |

追加・削除関数には要素の添字と更新可能な状態 `ret` が渡される。`rem(id, ans, ret)` はクエリ `id` の答えを `ans[id]` に記録する。ブロック幅 `B = floor(√n)` とすると、ソートは `O(q log(q + 1))`、端点の移動回数は `O(qB + n²/B)`。追加・削除のコストと、各クエリにつき 1 回の `rem` のコストが掛かる。コンテナのメモリは `O(q)`。

実装は [mo.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/others/mo.cpp) を参照。使用例は [mo_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/mo_yosupo-judge.test.cpp)。
