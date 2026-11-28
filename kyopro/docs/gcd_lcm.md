## 概要

非負の `long long` の最大公約数と最小公倍数を求める。

| API | 動作 |
| --- | --- |
| `gcd(a, b)` | ユークリッドの互除法で最大公約数を返す。`b = 0` のときは `a` を返すため、`gcd(0, 0)` は 0。 |
| `lcm(a, b)` | `a / gcd(a, b) * b` を返す。片方だけが 0 なら 0。両方が 0 の場合は 0 除算になるため渡さない。 |

両引数が正のとき、時間と再帰スタックは `O(log(min(a, b) + 1))`。片方が 0 なら定数時間。`lcm` では最小公倍数が `long long` の範囲に収まる入力を使う。

実装は [gcd_lcm.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/math/gcd_lcm.cpp) を参照。使用例は [lcm_aoj.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/lcm_aoj.test.cpp)。
