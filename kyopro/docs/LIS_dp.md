## 概要

整数列の最長増加部分列の長さを二分探索付き DP で求める。

### `lis(n, a, st)`

- `a` は `vector<int>`。`0 ≤ n ≤ a.size()` とし、先頭 `n` 要素を対象にする。各要素は番兵 `INF` 未満とする。
- `st = true` で狭義単調増加、`st = false` で広義単調増加（同じ値を続けて選んでもよい）。
- 戻り値は長さを表す `int`。例えば `{1, 2, 2, 3}` の結果は狭義なら 3、広義なら 4。`n = 0` なら 0。
- 時間 `O(n log(n + 1))`、追加メモリ `O(n)`。

実装は [LIS_dp.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/algorithm/LIS_dp.cpp) を参照。使用例は [LIS_dp_aoj.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/LIS_dp_aoj.test.cpp)。
