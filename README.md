# CompetitiveProgramming
 [![Actions Status](https://github.com/null0124/CompetitiveProgramming/workflows/verify/badge.svg)](https://github.com/null0124/CompetitiveProgramming/actions)  
 [![GitHub Pages](https://img.shields.io/static/v1?label=GitHub+Pages&message=+&color=brightgreen&logo=github)](https://null0124.github.io/CompetitiveProgramming/)  
[![null0124](https://img.shields.io/endpoint?url=https%3A%2F%2Fatcoder-badges.now.sh%2Fapi%2Fatcoder%2Fjson%2Fnull0124)](https://atcoder.jp/users/null0124)  
[![null0124](https://img.shields.io/endpoint?url=https%3A%2F%2Fatcoder-badges.now.sh%2Fapi%2Fcodeforces%2Fjson%2Fnull0124)](https://codeforces.com/profile/null0124)  

C++ の競技プログラミング用ライブラリです。各ページに関数の使い方、引数、戻り値、計算量、使用上の前提をまとめています。

## 使い方

`kyopro/library/template/template.cpp` を先にインクルードし、その後に使いたいソースをインクルードします。スニペットによっては他のライブラリにも依存します。例えば LCA では、先にグラフと Sparse Table を読み込みます。以下はリポジトリのルートに置いた `main.cpp` から BIT を使う例です。

```cpp
#include "kyopro/library/template/template.cpp"
#include "kyopro/library/datastructure/BIT.cpp"

int main() {
    BIT<long long> bit(4);
    bit.add(0, 3);
    bit.add(2, 5);
    cout << bit.sum(0, 3) << '\n';  // 8
}
```

環境は C++17 以降を想定しています。各スニペットの前提は下の一覧から確認できます。組み合わせ方の例は [検証コード](kyopro/test) を参照してください。

## ライブラリ一覧

| 分野 | 説明ページ |
| --- | --- |
| テンプレート・アルゴリズム | [共通テンプレート](kyopro/docs/template.md)、[最長増加部分列](kyopro/docs/LIS_dp.md)、[Mo 法](kyopro/docs/mo.md)、[ダブリング](kyopro/docs/doubling.md) |
| データ構造 | [BIT](kyopro/docs/BIT.md)、[累積和](kyopro/docs/cumulative-sum.md)、[セグメント木](kyopro/docs/segtree.md)、[遅延セグメント木](kyopro/docs/lazysegtree.md)、[2 次元セグメント木](kyopro/docs/segtree_2d.md)、[Sparse Table](kyopro/docs/sparsetable.md)、[Union-Find](kyopro/docs/unionfind.md)、[集合の列挙](kyopro/docs/set_enumerate.md) |
| グラフ・木 | [グラフの型](kyopro/docs/graph_template.md)、[ダイクストラ法](kyopro/docs/dijkstra.md)、[経路復元付きダイクストラ法](kyopro/docs/dijkstra_path.md)、[ワーシャルフロイド法](kyopro/docs/floydwarshall.md)、[Yen 法](kyopro/docs/kth-shortest-path_yen.md)、[強連結成分分解](kyopro/docs/scc.md)、[トポロジカルソート](kyopro/docs/topological_sort.md)、[LCA](kyopro/docs/LCA.md)、[重み付き LCA](kyopro/docs/LCA_weighted.md)、[木の直径](kyopro/docs/tree-diameter.md) |
| 数学・幾何 | [最大公約数・最小公倍数](kyopro/docs/gcd_lcm.md)、[試し割りによる素因数分解](kyopro/docs/prime_factor.md)、[二項係数](kyopro/docs/comb.md)、[剰余演算](kyopro/docs/modint.md)、[辞書順で k 番目の順列](kyopro/docs/kth_permutation.md)、[FFT・畳み込み](kyopro/docs/fastfouriertransform.md)、[2 次元ベクトル](kyopro/docs/vector2D.md) |
| 実装途中・メモ | [スプレー木](kyopro/docs/splaytree.md)、[木の DFS](kyopro/docs/eulertour.md)、[高速素因数分解](kyopro/docs/fast-prime_factor.md) |
