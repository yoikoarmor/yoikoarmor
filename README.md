# yoikoarmor

AI専攻の学生です。

ChatGPTからAIに興味を持ち画像生成AIのモデル改善や公開LLMのSFTなどをはじめとし、Kaggleへの参加やハーネス改善など広域的に技術を楽しみ、学び、活かそうとしています。

大学ではAIのサークルを作り技術の共有や使い方、仕組みの解説も行っています。

まだまだ未熟な開発者ですが精進して参ります。

[English](#english) · [モデルとツール](#画像生成) · [ゲームAI](#ゲームai) · [Kaggle](#kaggle) · [資格](#資格) · [活動先](#活動先)

## 画像生成

### [日本語から画像生成プロンプトを作るLLM](projects/prompt-model.md)

生成履歴から作った学習候補7,120件のうち、2,303件に `fox` が含まれていました。学習データの構成を7通りに変え、それぞれのモデルに同じ3種類の依頼を入力して、プロンプトと生成画像を比較しました。

[第3版のGGUF](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF) · [第2版・第3版の学習と評価](projects/prompt-model.md) · [実験記事](https://note.com/yoikoarmor/n/nd8856c29867d)

### [Stable Diffusion Forge向け拡張](projects/forge.md)

LLMが1回の推論で複数のプロンプトを生成し、ユーザーが画像生成前に1件を選んで固定できます。元のプロンプトと選んだ候補を組み合わせ、Negativeの指定は維持します。

[GitHub](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [使い方](https://note.com/yoikoarmor/n/nfa682c31e319) · [AIハーネスの設計と推論の高速化](projects/forge.md)

### [Prompt Ledger](https://github.com/yoikoarmor/prompt-ledger)

画像の生成履歴から、似たプロンプトを探すローカルアプリです。PositiveとNegativeを別々に比較し、両方が似ている組を重複と判定します。[判定方法](projects/prompt-ledger.md)

### [yoiko_style_model](https://civitai.red/models/2015124/yoikostylemodel?modelVersionId=2793016)

自分で生成した画像でIllustrious系のモデルをファインチューニングしました。Civitaiで学習済みのチェックポイントを公開しています。

## ゲームAI

### オセロAI

盤面を評価するモデルとモンテカルロ木探索を組み合わせました。自作AIが11対41から逆転した一局を含め、GPT・Claude・Geminiとの16局を棋譜から分析しました。

[ブラウザで対戦](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) · [GPT・Claude・Geminiとの対局を読む](https://note.com/yoikoarmor/n/n954fa4c965f3) · [評価条件と結果](projects/reversi.md)

### Orbital Commons｜実験で作ったAIを使ったゲーム

[GitHub](https://github.com/yoikoarmor/orbital-commons-play) · [YouTube](https://youtu.be/PcQEuAFy1Vk)

## Kaggle

| 競技 | 取り組み | 公開Notebook |
| --- | --- | --- |
| Pokémon TCG | LSTMで次の手を選ぶエージェントの提出手順を公開しました。 | [初期解法](https://www.kaggle.com/code/yoikoarmor/pokemon-tcg-gen0-lstm-pipeline-ja) |
| NVIDIA Nemotron | 自作データと公開データを試し、推論過程を小型モデルに学ばせる知識蒸留に取り組みました。 | [学習コード](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) |
| Biohub | 細胞の動きを追跡する公開手法に、自分で学習したモデルを組み合わせました。 | [実験コード](https://www.kaggle.com/code/yoikoarmor/biohub-b2-frame-flow-2x2-v1-t4x2?scriptVersionId=345013544) |

[3大会の手法と成績](projects/kaggle.md)

## 資格

- [ジェネラリスト検定（G検定）2024#3](https://www.jdla.org/news/20240527001/) 合格

## 活動先

[note](https://note.com/yoikoarmor) · [Civitai](https://civitai.com/user/ARMOR_AI) · [X](https://x.com/yoikoarmor) · [Kaggle](https://www.kaggle.com/yoikoarmor) · [Hugging Face](https://huggingface.co/yoikoarmor) · [GitHub](https://github.com/yoikoarmor) · [Twitch](https://www.twitch.tv/yoikoarmor) · [Linktree](https://linktr.ee/yoikoarmor)

## English

I fine-tune language models for image prompting and build tools that let people choose which suggestions to use. I also develop game AI and compete on Kaggle.

- [yoiko_style_model](https://civitai.red/models/2015124/yoikostylemodel?modelVersionId=2793016) — I fine-tuned an Illustrious checkpoint on images I generated to specialize it in a particular style.
- [Prompt generation](projects/prompt-model.md) — I trained seven LoRA adapters to see how the mix of training examples affects what the model adds to a prompt.
- [Forge extension](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) — Compare candidates and pin one while keeping your original prompt.
- [Prompt Ledger](https://github.com/yoikoarmor/prompt-ledger) — Find similar prompt pairs in local image metadata.
- [Reversi AI](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) — Play against a search-based agent or [read the match analysis](https://note.com/yoikoarmor/n/n954fa4c965f3).
- [Kaggle experiments](projects/kaggle.md) — Game agents, reasoning models and cell tracking.
