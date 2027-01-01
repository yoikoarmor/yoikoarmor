# Forge向けプロンプト生成拡張

[← ポートフォリオ](../README.md) · [GitHub](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [紹介記事(導入手順)](https://note.com/yoikoarmor/n/nfa682c31e319)

LLMへの依頼文と、画像生成に使う固定プロンプトを別々の欄で管理するForge拡張です。

## 公開したバージョンと対応モデル

高校時代の第1版は独立したアプリでした。Forge拡張では、画像を作る画面の中で候補を選び、もとの指定と組み合わせられるようにしました。

| Forge拡張の更新 | 使えるようにしたもの |
| --- | --- |
| [v0.2.0-beta.1](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko/releases/tag/v0.2.0-beta.1) | Qwen2.5-7B-Instructと、そのモデル向けのLoRAを自動で取得する機能 |
| [GGUF対応](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko/commit/e86695a) | [第2版のQwen3.5-9B](https://huggingface.co/yoikoarmor/yoiko-img-prompt-gen-qwen3.5-9b-Q4_K_M) などをGGUF形式で読み込む機能 |
| [第7案の設定を追加](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko/commit/63370b9) | [第3版の公開モデル](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF) を選択するための設定 |

[プロンプト生成モデルの開発記録](prompt-model.md)では、高校時代のアプリから第3版まで、どのように学習データを増やしたかをまとめています。

## 依頼文から画像を作るまで

![Forgeの処理の流れ。日本語の依頼からLLMが候補を作り、人が1件を選ぶと、画像生成モデルが選択した内容を使って描画する](../assets/diagrams/forge-pipeline.png)

「夕暮れの港」と入力し、[プロンプト生成LLM](prompt-model.md) から灯台を描く案と漁船を描く案が返ったとします。図のオレンジの枠は、ユーザーが選んだ候補です。ここで初めて、画像生成に使う文が決まります。

選んだ候補と固定文を合わせ、除外したい要素（Negative）はそのままForgeに渡します。例えば [yoiko_style_model](style-model.md) を選んでいる場合、そのチェックポイントで画像を作ります。図の港は説明用のイラストです。

## 候補を比べてから画像を作る

1. **Gen Prompt** に依頼を書き、固定する文を **Prompt (Optional)** に入れます。
2. **LLM Candidate Count** で候補数を指定し、**Preview Candidates** で1回の推論から得た案を見比べます。
3. **Candidate** で1件を固定します。選んだ文と元のプロンプトを組み合わせます。除外する要素を記したNegativeはそのまま使います。

例えば固定欄に `wide shot` と書き、候補に `harbor at sunset, lighthouse` を選ぶと、画角の指定を残したまま港と灯台を指定できます。候補の選択を固定しても、画像生成時のシードを変えると絵は変わります。

## 候補の管理とGPUメモリの使い分け

候補を作るLLMと画像生成モデルが同じGPUを使うため、設定に合わせてモデルの読み込み方式や配置を切り替えます。

| 場面 | 実装した動作 |
| --- | --- |
| VRAMに余裕がある | Qwen3.5-9Bで、LoRAの重みをBF16のベースモデルに統合して推論する |
| 4bitモード | 4bitでモデルを読み込む。設定によって画像生成モデルを一時的にメインメモリへ移す |
| 自動最適化に失敗した | 元の読み込み方式に戻し、選択した方式と切り替えの理由をログに残す |

[実装と設定項目](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [プロンプト生成モデルの学習](prompt-model.md)
