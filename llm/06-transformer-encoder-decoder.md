---
title: Transformer の Encoder / Decoder ブロック
lang: ja
---

# Transformer の Encoder / Decoder ブロック

> このページは、ChatGPT との対話（2025年11月）で学んだ内容の記録です。本文のまとめと画像は、Claude（AI）が作成したものです。

[LLM 勉強ノート](index.html)の8回目。[Self-Attention と Transformer](05-self-attention-transformer.html)で扱った Q, K, V、マルチヘッド、位置エンコーディングの続きとして、それらを包む「ブロック」の残りの部品（残差接続、LayerNorm、FFN）と、Decoder に固有の仕組み（マスク、Cross-Attention、学習時と推論時の違い）を扱う。

- [Encoder ブロックの全体像](#encoder)
- [残差接続](#residual)
- [LayerNorm](#layernorm)
- [FFN](#ffn)
- [Decoder ブロックの全体像](#decoder)
- [マスク付き Self-Attention](#mask)
- [Cross-Attention](#cross-attention)
- [学習時と推論時の違い](#train-infer)
- [Encoder、Decoder、GPT の関係](#gpt)

## Encoder ブロックの全体像 {#encoder}

Self-Attention と位置エンコーディングだけでは、ネットワークとしてまだ足りないものが2つある。

- 活性化関数がどこにも出てこない。Self-Attention の出力は $$Z = AV$$（$$A$$ は softmax で作った重み、$$V = XW_V$$）で、重み $$A$$ が決まってしまえば、各トークンの出力は入力の線形変換の重み付き平均にすぎない。非線形なのは「どこを見るか」の重み $$A$$ を決める部分（Q と K の内積と softmax）だけである
- 何層も重ねて学習できる保証がない。深いネットワークは、そのままでは勾配が手前の層まで届きにくい

Encoder の1層（1ブロック）は、この2つを補う部品を Self-Attention に足したものである。役割は3つに分かれる。

| 役割 | 部品 |
|---|---|
| 各トークンが、他のトークンから情報を集める | Self-Attention |
| 集めた情報を、トークンごとに非線形に変換する | FFN（2層の全結合ネットワーク） |
| 何層重ねても学習できるようにする | 残差接続と LayerNorm |

1層は2つのサブレイヤーからなり、どちらも「変換 → 入力を足す → 正規化」の同じ形をしている。入力を $$X$$（トークン数 $$n$$ × 次元 $$d_{\text{model}}$$ の行列）とすると、

$$
\begin{aligned}
H &= \mathrm{LayerNorm}\big(X + \mathrm{SelfAttention}(X)\big) \\
Y &= \mathrm{LayerNorm}\big(H + \mathrm{FFN}(H)\big)
\end{aligned}
$$

出力 $$Y$$ は入力と同じ形（$$n \times d_{\text{model}}$$）なので、そのまま次の層の入力にできる。原論文（Vaswani ほか、2017年「Attention Is All You Need」）は、どのサブレイヤーの出力も $$\mathrm{LayerNorm}(x + \mathrm{Sublayer}(x))$$ であると書いている。基本モデルの値は次のとおり。

| 項目 | 原論文の基本モデルの値 |
|---|---|
| 層の数 N | Encoder 6層、Decoder 6層 |
| モデルの次元 d_model | 512 |
| FFN の中間の次元 d_ff | 2048（d_model の4倍） |
| FFN の活性化関数 | ReLU |

![Transformer の Encoder 1層と Decoder 1層の構成](img/06-transformer-encoder-decoder-blocks.svg)

LayerNorm を「足したあと」に置くこの並べ方は Post-LN と呼ばれる。のちに、LayerNorm をサブレイヤーの入力側に移して $$x + \mathrm{Sublayer}(\mathrm{LayerNorm}(x))$$ とする Pre-LN が使われるようになった（GPT-2 など）。このページでは原論文の Post-LN で説明する。

新しい発想が要るのは Self-Attention と位置情報の入れ方までで、残りの部品は、それまでの深層学習の道具の組み合わせである。残差接続は ResNet から、LayerNorm は BatchNorm の代わりとして、FFN は最初に学んだ多層パーセプトロンそのものとして、それぞれ持ち込まれている。

## 残差接続 {#residual}

サブレイヤーの出力に、そのサブレイヤーへの入力をそのまま足す。

$$z = x + F(x)$$

ここで $$F$$ は Self-Attention または FFN である。目的は2つある。

1つ目は、元の情報を消さないこと。Self-Attention の出力は他のトークンの重み付き平均なので、それだけに置き換えると、そのトークン自身の情報が薄まる。「猫」のベクトルが、周りの「犬」「動物」「かわいい」を混ぜたベクトルに置き換わってしまう。入力を足しておけば、「元の猫のベクトル」に「文脈から集めた情報」を加えた形になり、各層は表現を作り直すのではなく、修正分だけを学べばよくなる。FFN の側も同じで、「元の表現 ＋ 学習された修正」の形で積み重なっていく。

2つ目は、深くしても勾配が届くようにすること。$$z = x + F(x)$$ を $$x$$ で微分すると、

$$\frac{\partial z}{\partial x} = I + \frac{\partial F}{\partial x}$$

となる。単位行列 $$I$$ の項があるので、$$F$$ の側の勾配が小さくても、後ろの層から来た勾配はそのまま手前に伝わる（誤差逆伝播の仕組みは[ニューラルネットの基礎](01-neural-network-basics.html#backprop)）。

これは ResNet（He ほか、2015年）の残差接続と同じものである。AlexNet や VGG のような、畳み込みと活性化を順に重ねるだけの CNN（[CNN](02-cnn.html) の回で扱ったもの）には、入力を足す経路はない。層を飛び越す経路（ショートカット）の考え自体はそれ以前から研究されていたが、入力をそのまま足すだけの形で非常に深いネットワークを学習できることを示したのが ResNet で、Transformer はそれを受け継いだ（原論文は残差接続の出どころとして ResNet の論文を引いている）。ResNet の1ブロックと Transformer のサブレイヤーを並べると、対応が見える。

```text
ResNet の1ブロック:
x ─┬─ Conv → BN → ReLU → Conv → BN ─(+)─ ReLU
   └────────────────────────────────┘

Transformer のサブレイヤー（原論文の並べ方）:
x ─┬─ Self-Attention または FFN ─(+)─ LayerNorm
   └─────────────────────────────┘
```

受け継いだのは「変換の結果に入力を足す」「正規化で安定させる」という枠組みで、変換 $$F$$ の中身は別物である。ResNet の詳細は [ResNet](02-2-resnet.html) で扱う。

## LayerNorm {#layernorm}

### 定義

LayerNorm（Layer Normalization。Ba、Kiros、Hinton、2016年）は、1つのトークンのベクトルの中で平均と分散をとり、正規化する。トークン $$i$$ のベクトルを $$h_i = (h_{i,1}, \dots, h_{i,d})$$ とすると、

$$
\mu_i = \frac{1}{d}\sum_{k=1}^{d} h_{i,k}, \qquad
\sigma_i^2 = \frac{1}{d}\sum_{k=1}^{d} (h_{i,k} - \mu_i)^2
$$

$$
\mathrm{LayerNorm}(h_i)_k = \gamma_k \cdot \frac{h_{i,k} - \mu_i}{\sqrt{\sigma_i^2 + \varepsilon}} + \beta_k
$$

- 平均と分散は、そのトークンの $$d$$ 個の成分だけからとる。同じ文の他のトークンも、バッチの中の他の文も使わない
- 係数の $$\gamma_k$$（倍率）と $$\beta_k$$（ずらし）は学習するパラメータで、次元ごとに1つずつある。すべてのトークンで共通。初期値は $$\gamma = 1,\ \beta = 0$$
- 分母の $$\varepsilon$$ は 0 で割るのを防ぐ小さな定数

### 数値例

次元 $$d = 4$$、トークンが2つの場合（$$\gamma = 1,\ \beta = 0,\ \varepsilon = 0$$ とする）。

| トークン | 入力 h | 平均 | 分散 | 正規化後 |
|---|---|---|---|---|
| 1 | (2, 4, 6, 8) | 5 | 5 | (−1.342, −0.447, 0.447, 1.342) |
| 2 | (1, 1, 1, 5) | 2 | 3 | (−0.577, −0.577, −0.577, 1.732) |

トークン1の1つ目の成分は $$(2 - 5)/\sqrt{5} = -1.342$$。トークン1の計算にトークン2の値は出てこない。どちらも、正規化後は平均 0、分散 1 になる。

### 目的

残差接続で $$x + F(x)$$ を作ると、足すたびに値の大きさが変わる。そのまま次の層に渡すと、層ごとに値のスケールがばらばらになり、学習が不安定になる。LayerNorm は各トークンのベクトルを一定のスケールにそろえて、次の層に渡す。

### BatchNorm との違い

BatchNorm は、バッチの中の複数のサンプルにまたがって平均と分散をとる。画像が30枚のバッチなら、チャンネルごとに、30枚分の値から統計をとる。LayerNorm は、サンプルをまたがず、1つのトークンの中だけで統計をとる。

| | BatchNorm | LayerNorm |
|---|---|---|
| 平均と分散をとる範囲 | バッチ内の全サンプル（チャンネルごと） | 1つのトークンのベクトルの成分 |
| バッチの大きさへの依存 | ある。小さいバッチでは統計が不安定になる | ない。バッチが1件でも同じ計算になる |
| 学習時と推論時 | 計算が違う（推論時は、学習中にためた統計を使う） | 同じ計算 |

文章は長さがそろわないので、バッチをまたいだ統計は扱いにくい。LayerNorm は他のトークンにも他の文にも依存しないので、系列の長さやバッチの組み方に影響されない。もともと LayerNorm は、BatchNorm が適用しにくい RNN のために提案された手法である。

Encoder ブロックの中で、トークンどうしの情報を混ぜるのは Self-Attention だけである。LayerNorm も FFN も残差接続も、各トークンの中で完結する処理になっている。

### BatchNorm の γ, β と FFN の重みは役割が違う

ResNet の「BN → ReLU」と、Transformer の「LayerNorm → FFN」は、どちらも「正規化 → 学習するパラメータ → 非線形」に見える。しかし、BatchNorm の式

$$y = \gamma \cdot x_{\text{norm}} + \beta$$

に出てくる $$\gamma, \beta$$ と、FFN の $$W_1, W_2$$ は、同じ位置づけのものではない。

- 係数 $$\gamma, \beta$$ は正規化の補正である。正規化で平均 0、分散 1 に固定した値を、次元ごとに倍率とずらしで調整するだけで、次元どうしを混ぜない。LayerNorm にも同じ $$\gamma, \beta$$ がある
- ResNet で特徴を作っている本体は、畳み込み（Conv）のフィルタである
- Transformer でそれに当たるのが、Self-Attention の $$W_Q, W_K, W_V$$ と、FFN の $$W_1, W_2$$ である

| | 正規化（補助） | 変換の本体（主に学習される重み） | 非線形 |
|---|---|---|---|
| ResNet | BatchNorm（γ, β） | Conv のフィルタ | ReLU |
| Transformer | LayerNorm（γ, β） | Self-Attention の重みと、FFN の W1, W2 | FFN の中の ReLU / GELU |

対応させるなら、FFN は BatchNorm の $$\gamma, \beta$$ の側ではなく、Conv の側にある。違うのは担当する範囲で、ResNet の Conv は隣り合う画素（空間方向）をまとめて変換するが、Transformer ではトークンをまたぐ処理は Self-Attention が受け持つので、FFN は1トークンの中の変換だけを行えばよい。

## FFN {#ffn}

### 名前と式

FFN は Feed-Forward Network（順伝播型ネットワーク）の略。計算が入力から出力へ一方向に流れるネットワーク、つまり多層パーセプトロン（MLP）のことで、再帰のある RNN と区別する古くからの呼び名である。Transformer に固有の仕組みではない。

説明ではよく次のように書かれる。

$$\mathrm{FFN}(h) = W_2\, \varphi(W_1 h)$$

これはバイアスを省いた書き方で、省かずに書くと次のようになる。$$\varphi$$ は活性化関数。

$$
\begin{aligned}
u &= W_1 h + b_1 \\
h' &= \varphi(u) \\
\mathrm{FFN}(h) &= W_2 h' + b_2
\end{aligned}
$$

これは[ニューラルネットの基礎](01-neural-network-basics.html#backprop)で扱った2層ネットワーク

$$z_1 = Wx + b, \quad h = f(z_1), \qquad z_2 = Vh + c, \quad y = g(z_2)$$

で、出力側の活性化 $$g$$ を恒等写像にしたものと同じである。「線形変換 → 活性化 → 線形変換」が1組になっている。

原論文は、行ベクトルの書き方でバイアスも含めて次のように定義している（活性化は ReLU）。

$$\mathrm{FFN}(x) = \max(0,\ xW_1 + b_1)\,W_2 + b_2$$

### 次元

入力と出力は $$d_{\text{model}}$$ 次元、中間は $$d_{\text{ff}}$$ 次元で、中間のほうが広い。

| | d_model | d_ff | 活性化 |
|---|---|---|---|
| 原論文の基本モデル | 512 | 2048 | ReLU |
| BERT-base | 768 | 3072 | GELU |

どちらも中間が4倍である。$$W_1$$ でいったん広い空間に移し、そこで活性化関数を通してから、$$W_2$$ で元の次元に戻す。

FFN はパラメータの数も多い。原論文の基本モデルでは、1層あたり

$$512 \times 2048 + 2048 + 2048 \times 512 + 512 = 2{,}099{,}712$$

個で、同じ層の Self-Attention の重み行列（$$W_Q, W_K, W_V$$ と、ヘッドの出力を結合したあとの線形変換。全ヘッドを合わせるとそれぞれ 512 × 512）の $$4 \times 512^2 = 1{,}048{,}576$$ 個の約2倍になる。

### トークンごとに同じものを適用する

FFN は、各トークンのベクトルに別々に、同じ重みで適用する。原論文が position-wise（位置ごと）と呼んでいるのはこの意味である。

$$h_i' = \mathrm{FFN}(h_i) \qquad (i = 1, \dots, n)$$

トークン $$i$$ の出力は、トークン $$i$$ の入力だけで決まる。原論文は「カーネルサイズ 1 の畳み込みを2回行うのと同じ」とも説明している。なお、ResNet のボトルネック構造（1×1 の畳み込みで次元を減らし、3×3 を通してから 1×1 で戻す）とは、次元を動かす向きが逆で、FFN は中間で広げる。

### なぜ必要か

Self-Attention には、活性化関数による非線形変換がない。「どこから集めるか」は賢く決めるが、集めたものは線形に足し合わせるだけである。FFN は、ブロックの中で活性化関数を通す唯一の場所で、集めた文脈をもとに、そのトークンの表現を非線形に作り直す。

- Self-Attention: 他のトークンから情報を集める（トークンをまたぐ処理）
- FFN: 集めた情報を、そのトークンの中で変換する（トークン内の処理）

### なぜこの形か

- 活性化関数がなければ、線形変換を2つ重ねても1つの線形変換 $$W_2 W_1$$ と同じになる。間に $$\varphi$$ を挟んで初めて非線形になる
- 活性化のあとにもう1つ線形変換が要る。ReLU の出力は 0 以上なので、正にも負にもなる出力を作り、広げた次元を $$d_{\text{model}}$$ に戻すために $$W_2$$ を掛ける
- 隠れ層が1つあれば、ユニット数を増やすことで広い範囲の関数を近似できる（[万能近似定理](01-neural-network-basics.html#perceptron)）。中間を4倍に広げるのは、このユニット数を確保していることになる

### バイアスの書き方

Transformer の説明では、線形変換を $$Wx$$ とだけ書いてバイアスを省くことが多い。Attention の式が長くなるのを避けるための省略である。原論文でも、Attention の射影（$$W_Q, W_K, W_V$$）は行列だけで書かれている（FFN の式には、上のとおり $$b_1, b_2$$ が書かれている）。

実装では、バイアスは普通に付いている。PyTorch の `nn.TransformerEncoderLayer` の FFN は次の2つの線形層で（引数の一部を省いて書いている）、`nn.Linear` は既定でバイアス付き（$$y = xW^\top + b$$）である。

```python
self.linear1 = nn.Linear(d_model, dim_feedforward)
self.linear2 = nn.Linear(dim_feedforward, d_model)
```

同じクラスには、線形層と LayerNorm のバイアスをなくす引数（`bias=False`）も用意されている。式に $$b$$ が書かれていないときは、省略なのか、本当にないのかを実装で確かめる必要がある。

## Decoder ブロックの全体像 {#decoder}

### Decoder とは

原論文の Transformer は機械翻訳のモデルで、Encoder と Decoder の2つの塔からなる（seq2seq、エンコーダ・デコーダ構成）。

- Encoder: 入力文（翻訳元）を読み、トークンごとのベクトルの列に変換する
- Decoder: そのベクトルの列を参照しながら、出力文（翻訳先）を1トークンずつ生成する

RNN を使った seq2seq と同じ分担で、違いは、どちらの塔も RNN を使わず Attention で作ってあることである。原論文の翻訳の実験は英語→ドイツ語と英語→フランス語だが、以下では英語→日本語を例にする。

```text
入力（英語）:   I  ate  an  apple
出力（日本語）: 私  は  りんご  を  食べた
```

### 構成

Decoder の1層は、Encoder の1層にサブレイヤーが1つ増えた形になる（図の右側）。

| | Encoder の1層 | Decoder の1層 |
|---|---|---|
| 1 | Self-Attention | マスク付き Self-Attention |
| 2 | | Cross-Attention（Encoder–Decoder Attention） |
| 3 | FFN | FFN |

どのサブレイヤーにも、Encoder と同じく残差接続と LayerNorm が付く。Decoder への入力（生成済みの出力トークンの埋め込み＋位置）を $$Y$$、Encoder の最後の層の出力を $$H_{\text{enc}}$$ とすると、

$$
\begin{aligned}
A &= \mathrm{LayerNorm}\big(Y + \mathrm{MaskedSelfAttention}(Y)\big) \\
B &= \mathrm{LayerNorm}\big(A + \mathrm{CrossAttention}(A,\ H_{\text{enc}})\big) \\
C &= \mathrm{LayerNorm}\big(B + \mathrm{FFN}(B)\big)
\end{aligned}
$$

3つのサブレイヤーの役割は次のとおり。

1. マスク付き Self-Attention: これまでに生成した出力トークンどうしで情報を集める。自分より後ろの位置は見ない
2. Cross-Attention: 入力文（Encoder の出力）のうち、いま必要な部分を参照する
3. FFN: 集めた情報をトークンごとに非線形に変換する。Encoder のものと同じ

これを N 層重ね、最後の層の出力を線形層で語彙の数の次元に変換し、softmax を掛けて「次のトークンの確率分布」にする。

## マスク付き Self-Attention {#mask}

### 仕組み

Decoder の Self-Attention では、位置 $$i$$ のトークンが、自分より後ろの位置 $$j > i$$ を参照できないようにする。そのために、softmax に入れる前のスコアに、マスクの行列 $$M$$ を足す。

$$
Z = \mathrm{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}} + M\right)V, \qquad
M_{ij} =
\begin{cases}
0 & (j \leq i) \\
-\infty & (j > i)
\end{cases}
$$

トークンが4つなら、$$M$$ は対角より上がすべて $$-\infty$$ の行列になる（行が「見る側」、列が「見られる側」）。

$$
M = \begin{pmatrix}
0 & -\infty & -\infty & -\infty \\
0 & 0 & -\infty & -\infty \\
0 & 0 & 0 & -\infty \\
0 & 0 & 0 & 0
\end{pmatrix}
$$

softmax は各スコアの指数をとるので、$$e^{-\infty} = 0$$ により、$$-\infty$$ を足した位置の重みはちょうど 0 になる。残りの位置の重みは、残った中で合計が 1 になるように決まる。対角は 0 なので、自分自身の位置は参照できる。見えないのは、自分より後ろだけである。

### 数値例

スケール済みのスコア $$S = QK^\top / \sqrt{d_k}$$ が次の値だったとする。

$$
S = \begin{pmatrix}
1 & 2 & 0 & 1 \\
0 & 1 & 3 & 1 \\
2 & 0 & 1 & 0 \\
1 & 1 & 1 & 2
\end{pmatrix}
$$

マスクなしの重み $$\mathrm{softmax}(S)$$ と、マスクありの重み $$\mathrm{softmax}(S + M)$$ は、それぞれ次のようになる（行ごとに softmax）。

$$
\mathrm{softmax}(S) = \begin{pmatrix}
0.197 & 0.534 & 0.072 & 0.197 \\
0.038 & 0.102 & 0.757 & 0.102 \\
0.610 & 0.083 & 0.225 & 0.083 \\
0.175 & 0.175 & 0.175 & 0.475
\end{pmatrix}
$$

$$
\mathrm{softmax}(S + M) = \begin{pmatrix}
1 & 0 & 0 & 0 \\
0.269 & 0.731 & 0 & 0 \\
0.665 & 0.090 & 0.245 & 0 \\
0.175 & 0.175 & 0.175 & 0.475
\end{pmatrix}
$$

2行目を見ると、マスクなしでは3番目のトークン（自分より後ろ）に 0.757 の重みを置いていたが、マスクありでは 0 になり、残った2つのスコア $$(0, 1)$$ だけで softmax をとった $$(0.269, 0.731)$$ になる。1行目は自分しか見えないので、重みは 1。最後の行は、もともと後ろがないので変わらない。

```python
import numpy as np

def softmax(s):
    e = np.exp(s - s.max(axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

S = np.array([[1.0, 2, 0, 1],
              [0, 1, 3, 1],
              [2, 0, 1, 0],
              [1, 1, 1, 2]])
n = len(S)
M = np.triu(np.full((n, n), -np.inf), k=1)   # 対角より上だけ -inf、残りは 0

print(softmax(S).round(3))       # マスクなし
print(softmax(S + M).round(3))   # マスクあり
```

### なぜ後ろを見てはいけないか

マスクは、入力文（英語）ではなく、出力文（日本語）の側に掛かっている。Decoder の Self-Attention が見るのは、出力側の系列だけである。英語の文は Cross-Attention という別の経路から入ってきて、そちらは全部見てよい。

出力文を1トークンずつ左から生成するということは、文全体の確率を

$$
P(y_1, \dots, y_m \mid x) = \prod_{t=1}^{m} P(y_t \mid y_1, \dots, y_{t-1},\ x)
$$

と分解して、各項を「ここまでの出力と入力文から、次のトークンを当てる」問題として学習するということである。$$x$$ は入力文、$$y_t$$ は出力文の $$t$$ 番目のトークン。Decoder は、入力文で条件付けられた、出力言語の言語モデル（次のトークンの予測器）になっている。例えば「りんご」を当てる位置で使ってよいのは

$$P(\text{りんご} \mid \text{私},\ \text{は},\ x)$$

の条件に並ぶものだけで、「を」「食べた」は使えない。生成のときには、その時点でまだ存在しないからである。

一方、学習のときは、正解の出力文が最初から最後まで手元にあり、Decoder にはそれを丸ごと入力する（[学習時と推論時の違い](#train-infer)）。Self-Attention は本来すべての位置を見られるので、何もしなければ、各位置は「これから当てるはずの正解」を後ろの位置から読み取ってしまう。そうなると、学習中は答えを写すだけで誤差が下がり、次のトークンを予測する力が付かない。そして、後ろが存在しない生成のときに何もできなくなる。マスクは、学習時の各位置の条件を、生成時と同じ「自分より前だけ」にそろえるためのものである。

したがって、マスクは「付けたほうが翻訳の成績が上がるから採用した工夫」ではない。出力を左から1つずつ生成する方式をとり、しかも学習時に全位置を一度に計算する以上、付けなければ学習が成り立たない。

Encoder にこのマスクが要らないのは、入力文は最初から全部与えられていて、全体を読んでから表現を作ってよいからである。

### RNN の Decoder との関係

「Decoder は次のトークンを予測する形で学習し、生成のときは1つずつ出す」という枠組みは、RNN / LSTM を使った seq2seq（[GRU](04-gru.html) の回で扱った。[RNN / LSTM](03-rnn-lstm.html)、[Self-Attention と Transformer](05-self-attention-transformer.html) の前半にも出てくる）のころから変わっていない。Transformer で変わったのは、その実現の仕方である。

| | RNN の Decoder | Transformer の Decoder |
|---|---|---|
| 学習の課題 | 次のトークンの予測 | 同じ |
| 後ろが見えない理由 | 前から順に計算するので、構造上、後ろはまだ計算に入っていない | 全位置を同時に計算するので、マスクで明示的に見えなくする |
| 学習時の計算 | 位置を1つずつ順に進める | 全位置を並列に計算できる |
| 生成時の計算 | 1トークンずつ | 1トークンずつ |

RNN ではマスクが要らなかったのは、計算の順序そのものが「前から後ろ」だったからである。Transformer は、全位置を行列演算で一度に計算できるようにした代わりに、「後ろを見ない」という制約をマスクで入れ直している。

## Cross-Attention {#cross-attention}

Cross-Attention（Encoder–Decoder Attention）は、Decoder が入力文を参照するための仕組みである。計算は Self-Attention と同じで、Q, K, V をどこから作るかだけが違う。

Self-Attention では、3つとも同じ系列 $$X$$ から作る。

$$Q = XW_Q, \qquad K = XW_K, \qquad V = XW_V$$

Cross-Attention では、Q を Decoder 側から、K と V を Encoder 側から作る。

$$Q = H_{\text{dec}} W_Q, \qquad K = H_{\text{enc}} W_K, \qquad V = H_{\text{enc}} W_V$$

$$Z = \mathrm{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$$

- 行列 $$H_{\text{dec}}$$ は、その層のマスク付き Self-Attention（と残差、LayerNorm）を通ったあとの Decoder の表現。出力側のトークン数を $$m$$ として $$m \times d_{\text{model}}$$
- 行列 $$H_{\text{enc}}$$ は、Encoder の最後の層の出力。入力側のトークン数を $$n$$ として $$n \times d_{\text{model}}$$。Decoder のどの層も、同じ $$H_{\text{enc}}$$ を参照する
- 重みの行列 $$\mathrm{softmax}(\cdot)$$ は $$m \times n$$ で、「出力側の各トークンが、入力側のどのトークンをどれだけ見るか」を表す。出力 $$Z$$ は $$m$$ 行で、Decoder 側の形に合う

手順で言うと、Decoder のいまの表現から「何を探しているか」（Q）を作り、入力文の各トークンの K と内積をとって重みを決め、その重みで入力文の V を平均して持ってくる。「食べた」を生成する位置なら、"ate" に大きな重みが付くように学習されることが期待される。

Cross-Attention には、後ろを隠すマスクは要らない。参照する先は入力文で、入力文は最初から全部与えられているので、どの位置を見ても「これから当てる正解」を見ることにはならない。

重み $$W_Q, W_K, W_V$$ は、サブレイヤーごとに別のパラメータである。Encoder の Self-Attention、Decoder の Self-Attention、Cross-Attention は、それぞれ自分の重みを持ち、層が違えばまた別になる。

## 学習時と推論時の違い {#train-infer}

Decoder は、学習のときと、推論（生成）のときで動かし方が違う。

### 学習時

学習時は、正解の出力文が分かっている。Decoder には、正解の文を右に1つずらしたもの（先頭に開始記号 `<BOS>` を置いたもの）を入力し、各位置で「次のトークン」を当てさせる。

| 位置 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Decoder への入力 | `<BOS>` | 私 | は | りんご | を | 食べた |
| 正解（当てるもの） | 私 | は | りんご | を | 食べた | `<EOS>` |

位置 3 は、入力「`<BOS>` 私 は」（とマスクで見える範囲）から「りんご」を当てる。モデル自身の予測ではなく正解のトークンを入力に使うこのやり方は、teacher forcing と呼ばれる。

マスクがあるので、位置 $$t$$ の出力は、入力の位置 $$1, \dots, t$$ だけで決まる。そのため、6つの位置の予測を、1回の順伝播でまとめて計算できる。1つの文から、位置の数だけの「次のトークンを当てる問題」が一度に得られる。RNN は位置を1つずつ進めるしかなかったので、ここが Transformer の学習が速い理由になっている。

### 推論時

推論時には正解がないので、1トークンずつ生成する。

1. `<BOS>` だけを入力し、最初のトークン「私」を得る
2. 「`<BOS>` 私」を入力し、次のトークン「は」を得る
3. 「`<BOS>` 私 は」を入力し、次のトークン「りんご」を得る
4. 終了記号 `<EOS>` が出るまで繰り返す

Encoder は最初に1回だけ動かし、その出力 $$H_{\text{enc}}$$ を毎回使い回す。Decoder は、トークンを1つ生成するたびに、全層を通す必要がある。

### KV キャッシュ

推論の各ステップで系列全体を計算し直すと、同じ計算を何度も繰り返すことになる。これを避けるのが KV キャッシュである。

マスクがあるので、すでに生成した位置の表現は、あとからトークンが追加されても変わらない（位置 $$t$$ の出力は位置 $$1, \dots, t$$ だけで決まるため）。したがって、各層の Self-Attention で過去の位置について計算した K と V は、保存しておいて再利用できる。新しいトークンを1つ追加したときに計算するのは、

- その新しい位置の Q, K, V（K と V は保存に追加する）
- 新しい位置の Q と、保存してある全位置の K との内積、およびその重みでの V の平均

だけで済む。Cross-Attention の K と V は、$$H_{\text{enc}}$$ から作るので、最初に1回計算すれば最後まで変わらない。

小さなモデル（Decoder 2層）で、キャッシュを使って1トークンずつ計算した結果と、系列全体を一度に計算した結果が一致することを数値で確かめた。マスクを外すと、トークンを追加したときに過去の位置の出力も変わるので、この再利用はできなくなる。KV キャッシュは [Decoder-only モデルと RoPE](07-decoder-only-rope.html) でも扱う。

## Encoder、Decoder、GPT の関係 {#gpt}

| | Self-Attention | Cross-Attention | FFN、残差接続、LayerNorm | 役割 |
|---|---|---|---|---|
| Encoder | マスクなし（全位置を見る） | なし | あり | 入力文をベクトルの列に変換する |
| Decoder | マスクあり（自分より前だけ） | あり | あり | 入力文を参照しながら、出力文を1トークンずつ生成する |
| GPT（Decoder-only） | マスクあり | なし | あり | 与えられた文の続きを1トークンずつ生成する |

GPT は、Decoder から Cross-Attention を取り除いたブロックだけを重ねたモデルである。参照する別の入力文がなく、プロンプトも自分がこれまでに生成した文も、同じ1本の系列として扱う。Encoder がないだけで、Transformer の一種であることは変わらない（Decoder-only Transformer と呼ばれる）。

Decoder がもともと「次のトークンの予測器」であったことが、そのまま GPT の学習方法になる。続きは [Decoder-only モデルと RoPE](07-decoder-only-rope.html) と[次トークン予測](08-next-token-prediction.html)で扱う。
