# Kaggleの参加記録

[← ポートフォリオ](../README.md) · [Kaggleプロフィール](https://www.kaggle.com/yoikoarmor)

順位は本人申告です。Pokémon TCGとBiohubは大会途中の順位、NVIDIA Nemotronは最終成績です。

## Pokémon TCG｜LSTMによる行動選択

強化学習に初めて取り組んだ大会です。対戦環境に合わせて想定する相手を選び、実験計画を立てました。大会中に一時 **上位5％** に入りました。

初期の公開Notebookでは、学習済みLSTMに盤面と履歴を入力し、ルール上選べる手から次の行動を決定します。提出ファイルの作成と対戦環境での動作確認の手順を掲載しています。

[初期の提出パイプライン](https://www.kaggle.com/code/yoikoarmor/pokemon-tcg-gen0-lstm-pipeline-ja)

## NVIDIA Nemotron｜推論過程の知識蒸留

自作データと公開データで追加学習を行い、スコアを比較しました。自作データを使った実験より、教師モデルが生成した推論例を調整して使った実験のほうが高いスコアを記録しました。

最終解法には教師モデルの推論過程を小型モデルに学習させる知識蒸留を採用し、**上位10％** に入りました。公開Notebookには既存のLoRAから教師ありの追加学習を行う手順を掲載しています。

[公開Notebook](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) · [大会のリーダーボード](https://www.kaggle.com/competitions/nvidia-nemotron-model-reasoning-challenge/leaderboard)

## Biohub｜連続画像での細胞追跡

顕微鏡の連続画像で、異なる時刻に写る同じ細胞を追跡する課題です。公開解法に自分で学習したモデルを組み合わせました。大会中に一時 **世界11位** に入りました。

[公開Notebook](https://www.kaggle.com/code/yoikoarmor/biohub-b2-frame-flow-2x2-v1-t4x2?scriptVersionId=345013544) · [大会の課題](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development)
