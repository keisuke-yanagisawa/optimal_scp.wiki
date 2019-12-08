最終的にははてなブログに持っていく予定。

## 初めに
今回は<img src="https://latex.codecogs.com/gif.latex?I^2" />（1つだけの集合に被覆される点。2つ以上の集合に被覆されてはいけない）は実装の対象外としている。そのため、<img src="https://latex.codecogs.com/gif.latex?I=I^1" />である。

## 記法や追記
### Primal problem
<img src="https://latex.codecogs.com/gif.latex?J=\{1,...,n\}" />：集合の集合

<img src="https://latex.codecogs.com/gif.latex?I^1=\{1,...,m1\}" />：1つ以上の集合に被覆される点

<img src="https://latex.codecogs.com/gif.latex?I_j=\{i\in&I:j\in&J_i\}" />：集合 j に関係する点の集合

<img src="https://latex.codecogs.com/gif.latex?J_i" />：点 i に関係する集合の集合

<img src="https://latex.codecogs.com/gif.latex?c_j" />：集合 j のコスト

<img src="https://latex.codecogs.com/gif.latex?x_j" />：集合 j を選択したか否か（選択したら1になる）



### Dual problem

<img src="https://latex.codecogs.com/gif.latex?\Delta_i(u)=\min_{j\in&J_i}\left(c_j-\sum_{i\in&I_j}u_i\right)" />：点 i にかかわるすべての j についての制約を守りつつ増やすことのできる最大量。uの状況によって変化するのでuの関数。

<img src="https://latex.codecogs.com/gif.latex?I(u)=\{i\in&I:\Delta_i(u)>0\}" />：<img src="https://latex.codecogs.com/gif.latex?u_i" />を増やすことのできる点の集合。uの状況によって変化するのでuの関数。

<img src="https://latex.codecogs.com/gif.latex?J^a=\left\{j\in&J:\sum_{i\in&I\j}u_i=c_j\right\}" />：active constraintsの集合（これもuの関数な気がするんだけどなー）

<img src="https://latex.codecogs.com/gif.latex?J^i=\left\{j\in&J:\sum_{i\in&I\j}u_i<c_j\right\}" />：inactive constraintsの集合（これもuの関数な気がするんだけどなー）

## アルゴリズム
### 大まかな流れ
- Dual problemについて、以下の操作を行う
  - **Step 1** | costの昇順にJを並べる
  - **Step 2** | 省略（<img src="https://latex.codecogs.com/gif.latex?I^2" />が存在する場合にのみ必要）
  - **Step 3** | Greedyに<img src="https://latex.codecogs.com/gif.latex?u_i" />を増やしていく
  - **Step 4** | 3-optによるパラメータ改善
- Primal problemについて、以下の操作を行う
- Branching Algorithmによって、下界と上界を近づける

### Step 3: Greedy
貪欲アルゴリズムは以下のように実行できる。
```
while I(u) is not empty:
  possible_I = I(u)
  target = an point i in possible_I, which size(J[i]) is the smallest. If there are ties, break them to maximize delta(u)[i]
  u[i] += delta(u)[i]
```

このアルゴリズムによって、dual problemの制約内で簡単にわかる、それなりな解が得られる。

### Step 4: 3-opt

3-optを行う場合、3つのiを選択するのだが、以下3つの条件がuの改善の必要十分条件である。

1. <img src="https://latex.codecogs.com/gif.latex?u_{i_1}>0" />：i1のuを減少させる余裕がある
2. <img src="https://latex.codecogs.com/gif.latex?\left(J_{i_2}\cup&J_{i_3}\right)\cap&J^a\subseteq&J_{i_1}" />
3. <img src="https://latex.codecogs.com/gif.latex?J_{i_2}\cap&J_{i_3}\cap&J^a=\emptyset" />

以上のような3つ組 i1, i2, i3 を発見したら、以下のように更新を行う。

<img src="https://latex.codecogs.com/gif.latex?a_{ij}=\left\{\begin{array}{ll}1,&i\in{I_j}\\0,&\mathrm{otherwise}\end{array}\right." /><br>
<img src="https://latex.codecogs.com/gif.latex?b=u_{i_1}" /><br>
<img src="https://latex.codecogs.com/gif.latex?J^{i*}=\left\{\rightj\in{J_i}:a_{i_2j}+a_{i_3j}-a_{i_1j}>0\}" /><br>
<img src="https://latex.codecogs.com/gif.latex?\Delta=\min\left\{\min_{j\in{J^{i*}}}\left[\frac{c_j-\Sigma_{i\in{I_j}}u_i}{a_{i_2j}+a_{i_3j}-a_{i_1j}}\right],b\right\}" /><br>


