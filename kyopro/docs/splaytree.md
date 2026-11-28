## 概要

要素の位置によるアクセスと部分木の集約を想定したスプレー木の実装途中のコード。現状では未定義のメンバー参照や型の合わない代入があり、インスタンス化して使用できる状態に至っていない。

| API | ソース上の役割 |
| --- | --- |
| `splaytree<T, F>(n, f, e)` | `n` 個のノードを持ち、集約演算 `f` と単位元 `e` を保持する。 |
| `init(v)` | 配列 `v` の各要素でノードの値を設定する。 |
| `set(idx, x)` | 指定位置へ `x` を設定するための関数。現状の本体はノードそのものに `x` を代入している。 |
| `get(ind)` | 左部分木のサイズを使って位置 `ind` のノードを探し、スプレー操作で根へ移動する想定。 |
| `node::update()` | 部分木のサイズと集約値を更新する想定。 |
| `node::state()` | 親の左の子なら 1、右の子なら -1、どちらでもなければ 0 を返す。 |
| `node::rightrotate(x)` / `node::leftrotate(x)` / `node::rotate()` | ノードの回転と親子関係の更新を担当する想定。 |
| `node::splay()` | 1 回または 2 回の回転を繰り返して対象ノードを根へ移動する想定。 |

実装は [splaytree.cpp](https://github.com/null0124/CompetitiveProgramming/blob/master/kyopro/library/datastructure/BBST/splaytree.cpp) を参照。
