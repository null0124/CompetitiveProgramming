## 概要

2 のべき乗サイズの離散フーリエ変換と、FFT による畳み込み。`T` は内部計算に使う浮動小数点型で、既定値は `double`。

| API | 動作 | 時間計算量 |
| --- | --- | --- |
| `fft.dft(a, inv = 1)` | `vector<complex<T>>` をその場で変換する。長さは正の 2 のべき乗。`inv = 1` なら指数の符号が正、`inv = -1` なら負。逆変換には別途、各項を長さで割る。 | `O(N log(N + 1))` |
| `fft.convolve(a, b)` | 畳み込みを `vector<T>` で返す。入力長の和以上となる最小の 2 のべき乗 `N` まで零埋めする。入力がともに非空なら先頭 `a.size() + b.size() - 1` 項が畳み込み係数。 | `O(N log(N + 1))` |
| `fft.convolve2(a, b, p)` | 非負整数の係数を 15 ビットで分割し、畳み込みを正の `p` で割った余りを長さ `N` の `vector<long long>` で返す。 | `O(N log(N + 1))` |

いずれも追加メモリは `O(N)`。浮動小数点誤差があり、`convolve2` は各中間係数を正しく丸められ、丸めとシフト・加算の結果が `long long` の範囲に収まることが前提。

実装は [fastfouriertransform.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/math/fastfouriertransform.cpp) を参照。使用例は [fastfouriertransform_atcoder.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/fastfouriertransform_atcoder.test.cpp)。
