## 概要

`1, 2, ..., n` の順列を辞書順に並べたとき、0 始まりで `k` 番目の順列を求める。

### `kth_permutation<T>(n, k)`

- `n ≥ 0`。`0 ≤ k < n!` とし、`T` は `n` と `k` を表現できる整数型。既定の `T` は `int` で、通常は引数 `k` から型を推論する。
- 順位を階乗進法で表し、未使用の要素から該当する位置の要素を選ぶ。戻り値は長さ `n` の `vector<T>`。
- 例えば `kth_permutation(3, 0)` は `{1, 2, 3}`、`kth_permutation(3, 4)` は `{3, 1, 2}`。`n = 0, k = 0` なら空の配列。
- `vector::erase` が残りの要素を詰めるため時間は最悪 `O(n²)`、使用メモリは `O(n)`。

既存メモの参照先は [Codeforces の提出](https://codeforces.com/contest/1443/submission/97544334)。

実装は [kth_permutation.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/math/kth_permutation.cpp) を参照。
