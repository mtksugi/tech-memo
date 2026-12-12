---
title: Diffusion 系の画像生成
lang: ja
---

# Diffusion 系の画像生成

> このページは、ChatGPT との対話（2026年5月）で学んだ内容の記録です。本文のまとめと画像は、Claude（AI）が作成したものです。

[LLM 勉強ノート](index.html)の18回目。画像生成で使われる拡散モデル（diffusion model）を扱う。画像にノイズを足していく過程と、それを逆にたどる過程を式で追い、ノイズを当てる学習でなぜ画像を生成できるのかを確かめる。そのうえで、U-Net、テキストによる条件付け、Stable Diffusion の構成、Transformer 型への移行、ここに至る研究の系譜を整理する。式の記号は DDPM の論文（Ho, Jain, Abbeel、2020年）に合わせる。

- [拡散モデルは LLM ではない](#not-llm)
- [前向き過程 ノイズを足す](#forward)
- [逆向き過程と事後分布](#reverse)
- [学習 ノイズを当てる](#training)
- [生成 ノイズから戻す](#sampling)
- [数値例 1次元の拡散モデル](#example)
- [ノイズ予測ネットワーク U-Net](#unet)
- [テキストで条件を付ける](#conditioning)
- [Latent Diffusion と Stable Diffusion](#latent)
- [Transformer 型の拡散モデル](#dit)
- [系譜](#history)
- [どこまで遡って学ぶか](#scope)

## 拡散モデルは LLM ではない {#not-llm}

画像生成の拡散モデルは、LLM とは別の種類の生成モデルである。LLM は次のトークンを予測するモデルで、拡散モデルは、ノイズだけの画像から少しずつノイズを取り除いて画像を作るモデルである。ただし、文章から画像を作るモデル（text-to-image）は、プロンプトを読むためにテキストエンコーダ（Transformer）を部品として持つ。

この違いは生成の手順の違いであって、中で使うネットワークの種類の違いではない。拡散モデルのノイズ予測ネットワークには、畳み込みを使う U-Net も、LLM と同じ Transformer も使われる（[Transformer 型の拡散モデル](#dit)）。

| | LLM | 画像の拡散モデル |
|---|---|---|
| 扱う値 | 離散的なトークンの列 | 連続値の配列（高さ × 幅 × チャネル） |
| 生成の進み方 | 左から右へ、トークンを1つずつ足す。出したトークンは変えない | 全体を同時に、少しずつ鮮明にする。毎ステップ、全画素を更新する |
| 1回の計算で出すもの | 次のトークンの確率分布 | いまの画像に含まれるノイズの予測 |

確率の式で書くと、LLM は系列の確率を「次のトークンの条件付き確率」の積に分解する（[次トークン予測](08-next-token-prediction.html)）。

$$p(x_1, \dots, x_n) = \prod_{i=1}^{n} p(x_i \mid x_1, \dots, x_{i-1})$$

拡散モデルは、純粋なノイズ $$x_T$$ から画像 $$x_0$$ までの途中の状態 $$x_{T-1}, \dots, x_1$$ を考え、1ステップ戻る確率の積として画像の確率を表す。途中の状態は観測しないので、積分して消す。

$$p_\theta(x_0) = \int p(x_T) \prod_{t=1}^{T} p_\theta(x_{t-1} \mid x_t)\; dx_{1:T}$$

以下、この式の部品を順に見ていく。

![前向き過程と逆向き過程](img/15-diffusion-process.svg)

## 前向き過程 ノイズを足す {#forward}

### 1ステップの定義

元の画像を $$x_0$$ とする。画素の値を並べたベクトルと考えればよい。時刻 $$t = 1, \dots, T$$ の順に、少しずつガウスノイズを足していく。これを**前向き過程**（forward process）と呼ぶ。

$$q(x_t \mid x_{t-1}) = \mathcal{N}\big(x_t;\ \sqrt{1-\beta_t}\,x_{t-1},\ \beta_t I\big)$$

記号 $$\mathcal{N}(x; \mu, \Sigma)$$ は、平均 $$\mu$$、共分散 $$\Sigma$$ のガウス分布（正規分布）。$$I$$ は単位行列で、共分散が $$\beta_t I$$ というのは、画素ごとに独立に、分散 $$\beta_t$$ のノイズが乗るという意味である。同じことを、乱数を使った式で書くと次のようになる。

$$x_t = \sqrt{1-\beta_t}\,x_{t-1} + \sqrt{\beta_t}\,\epsilon_t, \qquad \epsilon_t \sim \mathcal{N}(0, I)$$

前の画像を少し弱めて、ノイズを少し混ぜる。$$\beta_t$$ は各ステップで足すノイズの分散で、0 と 1 の間の小さな値をあらかじめ決めておく（**ノイズスケジュール**）。DDPM の論文は $$T = 1000$$ とし、$$\beta_t$$ を $$\beta_1 = 10^{-4}$$ から $$\beta_T = 0.02$$ まで直線的に増やした。前向き過程に学習するパラメータはない。

係数を $$\sqrt{1-\beta_t}$$ と $$\sqrt{\beta_t}$$ にしてあるのは、分散を保つためである。$$x_{t-1}$$ の各成分の分散が 1 なら、$$x_t$$ の分散は $$(1-\beta_t) \cdot 1 + \beta_t = 1$$ で、1 のまま変わらない。ノイズを足し続けても値が際限なく大きくならない。

### 任意の時刻へ一度に進む式 {#closed-form}

時刻 $$t$$ の画像を作るのに、$$x_1, x_2, \dots$$ と順に計算する必要はない。次の記号を使うと、$$x_0$$ から直接 $$x_t$$ を作れる。

$$\alpha_t = 1 - \beta_t, \qquad \bar{\alpha}_t = \prod_{s=1}^{t} \alpha_s$$

$$q(x_t \mid x_0) = \mathcal{N}\big(x_t;\ \sqrt{\bar{\alpha}_t}\,x_0,\ (1-\bar{\alpha}_t) I\big)$$

$$x_t = \sqrt{\bar{\alpha}_t}\,x_0 + \sqrt{1-\bar{\alpha}_t}\,\epsilon, \qquad \epsilon \sim \mathcal{N}(0, I)$$

導出は、2ステップ分を代入してみると分かる。

$$
\begin{aligned}
x_t &= \sqrt{\alpha_t}\,x_{t-1} + \sqrt{1-\alpha_t}\,\epsilon_t \\
&= \sqrt{\alpha_t}\,\big(\sqrt{\alpha_{t-1}}\,x_{t-2} + \sqrt{1-\alpha_{t-1}}\,\epsilon_{t-1}\big) + \sqrt{1-\alpha_t}\,\epsilon_t \\
&= \sqrt{\alpha_t \alpha_{t-1}}\,x_{t-2} + \sqrt{\alpha_t (1-\alpha_{t-1})}\,\epsilon_{t-1} + \sqrt{1-\alpha_t}\,\epsilon_t
\end{aligned}
$$

後ろの2項は、独立なガウスノイズの和である。独立なガウス分布の和はガウス分布で、分散は足し算になる。

$$\alpha_t (1-\alpha_{t-1}) + (1-\alpha_t) = 1 - \alpha_t \alpha_{t-1}$$

したがって、2つのノイズは1つにまとめられる。

$$x_t = \sqrt{\alpha_t \alpha_{t-1}}\,x_{t-2} + \sqrt{1-\alpha_t \alpha_{t-1}}\,\epsilon$$

これを $$x_0$$ まで繰り返す。一般には、$$x_{t-1}$$ のノイズの分散が $$1-\bar{\alpha}_{t-1}$$ なら、$$x_t$$ のノイズの分散は

$$\alpha_t (1-\bar{\alpha}_{t-1}) + (1-\alpha_t) = 1 - \alpha_t \bar{\alpha}_{t-1} = 1 - \bar{\alpha}_t$$

となり、帰納法で上の式が出る。

小さな例で確かめる。3ステップで $$\beta = (0.1,\ 0.2,\ 0.3)$$ とすると、

| t | $$\alpha_t$$ | $$\bar{\alpha}_t$$（累積の積） | 分散を1ステップずつ計算 | $$1-\bar{\alpha}_t$$ |
|---|---|---|---|---|
| 1 | 0.9 | 0.9 | 0.1 | 0.1 |
| 2 | 0.8 | 0.72 | 0.8 × 0.1 + 0.2 = 0.28 | 0.28 |
| 3 | 0.7 | 0.504 | 0.7 × 0.28 + 0.3 = 0.496 | 0.496 |

閉じた式は、$$x_t$$ を「元の画像の成分」と「ノイズの成分」の重み付きの和として表している。$$t$$ が小さいうちは $$\bar{\alpha}_t$$ が 1 に近く、ほぼ元の画像。$$t$$ が大きくなると $$\bar{\alpha}_t$$ が 0 に近づき、ほぼノイズになる。DDPM のスケジュール（$$T = 1000$$）での値は次のとおり。

| t | $$\bar{\alpha}_t$$ | 信号の係数 $$\sqrt{\bar{\alpha}_t}$$ | ノイズの係数 $$\sqrt{1-\bar{\alpha}_t}$$ |
|---|---|---|---|
| 1 | 0.9999 | 0.9999 | 0.0100 |
| 100 | 0.8970 | 0.9471 | 0.3209 |
| 250 | 0.5241 | 0.7239 | 0.6899 |
| 500 | 0.0786 | 0.2803 | 0.9599 |
| 750 | 0.0034 | 0.0579 | 0.9983 |
| 1000 | 0.00004 | 0.0064 | 1.0000 |

最後の $$x_T$$ では元の画像の成分がほとんど残らず、どの画像から始めても、ほぼ標準ガウス分布 $$\mathcal{N}(0, I)$$ になる。生成を「標準ガウス分布から取ったノイズ」から始められるのはこのためである。

## 逆向き過程と事後分布 {#reverse}

### 逆向きの1ステップをガウス分布で表す

生成は前向き過程の逆をたどる。$$x_T \sim \mathcal{N}(0, I)$$ から始めて、$$x_{T-1}, \dots, x_0$$ の順に戻る。この**逆向き過程**（reverse process）の1ステップを、ニューラルネットで表す。

$$p_\theta(x_{t-1} \mid x_t) = \mathcal{N}\big(x_{t-1};\ \mu_\theta(x_t, t),\ \sigma_t^2 I\big)$$

平均 $$\mu_\theta$$ をネットワーク（パラメータ $$\theta$$）が出す。分散 $$\sigma_t^2$$ は、DDPM では学習せず、決まった値を使う。

逆向きの1ステップもガウス分布でよいのは、1ステップで足すノイズが小さいからである。$$\beta_t$$ が小さい極限では、逆向きの1ステップも前向きと同じ形（ガウス分布）になることが、拡散過程の理論から分かっている。拡散モデルの最初の論文（Sohl-Dickstein ら、2015年）がこの性質を使った。ステップ数 $$T$$ を大きくとるのは、この近似を成り立たせるためである。

画像の分布 $$p(x_0)$$ を一度に表すのは難しい。拡散モデルは、それを「少しだけノイズの多い画像から、少しだけノイズの少ない画像へ戻る」という単純な形の問題 $$T$$ 個に分けている。

### 事後分布 {#posterior}

逆向きの1ステップの「正解」にあたるものを求める。元の画像 $$x_0$$ が分かっているという条件を付けると、$$x_t$$ から $$x_{t-1}$$ へ戻る分布は、ベイズの定理で厳密に計算できる。

$$q(x_{t-1} \mid x_t, x_0) = \frac{q(x_t \mid x_{t-1})\; q(x_{t-1} \mid x_0)}{q(x_t \mid x_0)}$$

右辺の分子は、どちらも分かっているガウス分布である。1次元で書くと、$$x_{t-1}$$ に関係する部分は次の指数関数になる（多次元でも成分ごとに同じ）。

$$\exp\left(-\frac{(x_t - \sqrt{\alpha_t}\,x_{t-1})^2}{2\beta_t} - \frac{(x_{t-1} - \sqrt{\bar{\alpha}_{t-1}}\,x_0)^2}{2(1-\bar{\alpha}_{t-1})}\right)$$

指数の中身は $$x_{t-1}$$ の2次式なので、これもガウス分布である。$$x_{t-1}^2$$ の係数から分散が、$$x_{t-1}$$ の係数から平均が決まる。$$x_{t-1}^2$$ の係数（の $$-2$$ 倍）は、

$$\frac{\alpha_t}{\beta_t} + \frac{1}{1-\bar{\alpha}_{t-1}} = \frac{\alpha_t (1-\bar{\alpha}_{t-1}) + \beta_t}{\beta_t (1-\bar{\alpha}_{t-1})} = \frac{1-\bar{\alpha}_t}{\beta_t (1-\bar{\alpha}_{t-1})}$$

最後の等号では $$\alpha_t - \bar{\alpha}_t + \beta_t = 1 - \bar{\alpha}_t$$ を使った。分散はこの逆数である。$$x_{t-1}$$ の1次の係数は $$\sqrt{\alpha_t}\,x_t / \beta_t + \sqrt{\bar{\alpha}_{t-1}}\,x_0 / (1-\bar{\alpha}_{t-1})$$ で、これに分散を掛けると平均になる。まとめると、

$$q(x_{t-1} \mid x_t, x_0) = \mathcal{N}\big(x_{t-1};\ \tilde{\mu}_t(x_t, x_0),\ \tilde{\beta}_t I\big)$$

$$\tilde{\mu}_t(x_t, x_0) = \frac{\sqrt{\bar{\alpha}_{t-1}}\,\beta_t}{1-\bar{\alpha}_t}\,x_0 + \frac{\sqrt{\alpha_t}\,(1-\bar{\alpha}_{t-1})}{1-\bar{\alpha}_t}\,x_t, \qquad \tilde{\beta}_t = \frac{1-\bar{\alpha}_{t-1}}{1-\bar{\alpha}_t}\,\beta_t$$

平均は、$$x_0$$ と $$x_t$$ の重み付きの和になる。「いまの画像 $$x_t$$」と「元の画像 $$x_0$$」の間のどこかに戻る、ということである。

先ほどの3ステップの例（$$\beta = (0.1, 0.2, 0.3)$$）で、$$t = 3$$、$$x_0 = 1$$、$$x_3 = 0.5$$ とすると、

$$
\begin{aligned}
\tilde{\mu}_3 &= \frac{\sqrt{0.72} \cdot 0.3}{0.496} \cdot 1 + \frac{\sqrt{0.7} \cdot 0.28}{0.496} \cdot 0.5 = 0.5132 + 0.4723 \cdot 0.5 = 0.7494 \\
\tilde{\beta}_3 &= \frac{0.28}{0.496} \cdot 0.3 = 0.1694
\end{aligned}
$$

### 平均をノイズで書き直す {#mu-eps}

生成のときには $$x_0$$ は分からない。そこで、閉じた式 $$x_t = \sqrt{\bar{\alpha}_t}\,x_0 + \sqrt{1-\bar{\alpha}_t}\,\epsilon$$ を $$x_0$$ について解く。

$$x_0 = \frac{x_t - \sqrt{1-\bar{\alpha}_t}\,\epsilon}{\sqrt{\bar{\alpha}_t}}$$

いまの画像 $$x_t$$ と、そこに混ざっているノイズ $$\epsilon$$ が分かれば、元の画像が分かる。これを $$\tilde{\mu}_t$$ に代入する。$$x_t$$ の係数は、$$\sqrt{\bar{\alpha}_{t-1}} / \sqrt{\bar{\alpha}_t} = 1/\sqrt{\alpha_t}$$ を使うと、

$$\frac{\beta_t}{(1-\bar{\alpha}_t)\sqrt{\alpha_t}} + \frac{\sqrt{\alpha_t}\,(1-\bar{\alpha}_{t-1})}{1-\bar{\alpha}_t} = \frac{\beta_t + \alpha_t - \bar{\alpha}_t}{(1-\bar{\alpha}_t)\sqrt{\alpha_t}} = \frac{1}{\sqrt{\alpha_t}}$$

ノイズ $$\epsilon$$ の係数は $$-\beta_t / (\sqrt{\alpha_t}\sqrt{1-\bar{\alpha}_t})$$ になる。まとめると、

$$\tilde{\mu}_t = \frac{1}{\sqrt{\alpha_t}}\left(x_t - \frac{\beta_t}{\sqrt{1-\bar{\alpha}_t}}\,\epsilon\right)$$

上の数値例で確かめると、$$\epsilon = (0.5 - \sqrt{0.504}) / \sqrt{0.496} = -0.2981$$ で、$$(0.5 - 0.3 / \sqrt{0.496} \cdot (-0.2981)) / \sqrt{0.7} = 0.7494$$ となり、一致する。

そこで、ネットワークにはノイズ $$\epsilon$$ を予測させる。予測を $$\epsilon_\theta(x_t, t)$$ と書き、逆向き過程の平均を次の形にする。

$$\mu_\theta(x_t, t) = \frac{1}{\sqrt{\alpha_t}}\left(x_t - \frac{\beta_t}{\sqrt{1-\bar{\alpha}_t}}\,\epsilon_\theta(x_t, t)\right)$$

## 学習 ノイズを当てる {#training}

### 損失関数

DDPM が学習に使う損失は、足したノイズと予測したノイズの二乗誤差である。

$$L_{\mathrm{simple}} = \mathbb{E}_{t,\,x_0,\,\epsilon}\Big[\big\lVert \epsilon - \epsilon_\theta\big(\sqrt{\bar{\alpha}_t}\,x_0 + \sqrt{1-\bar{\alpha}_t}\,\epsilon,\ t\big) \big\rVert^2\Big]$$

学習の手順は次のとおり。

1. 学習データから画像 $$x_0$$ を1枚取る
2. 時刻 $$t$$ を 1 から $$T$$ の中から一様に選ぶ
3. ノイズ $$\epsilon \sim \mathcal{N}(0, I)$$ を作る
4. [閉じた式](#closed-form)で $$x_t$$ を作る
5. ネットワークに $$x_t$$ と $$t$$ を入れ、$$\epsilon$$ を予測させる
6. 二乗誤差の勾配でパラメータを更新する（[誤差逆伝播](01-neural-network-basics.html#backprop)）

「犬の絵を描け」と直接教えているのではない。「この汚れた画像に混ざっているノイズはどれか」を当てさせているだけである。任意の時刻の $$x_t$$ を一度に作れるので、前向き過程を1ステップずつ実行する必要がなく、時刻をばらばらに選んで学習できる。

### この損失はどこから来るか

生成モデルの学習の目標は、学習データの画像 $$x_0$$ に高い確率 $$p_\theta(x_0)$$ を与えることである。[最初の節](#not-llm)の積分は直接計算できないので、$$-\log p_\theta(x_0)$$ の上界（変分下限の符号を変えたもの）を小さくする。この上界は、時刻ごとの項の和に分解できる。

$$\mathbb{E}_q\Big[\underbrace{D_{\mathrm{KL}}\big(q(x_T \mid x_0)\ \Vert\ p(x_T)\big)}_{L_T} + \sum_{t=2}^{T} \underbrace{D_{\mathrm{KL}}\big(q(x_{t-1} \mid x_t, x_0)\ \Vert\ p_\theta(x_{t-1} \mid x_t)\big)}_{L_{t-1}} \underbrace{-\ \log p_\theta(x_0 \mid x_1)}_{L_0}\Big]$$

記号 $$D_{\mathrm{KL}}$$ は、2つの分布の違いを測る KL ダイバージェンス。真ん中の項 $$L_{t-1}$$ は、[事後分布](#posterior)（$$x_0$$ を知っているときの正解）と、ネットワークが表す逆向きの1ステップとの違いである。$$L_T$$ には学習するパラメータがない。

分散が同じ2つのガウス分布の KL ダイバージェンスは、平均の差の2乗を分散の2倍で割ったものになる。

$$L_{t-1} = \mathbb{E}_q\left[\frac{1}{2\sigma_t^2}\big\lVert \tilde{\mu}_t(x_t, x_0) - \mu_\theta(x_t, t) \big\rVert^2\right] + C$$

ここで $$C$$ は $$\theta$$ によらない定数。この式に、[ノイズで書いた平均](#mu-eps)を代入する。$$\tilde{\mu}_t$$ と $$\mu_\theta$$ の違いは $$\epsilon$$ と $$\epsilon_\theta$$ の違いだけなので、

$$L_{t-1} - C = \mathbb{E}_{x_0,\,\epsilon}\left[\frac{\beta_t^2}{2\sigma_t^2\,\alpha_t\,(1-\bar{\alpha}_t)}\,\big\lVert \epsilon - \epsilon_\theta(x_t, t) \big\rVert^2\right]$$

つまり、変分下限の各項は「ノイズの予測の二乗誤差」に時刻ごとの重みを掛けたものである。DDPM の論文は、この重みを外して全時刻を同じ重み 1 にした $$L_{\mathrm{simple}}$$ のほうが、生成した画像の品質がよいことを実験で示した。重みは $$\sigma_t^2 = \beta_t$$ のとき $$t = 1$$ で 0.50、$$t = 10$$ で 0.074、$$t = 100$$ で 0.010、$$t = 500$$ で 0.0055、$$t = 1000$$ で 0.010 と、小さい $$t$$ で飛び抜けて大きい。重みを外すことは、ノイズがごくわずかな時刻の比重を下げ、ノイズの多い難しい時刻の比重を相対的に上げることにあたる。論文も、こうすることでネットワークがノイズの多い時刻の難しいノイズ除去に集中できる、と説明している。

### ノイズを当てると何が学ばれるか {#score}

同じ $$x_t$$ でも、どの $$x_0$$ にどんな $$\epsilon$$ を足して作られたかは一通りではない。二乗誤差を最小にする予測は、その条件付き平均になる。

$$\epsilon_\theta^{*}(x_t, t) = \mathbb{E}\big[\epsilon \mid x_t\big]$$

これは、ノイズを足した画像の分布 $$q(x_t)$$ の、対数の勾配と結び付いている。確率密度の対数の勾配 $$\nabla_x \log p(x)$$ を**スコア**（score）と呼ぶ。スコアは、その点から見て確率が高くなる方向、つまり「よりデータらしくなる方向」を指すベクトルである。最適なノイズの予測とスコアの間には、次の関係がある。

$$\epsilon_\theta^{*}(x_t, t) = -\sqrt{1-\bar{\alpha}_t}\ \nabla_{x_t} \log q(x_t)$$

ノイズを予測することは、符号と倍率を除いてスコアを推定することと同じである。「ノイズを取り除く方向」は「データらしくなる方向」であり、拡散モデルは、ノイズの量ごとに、画像の空間の各点でその方向を答える関数を学んでいることになる。

予測したノイズからは、元の画像の推定も作れる。

$$\hat{x}_0 = \frac{x_t - \sqrt{1-\bar{\alpha}_t}\,\epsilon_\theta(x_t, t)}{\sqrt{\bar{\alpha}_t}}$$

最適な予測を入れると、これは $$\mathbb{E}[x_0 \mid x_t]$$、つまり「この $$x_t$$ になりうる元の画像の平均」になる。ノイズが多い時刻では、候補の画像が多いので、平均はぼんやりした像になる。1回の予測で画像が完成しないのはこのためで、少し戻っては予測し直すことを繰り返す。

## 生成 ノイズから戻す {#sampling}

### DDPM の更新式

生成は、$$x_T \sim \mathcal{N}(0, I)$$ から始めて、$$t = T, T-1, \dots, 1$$ の順に次の更新を繰り返す。

$$x_{t-1} = \frac{1}{\sqrt{\alpha_t}}\left(x_t - \frac{\beta_t}{\sqrt{1-\bar{\alpha}_t}}\,\epsilon_\theta(x_t, t)\right) + \sigma_t z, \qquad z \sim \mathcal{N}(0, I)$$

最後のステップ（$$t = 1$$）では $$z = 0$$ とする。第1項は[ノイズで書いた平均](#mu-eps) $$\mu_\theta$$ で、そこに新しい乱数を少し足す。分散 $$\sigma_t^2$$ には、$$\beta_t$$ を使う方法と、事後分布の分散 $$\tilde{\beta}_t$$ を使う方法があり、DDPM の論文はどちらでも同程度の結果だったと報告している。

同じプロンプトでも seed を変えると別の画像になるのは、出発点の $$x_T$$ と、途中で足す $$z$$ が乱数だからである。途中の乱数を使わないサンプラー（次の DDIM）でも、$$x_T$$ が変われば別の画像になる。

DDPM の論文は、生成の途中経過について、大きな構造が先に現れ、細部が後から現れると報告している。ノイズが多い時刻の $$\hat{x}_0$$ は多くの候補の平均なので、大まかな配置しか決まらず、ノイズが減るにつれて細部が定まっていく。

### DDIM {#ddim}

DDPM は学習時と同じ $$T = 1000$$ ステップをたどるので、1枚の生成にネットワークを 1000 回実行する。DDIM（Song, Meng, Ermon、2020年）は、**学習済みのモデルをそのまま使い**、生成の手順だけを変えて、ステップ数を減らす。

DDIM の更新は、予測した $$\hat{x}_0$$ と予測したノイズ $$\epsilon_\theta$$ を、1つ前の時刻の係数で混ぜ直す形をしている（DDIM の論文は DDPM の $$\bar{\alpha}_t$$ を $$\alpha_t$$ と書いているので、ここでは DDPM の記号に直してある）。

$$x_{t-1} = \sqrt{\bar{\alpha}_{t-1}}\;\hat{x}_0 + \sqrt{1-\bar{\alpha}_{t-1}-\sigma_t^2}\;\epsilon_\theta(x_t, t) + \sigma_t z$$

- 分散を $$\sigma_t^2 = \tilde{\beta}_t$$ とすると、DDPM の更新式（分散に $$\tilde{\beta}_t$$ を使う場合）と一致する
- 分散を 0（$$\sigma_t = 0$$）とすると、乱数を足さない決定的な更新になる。$$x_T$$ を決めれば、できる画像が1つに決まる

この式は、$$t-1$$ の代わりに、もっと離れた時刻へ進む形でも使える。時刻を 1000 個すべてたどらず、間引いた数十個だけをたどれば、その分だけ速くなる。DDIM の論文は、DDPM より 10 倍から 50 倍速く、高品質な画像を生成できると報告している。

決定的な場合の DDIM は、ある常微分方程式（ODE）をオイラー法で解いていることにあたる。生成を「微分方程式を数値的に解くこと」と見ると、解き方（ソルバー）を替えることで、精度とステップ数のつりあいを変えられる。画像生成ツールで選べるサンプラー（スケジューラ）の Euler、Heun、LMS、DPM-Solver などは、この解き方の違いである。Euler a の a は ancestral の略で、途中で乱数を足す方式を指す。

## 数値例 1次元の拡散モデル {#example}

ここまでの式を、1次元の小さな例で確かめる。データの分布を、平均 2、標準偏差 0.5 のガウス分布とする。「画像」が数値1個になっただけで、手順は同じである。

データがガウス分布のときは、最適なノイズの予測 $$\mathbb{E}[\epsilon \mid x_t]$$ が $$x_t$$ の1次式になる。そこで、ニューラルネットの代わりに、時刻ごとの1次式 $$\epsilon_\theta(x_t, t) = a_t x_t + b_t$$ を使い、二乗誤差の最小化は最小二乗法で行う。

```python
import numpy as np

rng = np.random.default_rng(0)

# ノイズスケジュール（DDPM 論文の設定）。配列の添字 t-1 が時刻 t に対応する
T = 1000
beta = np.linspace(1e-4, 0.02, T)
alpha = 1 - beta
abar = np.cumprod(alpha)

# データ分布: 平均 2、標準偏差 0.5 の 1 次元ガウス分布
def sample_data(n):
    return 2.0 + 0.5 * rng.standard_normal(n)

# 学習: 時刻ごとに eps_theta(x_t, t) = a_t * x_t + b_t を最小二乗で当てはめる
a = np.zeros(T)
b = np.zeros(T)
for t in range(1, T + 1):
    x0 = sample_data(20000)
    eps = rng.standard_normal(20000)
    xt = np.sqrt(abar[t-1]) * x0 + np.sqrt(1 - abar[t-1]) * eps   # 閉形式で x_t を作る
    a[t-1], b[t-1] = np.polyfit(xt, eps, 1)                       # 二乗誤差を最小化

def eps_theta(x, t):
    return a[t-1] * x + b[t-1]

# 生成（DDPM）
x = rng.standard_normal(100000)                 # x_T
for t in range(T, 0, -1):
    z = rng.standard_normal(x.size) if t > 1 else 0.0
    mean = (x - beta[t-1] / np.sqrt(1 - abar[t-1]) * eps_theta(x, t)) / np.sqrt(alpha[t-1])
    x = mean + np.sqrt(beta[t-1]) * z           # sigma_t^2 = beta_t
print(x.mean(), x.std())

# 生成（DDIM、sigma_t = 0、50 ステップ）
ts = np.linspace(T, 1, 50).round().astype(int)
x = rng.standard_normal(100000)
for i, t in enumerate(ts):
    abar_prev = abar[ts[i+1]-1] if i + 1 < len(ts) else 1.0
    e = eps_theta(x, t)
    x0_hat = (x - np.sqrt(1 - abar[t-1]) * e) / np.sqrt(abar[t-1])
    x = np.sqrt(abar_prev) * x0_hat + np.sqrt(1 - abar_prev) * e
print(x.mean(), x.std())
```

実行結果は次のとおり。標準ガウス分布（平均 0、標準偏差 1）から取った乱数が、データの分布（平均 2、標準偏差 0.5）に変換されている。

| 生成の方法 | ネットワークの実行回数 | 平均 | 標準偏差 |
|---|---|---|---|
| DDPM | 1000 | 2.001 | 0.500 |
| DDIM（乱数なし） | 50 | 1.996 | 0.471 |

DDIM はステップを 20 分の 1 に減らしても平均をほぼ再現するが、標準偏差は少し小さくなる。ステップを粗くしたことによる誤差である。

学習で得られた係数は、理論値と一致する。$$x_t$$ の分布は平均 $$m_t = 2\sqrt{\bar{\alpha}_t}$$、分散 $$v_t = 0.25\,\bar{\alpha}_t + (1-\bar{\alpha}_t)$$ のガウス分布で、そのスコアは $$-(x_t - m_t)/v_t$$ である。[スコアとの関係](#score)から、最適な予測は $$\epsilon^{*} = \sqrt{1-\bar{\alpha}_t}\,(x_t - m_t)/v_t$$ となる。$$t = 400$$ では $$a_t = 1.051$$、$$b_t = -0.929$$ で、最小二乗法の結果もこの値になる。

## ノイズ予測ネットワーク U-Net {#unet}

### 拡散モデルの本体は確率過程で、U-Net はその部品

ここまでの話に、ネットワークの構造は出てこなかった。拡散モデルの本体は「ノイズを足す過程と、その逆を学習する」という確率の枠組みで、$$\epsilon_\theta$$ にどんなネットワークを使うかは別の選択である。

拡散モデルの最初の論文（Sohl-Dickstein ら、2015年）は U-Net を使っていない。画像の実験では、複数の解像度で畳み込みを行う独自のネットワークを使った。U-Net を使ったのは DDPM（2020年）で、それ以降、画像の拡散モデルの標準的な構成になった。

### U-Net とは

U-Net は、Ronneberger、Fischer、Brox が2015年に発表した、医用画像の**セグメンテーション**のためのネットワークである。セグメンテーションは、画素の1つ1つにラベル（細胞か背景か、など）を付ける課題で、入力と同じ大きさの出力が要る。

![U-Net の形](img/15-diffusion-unet.svg)

構造は [CNN](02-cnn.html#conv) の組み合わせで、次の3つからなる。

- **縮小する経路**: 畳み込みとダウンサンプリングを繰り返し、解像度を下げていく。解像度が下がると、1つの値が画像の広い範囲を見ることになり、全体の文脈を捉えられる
- **拡大する経路**: アップサンプリングで解像度を元に戻していく
- **スキップ接続**: 縮小する経路の途中の特徴を、同じ解像度の拡大側へ直接渡す。いったん小さく圧縮すると細かい位置の情報が失われるので、それを補う

U-Net の論文は、縮小する経路で文脈を捉え、対称な拡大する経路で正確な位置を決める、と説明している。

### なぜ拡散モデルに合うのか

ノイズの予測は、画像を入れて、同じ大きさの配列（画素ごとのノイズ）を出す問題である。画像1枚からラベル1個を出す分類とは形が違い、画素ごとに出力するセグメンテーションと同じ形をしている。U-Net は、この「画像から同じ大きさの画像へ」の変換のために作られたネットワークなので、そのまま使える。そして、ノイズを正しく見分けるには、全体の構図（どこに何があるか）と、輪郭や質感などの細部の両方が要る。縮小する経路とスキップ接続が、その両方を扱う。

DDPM の U-Net は畳み込みだけでできているのではなく、解像度 16×16 の層に [Self-Attention](05-self-attention-transformer.html#self-attention) を入れている。

### 時刻の入れ方

ネットワークには、$$x_t$$ のほかに時刻 $$t$$ も入力する。どれだけノイズが乗っているかによって、取り除くべき量が違うからである。DDPM は、$$t$$ を Transformer の[位置エンコーディング](05-self-attention-transformer.html#positional-encoding)と同じ sin と cos の式でベクトルにし、U-Net の各ブロックに足し込む。

$$\mathrm{emb}(t)_{2i} = \sin\left(\frac{t}{10000^{2i/d}}\right), \qquad \mathrm{emb}(t)_{2i+1} = \cos\left(\frac{t}{10000^{2i/d}}\right)$$

Transformer では「系列の中の何番目か」を表していた式を、ここでは「ノイズを足す過程の何ステップ目か」を表すのに使っている。同じ1つのネットワークが、全部の時刻のノイズ予測を受け持つ。

## テキストで条件を付ける {#conditioning}

### テキストエンコーダ

文章から画像を作るモデルでは、プロンプトをテキストエンコーダでベクトルの列に変換し、ノイズ予測ネットワークに条件として渡す。

$$c = \mathrm{TextEncoder}(\text{プロンプト}), \qquad \epsilon_\theta(x_t, t, c)$$

条件 $$c$$ は、文全体を1本にまとめたベクトルではなく、トークンごとのベクトルを並べた列である。ネットワークは、ノイズの乗った画像 $$x_t$$、時刻 $$t$$、条件 $$c$$ の3つを見てノイズを予測する。学習データは、画像と説明文の組である。

Stable Diffusion v1 は、テキストエンコーダとして CLIP のテキスト側（ViT-L/14 のモデル）を、重みを固定したまま使う。CLIP は、画像と文章を同じ空間のベクトルに変換するように学習したモデルである（[マルチモーダル学習](14-multimodal.html#clip)）。

### Cross-Attention {#cross-attention}

テキストの条件は、**Cross-Attention** でネットワークに入れる。仕組みは、翻訳用の Transformer で Decoder が Encoder の出力を参照するときの [Cross-Attention](06-transformer-encoder-decoder.html#cross-attention) と同じで、Query を画像側から、Key と Value をテキスト側から作る。

$$Q = H W_Q, \qquad K = C W_K, \qquad V = C W_V$$

$$\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\left(\frac{Q K^\top}{\sqrt{d}}\right) V$$

- 行列 $$H$$ は U-Net の途中の特徴マップを、位置ごとのベクトルの列に並べ直したもの（行の数が位置の数）
- 行列 $$C$$ はテキストエンコーダの出力（行の数がトークンの数）

Self-Attention は $$Q, K, V$$ をすべて同じ列から作る。Cross-Attention では、画像の各位置が Query になり、プロンプトのどのトークンをどれだけ参照するかを softmax の重みで決め、その重みでテキスト側の Value を足し合わせて受け取る。画像のある位置は「赤」「車」のトークンを強く参照し、別の位置は「青」「空」を参照する、ということが仕組みのうえで可能になる。実際の重みが、単語ごとにきれいに分かれるとは限らない。

### Classifier-Free Guidance {#cfg}

画像生成ツールの「CFG scale」（guidance scale）は、**Classifier-Free Guidance**（Ho と Salimans、2022年）の強さである。

学習のとき、一定の確率で条件を「空」$$\varnothing$$ に差し替える（Stable Diffusion v1 の v1-3 以降のチェックポイントでは 10%）。こうすると、1つのネットワークが、条件付きの予測 $$\epsilon_\theta(x_t, t, c)$$ と条件なしの予測 $$\epsilon_\theta(x_t, t, \varnothing)$$ の両方を出せるようになる。生成のときは、各ステップで両方を計算し、その差を $$s$$ 倍に引き伸ばしたものを予測として使う。

$$\tilde{\epsilon} = \epsilon_\theta(x_t, t, \varnothing) + s\,\big(\epsilon_\theta(x_t, t, c) - \epsilon_\theta(x_t, t, \varnothing)\big)$$

- 強さが $$s = 0$$ なら条件なしの生成、$$s = 1$$ なら普通の条件付きの生成
- 強さが $$s > 1$$ のとき、条件なしの予測から条件付きの予測へ向かう差を、行き過ぎるところまで伸ばす

原論文は重みを $$w$$ として $$\tilde{\epsilon} = (1+w)\,\epsilon_\theta(x_t, t, c) - w\,\epsilon_\theta(x_t, t, \varnothing)$$ と書いている。$$s = 1 + w$$ と置けば同じ式である。Hugging Face の diffusers ライブラリの `guidance_scale` は $$s$$ にあたり、Stable Diffusion のパイプラインの既定値は 7.5 である。

この式の意味は、[スコア](#score)で見ると分かる。ノイズの予測はスコアの $$-\sqrt{1-\bar{\alpha}_t}$$ 倍なので、上の式はスコアの式に直せる。ベイズの定理から $$\log p(x_t \mid c) - \log p(x_t) = \log p(c \mid x_t) - \log p(c)$$ なので、

$$\nabla_{x_t} \log p(x_t) + s\,\big(\nabla_{x_t} \log p(x_t \mid c) - \nabla_{x_t} \log p(x_t)\big) = \nabla_{x_t} \log p(x_t) + s\,\nabla_{x_t} \log p(c \mid x_t)$$

右辺の第2項は、「この画像はプロンプト $$c$$ に当てはまる」という確率が上がる方向である。CFG は、画像らしくなる方向に、プロンプトに当てはまる方向を $$s$$ 倍して加えている。名前の classifier-free は、この $$p(c \mid x_t)$$ を判定する分類器を別に用意せず、条件付きと条件なしの予測の差で代用することから来ている。

強さ $$s$$ を大きくすると、プロンプトへの従い方が強くなる一方で、生成される画像の多様性が減る。原論文は、これを品質と多様性の引き換えとして報告している。diffusers の説明も、値を上げるとプロンプトに近い画像になる代わりに画質が下がる、としている。

1次元の例で確かめる。条件が2種類あり、条件 A のデータは平均 2、条件 B のデータは平均 −2（どちらも標準偏差 0.5）で、半々に混ざっているとする。条件なしの分布は2つの山を持つ。条件 A を指定し、$$s$$ を変えて DDPM で生成した結果は次のとおり（ノイズの予測には、式で求まる最適な予測を使った）。

| s | 平均 | 標準偏差 | 0 より大きい割合 |
|---|---|---|---|
| 0（条件なし） | 0.00 | 2.06 | 50% |
| 1（条件付き） | 2.00 | 0.50 | 100% |
| 3 | 2.12 | 0.48 | 100% |
| 7.5 | 2.19 | 0.48 | 100% |

強さが $$s = 1$$ のとき、条件 A の分布がそのまま再現される。$$s$$ を上げると、平均が 2 を超えて、もう一方の山から遠ざかる側へずれ、ばらつきは少し小さくなる。CFG を強くするほど、生成されるものは条件 A の本来の分布から外れ、「条件 B らしくない」側へ誇張される。

## Latent Diffusion と Stable Diffusion {#latent}

### 潜在空間で拡散する

Stable Diffusion のもとになった **Latent Diffusion**（Rombach ら、2021年12月）の要点は、拡散を画素の空間ではなく、圧縮した**潜在空間**（latent space）で行うことである。

手順は次のとおり。

1. あらかじめ、画像 $$x$$ を小さな配列 $$z$$ に圧縮するエンコーダ $$E$$ と、$$z$$ から画像を復元するデコーダ $$D$$ を学習しておく
2. 拡散モデルの学習では、画像を $$z_0 = E(x_0)$$ に変換し、$$z$$ に対してこれまでと同じことをする
3. 生成では、ノイズ $$z_T$$ から始めて $$z_0$$ まで戻し、最後に1回だけデコーダを通して画像にする

$$z_t = \sqrt{\bar{\alpha}_t}\,z_0 + \sqrt{1-\bar{\alpha}_t}\,\epsilon, \qquad L = \mathbb{E}\Big[\big\lVert \epsilon - \epsilon_\theta(z_t, t, c) \big\rVert^2\Big], \qquad \hat{x}_0 = D(\hat{z}_0)$$

![Stable Diffusion の生成時の構成](img/15-diffusion-latent.svg)

Stable Diffusion v1 では、縦横をそれぞれ 8 分の 1 にし、チャネルを 4 にする。512×512 の画像の場合、

$$512 \times 512 \times 3 = 786{,}432 \quad \to \quad 64 \times 64 \times 4 = 16{,}384$$

で、値の数は 48 分の 1 になる。ノイズ予測ネットワークは生成のたびに何十回も実行するので、扱う配列が小さいことが、学習と生成の計算量を大きく減らす。

Latent Diffusion の論文は、この圧縮を「知覚的な圧縮」と呼んでいる。画像の情報の多くは、人の目にはほとんど分からない細かな成分に使われている。それを最初の段階で取り除いておき、拡散モデルには、画像の意味や構成にあたる部分だけを学習させる、という分担である。細かな成分を捨てて圧縮する点は [JPEG](02-cnn.html#jpeg) と同じだが、JPEG が決まった変換（DCT）を使うのに対し、こちらは変換そのものをデータから学習する。

### オートエンコーダと VAE {#vae}

この圧縮と復元の部品は VAE と呼ばれている。もとになる考え方を順に見る。

**オートエンコーダ**（autoencoder）は、入力を小さな表現に圧縮するエンコーダと、そこから入力を復元するデコーダを組にして、復元したものが入力に近づくように学習するネットワークである。

$$z = \mathrm{Encoder}(x), \qquad \hat{x} = \mathrm{Decoder}(z), \qquad \hat{x} \approx x$$

これだけでは、$$z$$ は圧縮した表現にすぎない。適当に選んだ $$z$$ をデコーダに入れても、まともな画像になる保証はない。学習データを圧縮した点のまわり以外で、デコーダが何を出すかは決まっていないからである。

**VAE**（Variational Autoencoder、変分オートエンコーダ。Kingma と Welling、2013年）は、これを生成モデルにしたものである。エンコーダは1つの点ではなく、$$z$$ の分布を出す。

$$q_\phi(z \mid x) = \mathcal{N}\big(z;\ \mu_\phi(x),\ \sigma_\phi(x)^2 I\big)$$

エンコーダが出すのは平均 $$\mu_\phi(x)$$ と分散 $$\sigma_\phi(x)^2$$ で、そこから $$z$$ を1つ取り出してデコーダ $$p_\theta(x \mid z)$$ に渡す。学習では、次の量（ELBO、変分下限）を最大にする。

$$\mathcal{L}(\theta, \phi; x) = \mathbb{E}_{q_\phi(z \mid x)}\big[\log p_\theta(x \mid z)\big] - D_{\mathrm{KL}}\big(q_\phi(z \mid x)\ \Vert\ p(z)\big)$$

- 第1項は再構成。$$z$$ から元の $$x$$ を復元できるようにする
- 第2項は正則化。エンコーダが出す分布を、事前分布 $$p(z) = \mathcal{N}(0, I)$$ に近づける

第2項があるので、エンコーダが出す分布は標準ガウス分布から大きく離れない。そのため、生成のときは $$z \sim \mathcal{N}(0, I)$$ を取ってデコーダに通せば、新しい画像が得られる。

[拡散モデルの損失](#training)も、同じ変分下限から導かれたものだった。拡散モデルは、潜在変数が $$x_1, \dots, x_T$$ と何段もあり、エンコーダにあたる前向き過程を学習せずに固定した VAE と見ることができる。

### Stable Diffusion での VAE の役割

Stable Diffusion の VAE は、画像を生成する本体ではなく、画像と潜在表現を行き来する変換器として使われている。新しい $$z$$ を作るのは拡散モデルで、VAE のデコーダは、できあがった $$z_0$$ を画像に直すだけである。

そのため、Latent Diffusion の論文で使われているオートエンコーダは、上の標準的な VAE とは学習の仕方が違う。KL の項はごく弱くしか掛けず（論文の表現では slight KL-penalty）、再構成の側には、画素ごとの誤差だけに頼るとぼやけた復元になるのを避けるために、知覚的な損失と敵対的な損失（本物の画像と見分けがつかないようにする損失）を使っている。潜在表現を標準ガウス分布に揃えることより、細部まできれいに復元できることを優先した設計である。

### 部品のまとめ

Stable Diffusion v1 は、別々に生まれた部品の組み合わせである。

| 部品 | もともとの目的 | Stable Diffusion での役割 |
|---|---|---|
| 拡散モデル（2015年、DDPM は2020年） | データにノイズを足す過程の逆を学ぶ生成モデル | ノイズから潜在表現を生成する本体 |
| U-Net（2015年） | 医用画像のセグメンテーション | ノイズ予測ネットワーク |
| VAE（2013年） | 潜在変数を持つ生成モデル | 画像と潜在表現の間の圧縮と復元 |
| テキストエンコーダ（CLIP） | 画像と文章の対応の学習 | プロンプトを条件のベクトル列にする |

実際にライブラリから使うときに現れる部品も、この対応で読める。diffusers の Stable Diffusion のパイプラインは、`vae`、`text_encoder`、`tokenizer`、`unet`、`scheduler` を部品として持つ。`scheduler` は[サンプラー](#ddim)（ノイズスケジュールと更新式）で、ネットワークの重みとは独立に取り替えられる。呼び出すときの `num_inference_steps` は生成のステップ数、`guidance_scale` は [CFG](#cfg) の $$s$$、乱数生成器（seed）は出発点の $$z_T$$ を決める。

## Transformer 型の拡散モデル {#dit}

ノイズ予測ネットワークを、U-Net から Transformer に置き換える流れがある（会話は2026年5月時点。その後も変わりうる）。

**DiT**（Diffusion Transformer。Peebles と Xie、2022年12月）は、Latent Diffusion の U-Net を Transformer に置き換えた。潜在表現 $$z_t$$ を小さなパッチに区切り、パッチ1つを1トークンとして Transformer に入れる。画像をパッチの列として扱うのは、画像認識の Transformer である [ViT](14-multimodal.html#vit) と同じである。

$$z_t \ \to\ (\text{パッチ}_1, \dots, \text{パッチ}_n) \ \to\ \text{Transformer} \ \to\ \text{パッチごとのノイズの予測}$$

論文の実験は ImageNet のクラスを条件にしたもので、時刻とクラスは、正規化層のパラメータを通してネットワークに入れている。論文は、U-Net が持つ構造上の前提は拡散モデルの性能に不可欠ではない、と結論している。

文章から画像を作るモデルでも、Transformer 型が使われている。

| モデル | テキスト条件の入れ方 | 公開されている情報 |
|---|---|---|
| PixArt-α（2023年） | DiT に Cross-Attention を加えて入れる | 論文 |
| Stable Diffusion 3（2024年） | テキストのトークンと画像のパッチを1本の列につなぎ、まとめて Attention を計算する（MMDiT）。重みはテキスト用と画像用で別に持つ | 論文、Stability AI の発表 |
| FLUX.1（2024年8月） | 前半のブロックは Stable Diffusion 3 と同じく、テキストと画像で重みを分けて Attention だけをまとめて計算する。後半のブロックは、1本につないだ列を同じ重みで処理する。全体で 12B パラメータ | Black Forest Labs の発表、FLUX.1 Kontext の論文（2025年6月） |

Stable Diffusion 3 と FLUX.1 は、学習の定式化も DDPM と違う。Stable Diffusion 3 は **rectified flow**（flow matching の一種）を使う。データとノイズを直線で結び、

$$z_t = (1-t)\,x_0 + t\,\epsilon, \qquad t \in [0, 1]$$

ネットワークには、ノイズそのものではなく、この直線に沿って動く速度を予測させる。生成は、その速度に従う常微分方程式を、ノイズの側からデータの側へ解くことで行う。「データとノイズの間をつなぐ経路を決め、ノイズからデータへ戻る向きをネットワークに学習させ、少しずつ進める」という骨組みは、拡散モデルと共通である。Black Forest Labs は、flow matching を「拡散を特別な場合として含む一般的な方法」と説明している。

## 系譜 {#history}

「データを少しずつ壊し、その逆を学ぶ」という発想は、何もないところから出てきたわけではない。[Transformer](05-self-attention-transformer.html#background) が RNN、LSTM、[Bahdanau の Attention](04-gru.html) の積み重ねの上に出てきたのと同じように、拡散モデルにも系譜がある。ただし一本道ではなく、2つの流れが2020年前後に合流した形をしている。

| 年 | 出来事 |
|---|---|
| 2005 | Hyvärinen が score matching を発表。正規化定数を計算せずに、スコアを通して確率モデルを学習する方法 |
| 2011 | Vincent が、ノイズ除去オートエンコーダの学習と score matching が結び付くことを示す（denoising score matching） |
| 2013 | Kingma と Welling が VAE を発表 |
| 2015 | Sohl-Dickstein らが拡散モデルを発表（Deep Unsupervised Learning using Nonequilibrium Thermodynamics）。同じ年に Ronneberger らが U-Net を発表 |
| 2019 | Song と Ermon が、ノイズの大きさごとにスコアを学習し、ランジュバン動力学で生成するモデルを発表 |
| 2020 | Ho らが DDPM を発表（6月）。Song, Meng, Ermon が DDIM を発表（10月）。Song, Sohl-Dickstein らが、2つの流れを確率微分方程式（SDE）で統一する論文を発表（11月） |
| 2021 | Rombach らが Latent Diffusion を発表（12月） |
| 2022 | Stable Diffusion が一般に公開される（8月22日）。Ho と Salimans の Classifier-Free Guidance、Peebles と Xie の DiT |

### 流れ1 統計物理から来た拡散モデル

2015年の Sohl-Dickstein らの論文は、題名のとおり非平衡熱力学（統計物理）から着想を得ている。データの分布の構造を、前向きの拡散過程で少しずつ、ゆっくり壊し、その逆向きの過程を学習して構造を復元する。論文は、マルコフ連鎖で分布を少しずつ別の分布へ移すという考えを、非平衡統計物理（Jarzynski 等式）と、それに対応する機械学習の手法（annealed importance sampling）から取ったと述べている。逆向きをガウス分布で表せる根拠は、「1ステップが小さければ、拡散の逆向きも前向きと同じ形になる」という拡散過程の性質（Feller、1949年）である。

この定式化のよいところは2つある。前向き過程を固定してしまうので、学習するのは逆向きだけでよい。そして、逆向きの1ステップは単純なガウス分布で表せるので、複雑な分布を一度に表す必要がない。[前の節](#reverse)で見たとおりである。

ただし、この時点では高品質な画像を生成できることは示されていなかった。DDPM の論文も、それまでの拡散モデルについてそう述べている。

### 流れ2 スコアを学習する生成モデル

もう1つの流れは、[スコア](#score) $$\nabla_x \log p(x)$$ を学習する方法である。出発点には、確率を「エネルギー」で表すモデル（Energy-Based Model）がある。

$$p_\theta(x) = \frac{\exp(-E_\theta(x))}{Z_\theta}, \qquad Z_\theta = \int \exp(-E_\theta(x))\,dx$$

エネルギー $$E_\theta(x)$$ が低いほど確率が高い。問題は正規化定数 $$Z_\theta$$ で、画像のような高次元のデータでは、この積分は計算できない。ところが、スコアをとると $$Z_\theta$$ が消える。$$\log p_\theta(x) = -E_\theta(x) - \log Z_\theta$$ で、$$\log Z_\theta$$ は $$x$$ によらないからである。

$$\nabla_x \log p_\theta(x) = -\nabla_x E_\theta(x)$$

確率そのものではなくスコアを学習すれば、正規化定数を避けられる。これが score matching の考え方である。

スコアが分かれば、**ランジュバン動力学**（Langevin dynamics）でサンプルを作れる。適当な点から始めて、スコアの方向に少し動かし、ノイズを少し足すことを繰り返す。

$$x_{k+1} = x_k + \eta\,\nabla_x \log p(x_k) + \sqrt{2\eta}\,z_k, \qquad z_k \sim \mathcal{N}(0, I)$$

刻み幅 $$\eta$$ を小さくして十分に繰り返すと、$$x_k$$ の分布は $$p(x)$$ に近づく。

スコアを学習する方法として、ノイズ除去が使える。**ノイズ除去オートエンコーダ**（denoising autoencoder）は、データ $$x$$ にノイズを足した $$\tilde{x} = x + \sigma\epsilon$$ から、元の $$x$$ を復元するように学習する。二乗誤差で学習すると、最適な復元は条件付き平均 $$\mathbb{E}[x \mid \tilde{x}]$$ になり、これはノイズを足したデータの分布 $$p_\sigma$$ のスコアで書ける。

$$\mathbb{E}[x \mid \tilde{x}] = \tilde{x} + \sigma^2\,\nabla_{\tilde{x}} \log p_\sigma(\tilde{x})$$

「ノイズを取り除く向き」がスコアになっている。拡散モデルの[ノイズ予測とスコアの関係](#score)は、これと同じものである。

2019年の Song と Ermon のモデルは、これらを組み合わせた。大きさの違う何段階ものノイズをデータに足し、それぞれのノイズの大きさでのスコアを1つのネットワークで学習する。生成では、ノイズの大きい段階から小さい段階へ順に、ランジュバン動力学を実行する。

### 合流

2020年の DDPM は、流れ1の拡散モデルを、高品質な画像を生成できるところまで引き上げた。条件なしの CIFAR-10 の生成で FID 3.17 を記録し、論文はこれを当時の最良の値としている。この論文は同時に、流れ2との関係を示した。拡散モデルの変分下限を[ノイズの予測で書き直す](#training)と、複数のノイズの大きさにわたる denoising score matching と同じ形になり、[生成の更新式](#sampling)はランジュバン動力学に似た形になる。

同じ年の Song, Sohl-Dickstein らの論文は、ノイズを足す過程を連続時間の確率微分方程式として書き、その逆向きの方程式がスコアだけで決まることを使って、2つの流れを1つの枠組みにまとめた。同じ分布を生成する常微分方程式があることも示しており、[DDIM](#ddim) や各種のサンプラーはこの見方につながる。

まとめると、拡散モデルは次のものが合わさってできている。

- 高次元の分布を一度に表すのをやめ、小さなステップの連鎖に分ける（統計物理のマルコフ連鎖）
- ノイズを取り除く学習が、データらしくなる方向（スコア）の学習になる（denoising score matching）
- スコアに従って少しずつ動かせば、その分布からサンプルを作れる（ランジュバン動力学）

Transformer が系列の処理を Attention に帰着させたように、拡散モデルは生成をノイズ除去の連鎖に帰着させた。

## どこまで遡って学ぶか {#scope}

Transformer の設計は「RNN の欠点をどう解決したか」として理解できるので、RNN から順に遡ることに意味があった。拡散モデルは事情が違い、系譜の上流（Energy-Based Model、score matching の導出、非平衡熱力学、確率微分方程式の理論）を知らなくても、仕組みと設計の意図は理解できる。押さえるべきなのは、次の問いに答えられることである。

| 問い | このページの節 |
|---|---|
| なぜ一度に生成せず、ノイズ除去を繰り返すのか | [逆向き過程と事後分布](#reverse) |
| なぜノイズの予測で学習できるのか | [学習](#training) |
| なぜ U-Net なのか | [U-Net](#unet) |
| なぜ潜在空間で行うのか | [Latent Diffusion](#latent) |
| プロンプトはどこでどう効くのか | [テキストで条件を付ける](#conditioning) |

系譜の上流からは、「スコアは確率密度の対数の勾配で、データらしくなる方向を表す」「ノイズ除去はその方向を学んでいる」の2点を押さえておけば足りる。
