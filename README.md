# yoikoarmor

画像生成のための言語モデルと、生成した候補を人が見比べて選べるツールを作っています。オセロAIの対局やKaggleの実験でも、AIがどんな場面で判断を誤るかを調べています。

[English](#english) · [モデルとツール](#画像生成) · [ゲームAI](#ゲームai) · [Kaggle](#kaggle) · [活動先](#活動先)

## 画像生成

### [日本語から画像生成プロンプトを作るLLM](projects/prompt-model.md)

生成履歴から作った学習候補の約3分の1に、`fox` という単語が入っていました。**狐を指定したときには特徴を残し、指定しなかったときには余計な耳や尻尾を足さない**ために、学習データを7通りに変えて出力を見比べました。

[第3版のGGUF](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF) · [第2版・第3版の学習と評価](projects/prompt-model.md) · [実験記事](https://note.com/yoikoarmor/n/nd8856c29867d)

### [Stable Diffusion Forge向け拡張](projects/forge.md)

LLMが提案した候補を画像生成前に見比べ、気に入った案を固定できます。元のプロンプトも残せるので、構図を指定したまま背景の表現だけを試せます。

[GitHub](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [使い方](https://note.com/yoikoarmor/n/nfa682c31e319) · [AIハーネスの設計と推論の高速化](projects/forge.md)

### [Prompt Ledger](https://github.com/yoikoarmor/prompt-ledger)

画像の生成履歴から、似たプロンプトを探すローカルアプリです。描きたいものと除外したいものを別々に比較し、両方が似ている組を重複と判定します。[判定方法](projects/prompt-ledger.md)

### [yoiko_style_model](https://civitai.red/models/2015124/yoikostylemodel?modelVersionId=2793016)

自分で生成した画像でIllustrious系のモデルをファインチューニングし、好みの画風に特化させました。Civitaiで学習済みのチェックポイントを公開しています。

## ゲームAI

### オセロAI

盤面を評価するモデルとモンテカルロ木探索を組み合わせました。自作AIが11対41から逆転した一局を含め、GPT・Claude・Geminiとの16局を棋譜から振り返りました。

[ブラウザで対戦](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) · [GPT・Claude・Geminiとの対局を読む](https://note.com/yoikoarmor/n/n954fa4c965f3) · [評価条件と結果](projects/reversi.md)

### Orbital Commons｜実験で作ったAIを使ったゲーム

[GitHub](https://github.com/yoikoarmor/orbital-commons-play) · [YouTube](https://youtu.be/PcQEuAFy1Vk)

## Kaggle

勉強と趣味を兼ねて競技に参加しています。限られた時間でどの仮説を優先し、どう検証するかを考えるのが好きです。

| 競技 | 取り組み | 公開Notebook |
| --- | --- | --- |
| Pokémon TCG | 初めて強化学習に挑戦し、LSTMで次の手を選ぶエージェントの提出手順を公開しました。 | [初期解法](https://www.kaggle.com/code/yoikoarmor/pokemon-tcg-gen0-lstm-pipeline-ja) |
| NVIDIA Nemotron | 自作データと公開データを試し、推論過程を小型モデルに学ばせる知識蒸留に取り組みました。 | [学習コード](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) |
| Biohub | 細胞の動きを追跡する公開手法に、自分で学習したモデルを組み合わせました。 | [実験コード](https://www.kaggle.com/code/yoikoarmor/biohub-b2-frame-flow-2x2-v1-t4x2?scriptVersionId=345013544) |

[3大会の成績と振り返り](projects/kaggle.md)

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
