# Forge向け LLMプロンプト生成拡張

[← Portfolio](../README.md) · [実装リポジトリ](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [noteの使い方](https://note.com/yoikoarmor/n/nfa682c31e319)

## 課題

画像生成AIのプロンプトを考える手間を減らしつつ、使う人の指定や選択を消さないこと。

## 構成

```mermaid
flowchart LR
  A["Gen Prompt"] --> B["Qwen + LoRA"]
  B --> C["複数候補をプレビュー"]
  C --> D["人が候補を選択"]
  E["元の Positive"] --> F["選択候補と合成"]
  D --> F
  F --> G["Forge / Neo"]
  H["元の Negative"] --> G
  G --> I["画像生成"]
```

- Qwen2.5-7B、Qwen3.5-4B / 9B用のLoRAを公開。
- 生成候補を固定し、元のPositiveとNegativeを維持する。
- GPUの余裕に応じて4bitとBF16+LoRA mergeを切り替え、高速化に失敗した場合は元の方式へ戻す。

## 結果・評価

| 項目 | 結果 |
| --- | --- |
| Qwen3.5-9B生成時間 | 約10.09秒 → 3.58秒 |
| 計測環境 | RTX 5090 / VRAM 32 GB |
| GGUFモデル | Q4_K_MをHugging Faceに公開 |
| 量子化後の限定比較 | 20入力の最初の生成トークンでTop-1一致18/20、Top-5集合一致9/20 |

時間短縮は公開README記載の実機ベンチマークであり、重みの精度とLoRAのマージ方式を変えた比較です。どちらの変更が単独で効いたか、画像生成全体が何倍速くなるかはこの測定だけでは判断できません。また、量子化の一致率は全応答や生成画像の一致を意味しません。

- [公開実装・測定](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko)
- [GGUFモデルカード・評価条件](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF#limited-next-token-comparison-20-inputs)

## 次の評価

固定入力・生成トークン上限・ウォームアップ回数を揃えた速度比較、候補の指示保持率、UIでの選択までにかかる時間を個別に測定する。
