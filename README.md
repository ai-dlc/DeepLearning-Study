# DeepLearning & NLP POC

## プロジェクト概要

TensorFlow Developer Certificate コース（C1〜C4）の課題に基づき、CNN、RNN/LSTM、NLP、時系列予測を実装した POC プロジェクト群。  
AI/ML パイプラインへの移行を目的として構築。

## 技術スタック

- **フレームワーク**: TensorFlow 2.x / Keras
- **言語**: Python 3.x (Jupyter Notebook)
- **主要技術**: CNN, Transfer Learning, LSTM, GRU, Bi-LSTM, Conv1D, Word Embedding

## 実装内容

| フェーズ | 内容 |
|---|---|
| Phase 1 | 基礎NN・CNN・画像分類 |
| Phase 2 | Data Augmentation・Transfer Learning（InceptionV3） |
| Phase 3 | NLP・Tokenizer・Embedding・感情分析・テキスト生成 |
| Phase 4 | 時系列予測・RNN・LSTM・CNN+DNN複合モデル |

## 実装ハイライト

- Phase 4: 太陽黒点データ（Sunspots）を CNN+RNN+DNN で複合モデル予測
- Phase 3: IMDB感情分析をBi-LSTM + Conv1Dで比較実験
- Phase 2: 表情（笑顔/無表情）二値分類をTransfer Learningで実装

## 注記

本リポジトリはノートブック形式の POC につきソースコードは非公開。  
