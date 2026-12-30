# 機械学習の実験と評価

[← Portfolio](../README.md) · [Kaggle](https://www.kaggle.com/yoikoarmor)

## 取り組み

- NVIDIA Nemotron Model Reasoning Challenge: Bronze Medal
- Biohub: グラフ予測に対し、候補リンクの順位を再評価する手法と局所的な修正を検討。B2のPublic LB 0.93649（最終順位の主張ではない）。
- Pokémon TCG: 学習したLSTMで合法行動を評価し、ルールベースの処理や探索と組み合わせる実験。[公開Notebook](https://www.kaggle.com/code/yoikoarmor/pokemon-tcg-gen0-lstm-pipeline-ja)
- Name That LLM: テキストの埋め込み・分類とデータ構成を比較。自己ベストPublic LB 0.741。Publicでの改善はPrivateでの改善を保証しない。

## 実験の進め方

```mermaid
flowchart LR
  A["問題と評価指標"] --> B["固定ベースライン"]
  B --> C["仮説と実験"]
  C --> D["検証データと比較"]
  D --> E{"採用条件を満たす?"}
  E -->|Yes| F["採用・再検証"]
  E -->|No| G["失敗を記録"]
  F --> C
  G --> C
```

- データ分割・乱数・評価方法を固定して変更点を比較。
- 局所検証とコンペティションのPublic / Private LBを区別。
- 既存モデル・公開手法を利用した場合は、独自に変更した部分と分けて説明。
- 採用した実験と、上手くいかなかった実験を同じ記録に残す。

> Biohub・Name That LLMのスコアは過去の提出時点のPublic値です。個別の結果を裏づける公開可能な成果物は追加整理中です。
