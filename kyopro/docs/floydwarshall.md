## 概要

ワーシャルフロイド法で全頂点対の最短距離を求める。

### `WarshallFloyd(n, d)`

- `n` は頂点数。`d` は少なくとも `n × n` の `vector<vector<long long>>` で、結果はこの行列に上書きされる。
- 対角成分を 0、それ以外を到達不能を表す十分大きな値で初期化し、各辺のコストで対応する成分の最小値を取る。
- 更新式は `d[j][k] = min(d[j][k], d[j][i] + d[i][k])`。時間 `O(n³)`、行列を除いた追加メモリ `O(1)`。
- 足し算のオーバーフローを避ける。到達不能値の加算にも分岐がないため、到達不能な組と負辺が両方ある場合、そのままでは到達不能値が変化し得る。到達不能値の加算を飛ばすか、検証コードのように十分な余裕を取ったしきい値で到達不能を判定する。
- 負閉路の判定は呼び出し側で行う。計算後に `d[i][i] < 0` となる頂点があれば負閉路がある。

実装は [floydwarshall.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/graph/floydwarshall.cpp) を参照。使用例は [floydwarshall_aoj.test.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/test/floydwarshall_aoj.test.cpp)。
