最終的にははてなブログに持っていく予定。

### Notations of Primal problem
<img src="https://latex.codecogs.com/gif.latex?J=\{1,...,n\}" />：集合の集合<br>
<img src="https://latex.codecogs.com/gif.latex?I^1=\{1,...,m1\}" />：1つ以上の集合に被覆される点<br>
<img src="https://latex.codecogs.com/gif.latex?I_j=\{i\in&I:j\in&J_i\}" />：集合jに関係する点の集合<br>
<img src="https://latex.codecogs.com/gif.latex?J_i" />：点iに関係する集合の集合<br>
<img src="https://latex.codecogs.com/gif.latex?c_j" />：集合jのコスト<br>
<img src="https://latex.codecogs.com/gif.latex?x_j" />：集合jを選択したか否か（選択したら1になる）<br>

不要だったので<img src="https://latex.codecogs.com/gif.latex?I^2" />（1つだけの集合に被覆される点。2つ以上の集合被覆されてはいけない）は実装していない。

### Notations of Dual problem


### 大まかなアルゴリズムの流れ
- Dual problemについて、以下の操作を行う
  - **Step 1** | costの昇順にJを並べる
  - **Step 2** | 省略（<img src="https://latex.codecogs.com/gif.latex?I^2" />が存在する場合にのみ必要）
  - **Step 3** | Greedyに<img src="https://latex.codecogs.com/gif.latex?u_i" />を増やしていく
  - **Step 4** | 3-optによるパラメータ改善
- Primal problemについて、以下の操作を行う
- Branching Algorithmによって、下界と上界を近づける