## torch.einsum
`torch.einsum`は、PyTorchで**多次元テンソルの「インデックス記法による演算（Einstein summation）」**を行うための関数です。

### どんな処理？

- **行列積や内積、転置、和など、複雑なテンソル演算を簡単な文字列で記述できる**関数です。
- NumPyの`einsum`と同じ記法です。
- 「どの次元をどのように計算するか」を**文字列で指定**します。

### 主な使い方

#### 1. 内積（ドット積）

```python
a = torch.randn(3)
b = torch.randn(3)
result = torch.einsum('i,i->', a, b)  # スカラー（内積）
```

#### 2. 行列積

```python
A = torch.randn(2, 3)
B = torch.randn(3, 4)
result = torch.einsum('ik,kj->ij', A, B)  # 通常の行列積
```

#### 3. バッチごとの内積

```python
A = torch.randn(5, 3, 4)
B = torch.randn(5, 4, 6)
result = torch.einsum('bij,bjk->bik', A, B)  # バッチごとの行列積
```

#### 4. 和の計算

```python
A = torch.randn(2, 3, 4)
result = torch.einsum('ijk->', A)  # テンソル全体の和
```


### 例：質問のコード

```python
torch.einsum('bnw,bnw->bn', [q, k])
```
- `b, n, w` という3次元のテンソル同士の各要素を掛けて、`w`方向に和を取る（内積）。


### まとめ

- `torch.einsum`は、**複雑なテンソル演算を柔軟に一行で記述できる便利な関数**です。
- インデックス記法（'ij,jk->ik'など）で演算内容を指定します。
- 内積、行列積、バッチ演算、和、転置、アインシュタイン和など、幅広く使われます。

---

## `eval()`モード / `train()`モード

### 1. 挙動が変わる層

#### a. BatchNorm（バッチ正規化）層
- **trainモード**:  
  - 入力ミニバッチの平均・分散を使って正規化し、その値でrunning mean/varを更新します。
- **evalモード**:  
  - 学習中に蓄積したrunning mean/varを使って正規化します（バッチ内の統計量は使いません）。
- →**推論時はevalモードにしないと、出力が不安定になります。**


#### b. Dropout層
- **trainモード**:  
  - 指定した確率でニューロンをランダムに無効化（0に）します。
- **evalモード**:  
  - Dropoutを行わず、全てのニューロンをそのまま使います。
- →**推論時はDropoutがオフになるので、出力が安定します。**

### 2. モデルのパラメータや勾配
- どちらのモードでも**パラメータは同じ**です。
- `eval()`や`train()`は**forwardの挙動を切り替えるだけ**で、パラメータや勾配計算（`torch.no_grad()`とは別）には直接関係ありません。


### 3. 使い分け
- **学習時**は`model.train()`にします（デフォルトでこの状態です）。
- **推論・評価時**は`model.eval()`にします。


### まとめ
- `model.train()`：BatchNormやDropoutが「訓練モード」で動作
- `model.eval()`：BatchNormやDropoutが「推論モード」で動作
- それ以外の層（Conv, Linearなど）は挙動は同じ

---


