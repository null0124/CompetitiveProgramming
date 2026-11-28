## 概要

素数 `M` を法とする二項係数を、階乗と階乗の逆元を使って計算する。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `comb c(siz, M)` | 階乗、整数の逆元、階乗の逆元を前計算する。`M` は素数で、`1 ≤ siz ≤ M` とする。 | `O(siz)` |
| `c.query(n, r)` | `0 ≤ r ≤ n < siz` に対して `n` 個から `r` 個を選ぶ組合せの数を `M` で割った余りを `long long` で返す。`n < 0`、`r < 0`、`n < r` なら 0。 | `O(1)` |

前計算のループは `i < siz` までなので、必要な最大の `n` より 1 大きい `siz` を指定する。使用メモリは `O(siz)`。

実装は [Comb.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/math/Comb.cpp) を参照。
