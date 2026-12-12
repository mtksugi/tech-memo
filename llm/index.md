---
title: LLM 勉強ノート
lang: ja
---

# LLM 勉強ノート

> このシリーズは、ChatGPT との対話（2025年9月〜2026年9月）で学んだ内容の記録です。本文のまとめと画像は、Claude（AI）が作成したものです。

LLM（大規模言語モデル）の仕組みを、ニューラルネットの基礎から順にたどったノート。パーセプトロンから CNN、RNN を経て Transformer に至り、そのあと LLM の学習方法と応用に進む。会話の順ではなく、話題ごとに組み直してある。

リンクのない項目は、これから追加する。

## 第1部 ニューラルネットの基礎

1. [ニューラルネットの基礎 パーセプトロンと誤差逆伝播](01-neural-network-basics.html)
2. [Softmax と交差エントロピー](01-2-softmax-cross-entropy.html)
3. [CNN 畳み込みニューラルネットワーク](02-cnn.html)
4. [ResNet 残差接続と Batch Normalization](02-2-resnet.html)

## 第2部 系列モデルから Transformer へ

5. [RNN と LSTM 系列を扱うネットワークと勾配消失](03-rnn-lstm.html)
6. [GRU と Seq2Seq、Attention の登場](04-gru.html)
7. [Self-Attention と Transformer](05-self-attention-transformer.html)
8. [Transformer の Encoder / Decoder ブロック](06-transformer-encoder-decoder.html)
9. [Decoder-only モデルと RoPE](07-decoder-only-rope.html)
{: start="5"}

## 第3部 LLM の学習と調整

10. [次トークン予測](08-next-token-prediction.html)
11. [Fine-tuning SFT、LoRA、RLHF](09-fine-tuning.html)
12. [QLoRA 4 bit に量子化したモデルの上で LoRA を学習する](09-2-qlora.html)
13. [蒸留と DPO](10-distillation-dpo.html)
{: start="10"}

## 第4部 応用と発展

14. [RAG 検索で補う生成](11-rag.html)
15. [MoE と Reasoning](12-moe-reasoning.html)
16. [長文モデル設計 文脈長と、実際に使える長さ](13-long-context.html)
17. [マルチモーダル学習 ViT・CLIP と、画像を LLM に入れる仕組み](14-multimodal.html)
18. [Diffusion 系の画像生成](15-diffusion.html)
{: start="14"}

## 補足

本編の途中で出てきた話題を、別のページにまとめたもの。

- [SVM とランダムフォレスト](x-svm-random-forest.html)（ニューラルネットが下火だった時期に広く使われた手法）
