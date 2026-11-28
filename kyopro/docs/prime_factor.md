## 概要

正の整数を試し割りで素因数分解する。

### `prime_factor(a)`

- `a` は正の `long long`。2 から順に割れるだけ割り、最後まで残った整数が 1 より大きければその素因数も記録する。
- 戻り値は `map<long long, int>`。キーが素因数、値が指数。例えば `prime_factor(12)` は `{{2, 2}, {3, 1}}`。`a = 1` では空のマップ。
- 試し割りは最悪 `O(√a)` 回。異なる素因数が `s` 個、重複込みで `t` 個あると、マップの更新に `O(t log(s + 1))`、出力に `O(s)` のメモリを使う。
- ループ条件で `x * x` を計算するため、その積が `long long` に収まる範囲で使う。

実装は [prime_factor.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/math/prime_factor.cpp) を参照。
