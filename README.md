# yoikoarmor

AI専攻の学生です。日本語の依頼から画像生成用の英語プロンプトを提案するLLMを開発しました。その候補を見比べて選べるForge拡張も作りました。

ChatGPTをきっかけにAIに興味を持ちました。画像生成モデルの調整、公開LLMの教師ありファインチューニング（SFT）、ゲームAIの開発に取り組み、Kaggleにも参加しています。

大学ではAIサークルを立ち上げ、メンバー同士で技術を共有しています。私自身もAIの使い方や仕組みを解説しています。

[English](#english) · [モデルとツール](#画像生成) · [ゲームAI](#ゲームai) · [Kaggle](#kaggle) · [資格](#資格) · [活動先](#活動先)

## 画像生成

### [日本語から画像生成プロンプトを作るLLM](projects/prompt-model.md)

「夕暮れの港」と入力すると、Stable Diffusion向けの英語のプロンプトを提案します。学習例の題材の偏りが出力にどう表れるかを調べるため、学習データの構成を7通りに変え、同じ3種類の依頼で出力と生成画像を比較しました。

[第3版のGGUF](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF) · [第2版・第3版の学習と評価](projects/prompt-model.md) · [実験記事](https://note.com/yoikoarmor/n/nd8856c29867d)

### [Stable Diffusion Forge向け拡張](projects/forge.md)

LLMが一度に提案する複数のプロンプトを、画像を作る前に見比べて1件に固定できます。選んだ候補を元のプロンプトに加え、除外する要素の指定はそのまま使います。

[GitHub](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [使い方](https://note.com/yoikoarmor/n/nfa682c31e319) · [候補の選択とメモリ管理](projects/forge.md)

### [Prompt Ledger](https://github.com/yoikoarmor/prompt-ledger)

生成画像に保存されたプロンプトの重複を調べるアプリです。描く内容と除外する内容を別々に比較し、生成履歴19,048件を7,171組に整理しました。[判定方法](projects/prompt-ledger.md)

### [yoiko_style_model](https://civitai.red/models/2015124/yoikostylemodel?modelVersionId=2793016)

自分で生成した画像でIllustrious系のモデルをファインチューニングしました。Civitaiで学習済みのチェックポイントを公開しています。

## ゲームAI

### オセロAI

オセロAIにモンテカルロ木探索を実装しました。同じモデルを使う探索なしの版と32局面で先後を入れ替えて対戦し、探索ありの版が **59勝5敗** を記録しました。GPT・Claude・Geminiとの16局も別に分析しました。

[ブラウザで対戦](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) · [GPT・Claude・Geminiとの対局を読む](https://note.com/yoikoarmor/n/n954fa4c965f3) · [評価条件と結果](projects/reversi.md)

### Orbital Commons｜実験で作ったAIを使ったゲーム

[GitHub](https://github.com/yoikoarmor/orbital-commons-play) · [YouTube](https://youtu.be/PcQEuAFy1Vk)

## Kaggle

NVIDIA Nemotronで教師モデルの推論例を使って小型モデルを追加学習しました。最終順位は **4,185チーム中417位（上位10％）** でした。[3大会の手法と成績](projects/kaggle.md)

| 競技 | 取り組み | 公開Notebook |
| --- | --- | --- |
| Pokémon TCG | 学習済みLSTMで合法手から次の行動を選ぶエージェントを実装しました。 | [初期解法](https://www.kaggle.com/code/yoikoarmor/pokemon-tcg-gen0-lstm-pipeline-ja) |
| NVIDIA Nemotron | 自作データと教師モデルが生成した推論例で追加学習し、スコアを比較しました。 | [学習コード](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) |
| Biohub | 公開解法に自作モデルを加え、細胞の分裂判定と追跡結果を再評価しました。 | [実験コード](https://www.kaggle.com/code/yoikoarmor/biohub-b2-frame-flow-2x2-v1-t4x2?scriptVersionId=345013544) |

## 資格

- [ジェネラリスト検定（G検定）2024#3](https://www.jdla.org/news/20240527001/) 合格

## 活動先

[note](https://note.com/yoikoarmor) · [Civitai](https://civitai.com/user/ARMOR_AI) · [X](https://x.com/yoikoarmor) · [Kaggle](https://www.kaggle.com/yoikoarmor) · [Hugging Face](https://huggingface.co/yoikoarmor) · [GitHub](https://github.com/yoikoarmor) · [Twitch](https://www.twitch.tv/yoikoarmor) · [Linktree](https://linktr.ee/yoikoarmor)

## English

I'm an AI student. I fine-tuned a language model that turns Japanese requests into English prompts for Stable Diffusion and built a Forge extension for comparing and selecting its suggestions. I also develop game AI and compete on Kaggle. At university, I founded a club where I explain how AI works and how to use it.

- [yoiko_style_model](https://civitai.red/models/2015124/yoikostylemodel?modelVersionId=2793016) — I fine-tuned an Illustrious checkpoint on images I generated to specialize it in a particular style.
- [Prompt generation](projects/prompt-model.md) — I trained seven LoRA adapters to see how the mix of training examples affects what the model adds to a prompt.
- [Forge extension](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) — Compare candidates and pin one while keeping your original prompt.
- [Prompt Ledger](https://github.com/yoikoarmor/prompt-ledger) — Find similar prompt pairs in local image metadata.
- [Reversi AI](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) — Play against a search-based agent or [read the match analysis](https://note.com/yoikoarmor/n/n954fa4c965f3).
- [Kaggle experiments](projects/kaggle.md) — Game agents, reasoning models and cell tracking.
