# Forge向けプロンプト生成拡張

[← ポートフォリオ](../README.md) · [GitHub](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [導入記事](https://note.com/yoikoarmor/n/nfa682c31e319)

LLMへの依頼文と、画像生成に使う固定プロンプトを別々の欄で管理するForge拡張です。

## 候補を比べてから画像を作る

1. **Gen Prompt** に依頼を書き、固定する文を **Prompt (Optional)** に入れます。
2. **LLM Candidate Count** で候補数を指定し、**Preview Candidates** で1回の推論から得た案を見比べます。
3. **Candidate** で1件を固定します。選んだ文と元のプロンプトを組み合わせます。除外する要素を記したNegativeはそのまま使います。

## 候補の管理とGPUメモリの使い分け

候補を作るLLMと画像生成モデルが同じGPUを使うため、設定に合わせてモデルの読み込み方式や配置を切り替えます。

| 場面 | 実装した動作 |
| --- | --- |
| VRAMに余裕がある | Qwen3.5-9Bで、LoRAの重みをBF16のベースモデルに統合して推論する |
| 4bitモード | 4bitでモデルを読み込む。設定によって画像生成モデルを一時的にメインメモリへ移す |
| 自動最適化に失敗した | 元の読み込み方式に戻し、選択した方式と切り替えの理由をログに残す |

[実装と設定項目](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [プロンプト生成モデルの学習](prompt-model.md)
