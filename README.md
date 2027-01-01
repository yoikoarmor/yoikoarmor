# yoikoarmor

AI専攻の学生です。日本語の依頼から画像生成用の英語プロンプトを提案するLLMと、候補を見比べて選べるForge拡張を開発しました。

ChatGPTをきっかけにAIに興味を持ち、画像生成モデルの調整や公開LLMの教師ありファインチューニング（SFT）に取り組んでいます。ゲームAIの開発やKaggleのコンペにも参加しています。

大学ではAIサークルを立ち上げ、メンバー同士で技術を共有しています。私自身もAIの使い方や仕組みを解説しています。

[代表作](#代表作) · [分野別の実績](#分野別の実績) · [資格](#資格) · [活動先](#活動先) · [English](#english)

## 代表作

### 1. 画像生成プロンプトを作るLLMとForge拡張

「夕暮れの港」のような日本語の依頼を、Stable Diffusion向けの英語プロンプトに変換します。自分の画像生成履歴をもとにLLMを追加学習し、Forgeの画面から使えるようにしました。 [モデルの構造](projects/prompt-model.md) · [文章から絵ができるまで](projects/forge.md)

- **データ整理**　[Prompt Ledger](projects/prompt-ledger.md) で描く内容と除外する内容を別々に比較し、生成履歴19,048件を7,171組に整理しました。 [ソースコード](https://github.com/yoikoarmor/prompt-ledger)
- **モデルの比較**　学習候補7,120件の約3分の1に `fox` が含まれていたため、学習データの構成を7通りに変えて Qwen3.5-9B を追加学習しました。3種類の依頼で計21件の画像を見比べると、「女性狐」を指定しても狐の特徴が弱まる案がありました。 [比較結果](projects/prompt-model.md) · [作例を見る](https://note.com/yoikoarmor/n/nd8856c29867d)
- **Forge拡張**　複数の候補を見比べて1件を固定し、元の構図や除外する要素の指定を残せます。GPUメモリが限られる環境向けに、画像生成モデルを一時的にメインメモリへ移す処理も実装しました。 [処理の流れとメモリ管理](projects/forge.md)

[モデルを入手（GGUF）](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF) · [Forge拡張のGitHub](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [紹介記事(導入手順)](https://note.com/yoikoarmor/n/nfa682c31e319)

### 2. オセロAI

自作のオセロAIにモンテカルロ木探索を組み込みました。同じ盤面評価モデル `C_R5` を使って、探索なしの版と比較しました。32局面で先後を入れ替えた計64局の結果、探索ありの版が **59勝5敗** でした。

GPT・Claude・Geminiとの16局は別に集計しました。自作AIは、相手にコード実行を許可した12局で6勝6敗、ツールなしのGPTとの4局で4勝0敗でした。

[ブラウザで対戦](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) · [64局の比較条件](projects/experiments.md) · [AIの構造と16局の成績](projects/reversi.md) · [棋譜と動画](https://note.com/yoikoarmor/n/n954fa4c965f3)

### 3. Kaggle｜NVIDIA Nemotron

**最終417位 / 4,185チーム（上位10％）**

自作データで追加学習した場合と、教師モデルが生成した推論例を調整して使った場合を比較しました。推論例を使ったほうがスコアが伸びたため、最終解法では小型モデルに解答までの手順を学ばせる知識蒸留を採用しました。

[最終成績](https://www.kaggle.com/yoikoarmor/competitions) · [学習Notebook](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) · [モデルの構造と推論の流れ](projects/kaggle.md#nvidia-nemotron推論過程の知識蒸留)

## 分野別の実績

### Kaggle

[3大会の成績と振り返り](projects/kaggle.md)

| 大会 | 取り組み・結果 | 公開先 |
| --- | --- | --- |
| NVIDIA Nemotron | 教師モデルの推論例を使って小型モデルに知識を蒸留。最終417位 / 4,185チーム（上位10％）。 | [学習Notebook](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) |
| Biohub | 細胞の分裂判定と追跡結果を見直す自作モデルを公開解法に追加。大会中に一時11位、最終754位 / 3,947チーム。 | [Notebook](https://www.kaggle.com/code/yoikoarmor/biohub-b2-frame-flow-2x2-v1-t4x2?scriptVersionId=345013544) |
| Pokémon TCG | 学習済みLSTMで合法手から次の行動を選ぶエージェントを実装。大会中に一時205位、最終3,075位 / 6,807チーム。 | [初期解法](https://www.kaggle.com/code/yoikoarmor/pokemon-tcg-gen0-lstm-pipeline-ja) |

### 画像生成AIと開発ツール

- [画像生成プロンプトを作るLLM](projects/prompt-model.md) — 日本語の依頼からStable Diffusion向けの英語プロンプトを生成します。
- [Forge拡張](projects/forge.md) — 生成したプロンプトの候補をForge上で比較し、使うものを選べます。
- [Prompt Ledger](projects/prompt-ledger.md) — 描く内容と除外する内容を別々に比較し、画像生成履歴の重複を見つけます。
- [yoiko_style_model](projects/style-model.md) — 自分で生成した画像を使い、線や描き込みの特徴を調整したIllustrious系の画像生成モデルです。Civitaiで公開しました。

### ゲームAI

- **オセロAI** · [ブラウザで対戦](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) · [AIの構造と対戦成績](projects/reversi.md) · [探索の有無による比較](projects/experiments.md)
- **Orbital Commons** · [GitHub](https://github.com/yoikoarmor/orbital-commons-play) · [YouTube](https://youtu.be/PcQEuAFy1Vk)

## 資格

- [ジェネラリスト検定（G検定）2024#3](https://www.jdla.org/news/20240527001/) 合格

## 活動先

[note](https://note.com/yoikoarmor) · [Civitai](projects/style-model.md) · [X](https://x.com/yoikoarmor) · [Kaggle](https://www.kaggle.com/yoikoarmor) · [Hugging Face](https://huggingface.co/yoikoarmor) · [GitHub](https://github.com/yoikoarmor) · [Twitch](https://www.twitch.tv/yoikoarmor) · [Linktree](https://linktr.ee/yoikoarmor)

## English

I'm an AI student. I fine-tuned a language model that turns Japanese requests into English prompts for Stable Diffusion and built a Forge extension for comparing and selecting its suggestions. I also develop game AI and compete on Kaggle. At university, I founded a club where I explain how AI works and how to use it.

### Selected projects

1. [Prompt generation](projects/prompt-model.md) — I used [Prompt Ledger](https://github.com/yoikoarmor/prompt-ledger) to clean the training data, compared seven LoRA adapters, and built a [Forge extension](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) for previewing and selecting prompts. [Download the model](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF).
2. [Reversi AI](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) — With the same neural network on both sides, the version with Monte Carlo tree search won 59 of 64 games against the version without search. [Match setup](projects/experiments.md) · [Analysis of 16 games against language models](https://note.com/yoikoarmor/n/n954fa4c965f3).
3. [NVIDIA Nemotron](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) — I used reasoning traces from a teacher model to fine-tune a smaller model. I placed 417th out of 4,185 teams (top 10%). [Final standings](https://www.kaggle.com/yoikoarmor/competitions).

[Projects by category](#分野別の実績) · [Civitai model guide](projects/style-model.md) · [Profiles](#活動先)
