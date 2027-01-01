# Prompt Ledger

[← 画像生成](../README.md#1-画像生成プロンプトを作るllmとforge拡張) · [公開実装](https://github.com/yoikoarmor/prompt-ledger)

生成した画像の履歴を整理するローカルアプリです。描く内容（Positive）が同じでも、除外する内容（Negative）が大きく違う場合は、両方の組を残せます。

## コサイン類似度による重複判定

`Qwen3-Embedding-0.6B` でPositiveとNegativeを別々にベクトル化し、採用済みの各組とコサイン類似度を計算します。既定の閾値は **0.95** です。採用済みの同じ1組に対してPositiveとNegativeが両方とも閾値以上なら、重複として除外します。

| 採用済みの組との比較例 | Positive | Negative | 判定 |
| --- | ---: | ---: | --- |
| 候補Aと既存の1件目 | 0.98 | 0.91 | この組とは重複しない |
| 候補Aと既存の2件目 | 0.92 | 0.97 | この組とは重複しない |
| 候補Bと既存の1件目 | 0.96 | 0.95 | 重複 |

表の値は説明用です。候補AはPositiveとNegativeで似ている相手が異なるため残ります。Negativeが両方とも空なら類似度を1、片方だけ空なら0とします。

短いテスト文3件でCPU上の推論を確認しました。同じ組を再入力すると重複となり、Negativeだけを変えた例は別の組として残りました。

## 生成履歴での適用結果

生成画像23,957枚のうち、19,048枚からテキストを抽出できました。完全一致した9,965件と、類似度で重複と判定した1,912件を除き、**7,171件**を[プロンプト生成LLMの依頼文作成](prompt-model.md)に使いました。

日本語UI、CLI、JSON APIで判定処理を共有しています。抽出した内容と判定結果を別々に保存するため、同じ履歴を使って閾値を変えて比較できます。

[実装と判定仕様](https://github.com/yoikoarmor/prompt-ledger/blob/main/docs/STAGED_PIPELINE_JA.md) · [データ整理の記録](https://note.com/yoikoarmor/n/nd8856c29867d)
