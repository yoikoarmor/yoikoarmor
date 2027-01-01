# yoikoarmor

AI専攻の学生です。日本語の依頼から画像生成用の英語プロンプトを提案するLLMと、候補を見比べて選べるForge拡張を開発しました。

ChatGPTをきっかけにAIに興味を持ち、画像生成モデルの調整や公開LLMの教師ありファインチューニング（SFT）に取り組んでいます。ゲームAIの開発やKaggleのコンペにも参加しています。

大学ではAIのサークルを立ち上げ、メンバー同士で技術を共有しています。私自身もAIの使い方や仕組みを解説しています。

[代表作](#代表作) · [分野別の実績](#分野別の実績) · [資格](#資格) · [活動先](#活動先) · [English](#english)

## 代表作

### 1. 画像生成プロンプトを作るLLMとForge拡張

「夕暮れの港」のような日本語の依頼から、画像生成に使う英語のプロンプトを提案するLLMを開発しました。Forgeの画面で複数の候補を見比べて選べます。

- **モデルの変遷**　高校の課題でGPT-4o系を追加学習した第1版から、手元のPCで動く第2版、自分の画像生成履歴を使った第3版へと改良しました。 [全3版の開発記録](projects/prompt-model.md) · [当時の発表資料（PDF）](assets/documents/image-prompt-generator.pdf)
- **データ整理**　[Prompt Ledger](projects/prompt-ledger.md) で描く内容と除外する内容を別々に比較し、生成履歴19,048件を7,171組に整理しました。 [ソースコード](https://github.com/yoikoarmor/prompt-ledger)
- **モデルの比較**　学習候補7,120件の約3分の1に `fox` が含まれていたため、学習データの構成を7通りに変えて Qwen3.5-9B を追加学習しました。3種類の依頼で計21件の画像を見比べると、「女性狐」を指定しても狐の特徴が弱まる案がありました。 [比較結果](projects/prompt-model.md) · [作例を見る](https://note.com/yoikoarmor/n/nd8856c29867d)
- **Forge拡張**　[v0.2.0-beta.1](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko/releases/tag/v0.2.0-beta.1) を公開しました。複数の候補を見比べて1件を固定し、元の構図や除外する要素の指定を残せます。GPUメモリが限られる環境向けに、画像生成モデルを一時的にメインメモリへ移す処理も実装しました。 [処理の流れとメモリ管理](projects/forge.md)

[第3版のモデルを入手（GGUF）](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF) · [Forge拡張のGitHub](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [紹介記事(導入手順)](https://note.com/yoikoarmor/n/nfa682c31e319)

### 2. yoiko_style_model｜画像生成モデルの開発とコンペの主催

自分で生成した画像を使ってIllustrious系のモデルを追加学習し、線の形や細部の描き込みを自分の好みに寄せました。Civitaiで複数の版を公開し、使ってくれた方の意見をもとに調整を重ねました。

初期の `v1.0` では、モデルの長所と短所を知るためにコンペを主催しました。題材は自由で、**最高の出来の作例も、うまくいかなかった作例も同等に評価する**という条件で募集しました。

[配布画面と作例・コンペの振り返り](projects/style-model.md)

### 3. Kaggle｜NVIDIA Nemotron

**最終417位 / 4,185チーム（上位10％）**

自作データで追加学習した場合と、教師モデルが生成した推論例を調整して使った場合を比較しました。推論例を使ったほうがスコアが伸びたため、最終解法では小型モデルに解答までの手順を学ばせる知識蒸留を採用しました。

[最終成績](https://www.kaggle.com/yoikoarmor/competitions) · [学習Notebook](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) · [学習データの比較と最終解法](projects/kaggle.md#nvidia-nemotron推論過程の知識蒸留)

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
- [yoiko_style_model](projects/style-model.md) — 画風を調整した画像生成モデル。公開後の改善と、作例を募ったコンペの記録です。

### ゲームAI

- **オセロAI** — 32局面で先後を入れ替えて計64局を比較したところ、同じ盤面評価モデルに探索を組み合わせた版が59勝5敗でした。
  - [ブラウザで対戦](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) · [64局の比較条件](projects/experiments.md) · [AIの構造と16局の成績](projects/reversi.md) · [棋譜と動画](https://note.com/yoikoarmor/n/n954fa4c965f3)
- **Orbital Commons** · [GitHub](https://github.com/yoikoarmor/orbital-commons-play) · [YouTube](https://youtu.be/PcQEuAFy1Vk)

## 資格

- [ジェネラリスト検定（G検定）2024#3](https://www.jdla.org/news/20240527001/) 合格

## 活動先

[note](https://note.com/yoikoarmor) · [Civitai（モデル紹介）](projects/style-model.md) · [X](https://x.com/yoikoarmor) · [Kaggle](https://www.kaggle.com/yoikoarmor) · [Hugging Face](https://huggingface.co/yoikoarmor) · [GitHub](https://github.com/yoikoarmor) · [Twitch](https://www.twitch.tv/yoikoarmor) · [Linktree](https://linktr.ee/yoikoarmor)

## English

I'm an AI student. I fine-tuned a language model that turns Japanese requests into English prompts for Stable Diffusion and built a Forge extension for comparing and selecting its suggestions. I also develop game AI and compete on Kaggle. At university, I founded a club where I explain how AI works and how to use it.

### Selected projects

1. [Prompt generation](projects/prompt-model.md) — I started with a GPT-4o project in high school ([slides in Japanese](assets/documents/image-prompt-generator.pdf)). For the third version, I used [Prompt Ledger](https://github.com/yoikoarmor/prompt-ledger) to clean the training data, compared seven LoRA adapters, and built a [Forge extension](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) for previewing and selecting prompts. [Download the model](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF).
2. [yoiko_style_model](projects/style-model.md) — I fine-tuned an image model using my own generated images and refined it with user feedback. I hosted a bounty for v1.0 that gave successful and unsuccessful examples equal weight.
3. [NVIDIA Nemotron](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) — I used reasoning traces from a teacher model to fine-tune a smaller model. I placed 417th out of 4,185 teams (top 10%). [Final standings](https://www.kaggle.com/yoikoarmor/competitions).

[Projects by category](#分野別の実績) · [About yoiko_style_model](projects/style-model.md) · [Profiles](#活動先)
