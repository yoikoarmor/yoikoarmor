# Prompt Ledger

[← Portfolio](../README.md) · [実装リポジトリ](https://github.com/yoikoarmor/prompt-ledger)

## 課題

画像生成の履歴が増えると、似たプロンプトを探し、残すものを選ぶ作業が難しくなります。画像本体を変更せず、メタデータを比較単位にするローカルツールを開発しました。

```mermaid
flowchart TD
    A["PNG / JPEG / JSON"] --> B["メタデータを抽出"]
    B --> C["除外ルール"]
    C --> D["Positive / Negativeを別々に埋め込み"]
    D --> E["Cosine similarity"]
    E --> F["採用 / 重複 / 要確認"]
    F --> G["ローカルSQLite・採用JSON"]
```

- UI・CLI・JSON APIの判定ロジックを共有。
- PositiveとNegativeが両方とも閾値以上の場合に重複と判定。除外設定を推論前に処理。
- 抽出と比較を分け、元JSONを保持し、比較結果を別ファイルに保存。
- CPU/CUDAを選択可能。入力画像を読み取るが、画像認識・外部推論API・画像生成は行わない。

## 設計と運用上の判断

重複判定は意味の近さを推定する処理であり、ユーザーにとって同じ意図であることを保証しません。ローカルSQLiteは暗号化や他ユーザーのアクセス制御を保証しないため、その点も明記しています。

[段階処理](https://github.com/yoikoarmor/prompt-ledger/blob/main/docs/STAGED_PIPELINE_JA.md) · [抽出と比較の検証](https://github.com/yoikoarmor/prompt-ledger/blob/main/docs/EXTRACTION_COMPARISON_JA.md) · [大量入力とCUDA](https://github.com/yoikoarmor/prompt-ledger/blob/main/docs/BULK_CUDA_JA.md)
