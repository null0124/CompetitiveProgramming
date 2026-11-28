## 概要

各スニペットが共通で使う標準ヘッダー、型エイリアス、定数、補助関数をまとめた競技プログラミング用テンプレート。`kyopro/test/` の例では、最初にこのファイルをインクルードしている。`ll` は `long long`、`ull` は `unsigned long long`。

### 補助関数

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `scans(str)` | `string&` を空にして、標準入力から空白または改行までの文字を追加する。冒頭の改行は 1 文字だけ読み飛ばす。 | `O(読み込む長さ)` |
| `scanc(c)` | 標準入力の先頭にある改行を読み飛ばして、次の 1 文字を `char&` に格納する。空白は文字として読む。 | `O(読み飛ばす改行数 + 1)` |
| `acot(x)` | `π/2 - atan(x)` をラジアンの `double` で返す。 | `O(1)` |
| `LSB(n)` | 正の `long long` の最下位の 1 ビットが表す値を返す。`n = 0` なら 0。 | `O(1)` |
| `chmin(a, b)` / `chmax(a, b)` | 必要に応じて `a` を小さい方・大きい方の値で更新し、更新後の値を返す。 | 比較とコピーが定数時間なら `O(1)` |

`scans` と `scanc` は `scanf` の戻り値を確認しないため、必要な文字と区切りが入力に含まれる場合に使う。

### 主なマクロと定数

- `rep(i, n)` は `i = 0, …, n - 1`、`repeat(i, n, m)` は `i = n, …, m - 1` のループ。`all(x)` は `x.begin(), x.end()` に展開される。
- `printynl`、`printyn`、`printYN` は真偽値をそれぞれ `yes/no`、`Yes/No`、`YES/NO` で出力する。`printim` は `possible/imposible` と出力する。
- `printdb`、`printLdb` は小数点以下 50 桁、`printdbd` は 16 桁で出力する。`prints(s)` は文字列と改行を出力する。
- `deg_to_rad`、`rad_to_deg` は角度の単位を変換する。`manhattan_dist(a, b, c, d)` は `(a, b)` と `(c, d)` のマンハッタン距離を返す。`Please AC;` は `return 0;` に展開される。
- `INF`、`MINF`、`LINF` は有限の番兵値。`MOD` と `mod` はそれぞれ `1,000,000,007` と `998,244,353`。`eps` は `1e-6`、`PI` は円周率の `long double` 値。

実装は [template.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/template/template.cpp) を参照。使用例は [template_yosupo-judge.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/template_yosupo-judge.test.cpp)。
