## 概要

コンパイル時に指定した法 `mod` で剰余演算を行う。`val` は `[0, mod)` の代表値。法は正とし、加減算の中間値が `int` に収まる範囲を使う。例えば `1 ≤ mod ≤ 2^30` なら加減算の中間値が収まる。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `modint<mod>()` / `modint<mod>(x)` | 0、または `long long` の `x` を法で正規化した値を作る。 | `O(1)` |
| `a = b` | 代表値をコピーし、`a` への参照を返す。 | `O(1)` |
| `a += b` / `a -= b` / `a *= b` | `a` を更新し、`a` への参照を返す。 | `O(1)` |
| `a + b` / `a - b` / `a * b` | それぞれ加減乗算の結果を新しい値として返す。 | `O(1)` |
| `a /= b` / `a / b` | 拡張ユークリッドの互除法で `b` の逆元を求めて掛ける。`gcd(b.val, mod) == 1` が必要。`/=` は `a` を更新して参照を返す。 | `O(log(mod + 1))` |
| `++a` / `--a` | 1 増減して正規化し、更新後の値をコピーで返す。 | `O(1)` |
| `a == b` / `a != b` / `a < b` / `a > b` | 代表値を比較する。 | `O(1)` |
| `a.pow(n)` | `n ≥ 0` の累乗を二分累乗法で返す。`n = 0` では `modint(1)`。 | `O(log(n + 1))` |
| `modint<mod>::getmod()` | 法 `mod` を返す。 | `O(1)` |

割り算は逆元の存在を検査しない。`val` へ直接代入する場合は正規化済みの値を入れる。テンプレートと併用すると `ModInt` は `1,000,000,007`、`Modint` は `998,244,353` を法とする。

実装は [modint.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/others/modint.cpp) を参照。使用例は [lazysegtree_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/lazysegtree_yosupo-judge.test.cpp)。
