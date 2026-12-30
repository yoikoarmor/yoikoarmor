# Forge向けプロンプト生成拡張

[← 代表作](../README.md#代表作) · [公開実装](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [使い方](https://note.com/yoikoarmor/n/nfa682c31e319)

画像の構図は決めていて、背景の描写だけを試したい。そんなとき、指定を毎回書き直さずに案を見比べられるよう、ForgeとForge Neoに候補選択の操作を組み込みました。

## 画像を作る前に候補を選ぶ

1. 元のPositiveとNegativeを入力し、生成する候補数を決めます。
2. **Preview Candidates** で、1回のLLM推論から得た複数の候補を見比べます。
3. **Candidate** で使いたい案を固定します。選んだ候補を元のPositiveに組み合わせ、Negativeも保持して画像生成に渡します。

## AIハーネスの設計

QwenとLoRAが提案した文を、Forgeの画像生成に渡すまでの処理を設計しました。元の指定を残し、どの候補を反映するかを利用者が決められるようにしています。

| 場面 | 拡張側の処理 |
| --- | --- |
| 複数の案を試したい | 1回の推論で複数候補を生成し、画像生成の前に一覧で表示する |
| 同じ文で画像設定を比較したい | 選択した候補を固定し、元のPositiveと合成する。Negativeも引き継ぐ |
| GPUの空き容量が変わる | 4bitとBF16＋LoRAのマージを切り替える |

自動高速化に失敗したときは、元の読み込み方式に戻します。診断ログから、どの方式で実行したかを確認できます。

## 配布物

- [LoRA](https://huggingface.co/yoikoarmor/yoiko-Qwen3.5-9B-lora) — ベースモデルに追加する重み。
- [GGUF](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF) — ローカル推論用に量子化したモデル。モデルカードに比較条件と結果を掲載。
