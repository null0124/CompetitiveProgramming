## 概要

更新のない整数列に対して、非空の半開区間 `[l, r)` における最小値の**添字**を取得する。最小値が複数あれば最も右の添字を返す。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `sparsetable<int> st(a, n)` | `vector<int> a` をコピーし、先頭 `n` 要素分の表を用意する。 | `O(a.size() + n log(n + 1))` |
| `st.init(a, n)` | 対象の配列と表を初期化し直す。 | `O(a.size() + n log(n + 1))` |
| `st.build()` | 長さが 2 のべき乗の各区間について、最小値の添字を前計算する。 | `O(n log(n + 1))` |
| `st.query(l, r)` | `0 ≤ l < r ≤ n` について最小値の添字を返す。値が必要なら `a[st.query(l, r)]`。 | `O(1)` |

`0 ≤ n ≤ a.size()` とし、`query` の前に `build` を呼ぶ。使用メモリは `O(a.size() + n log(n + 1))`。配列を `vector<int>` で保持する実装なので、`T` は `int` を使う。`initializer_list<T>` を取るオーバーロードは `init[i]` を使うため、インスタンス化するとコンパイルできない。

実装と使用例は [sparsetable.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/datastructure/sparsetable.cpp)、[sparsetable_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/sparsetable_yosupo-judge.test.cpp) を参照。
