# yoikoarmor

画像生成ツールとゲームを作っています。画像生成では、AIの提案を人が見比べ、元の指定を残したまま使いたい案を選べるようにしています。

[English](#english) · [Hugging Face](https://huggingface.co/yoikoarmor) · [note](https://note.com/yoikoarmor) · [Kaggle](https://www.kaggle.com/yoikoarmor)

## 代表作

### [Forge向けプロンプト生成拡張](projects/project-01.md)

画像のイメージを入力すると、LLMが複数のプロンプトを提案します。生成する前に候補を見比べ、一つを固定して元の指定と組み合わせられます。

[拡張を試す](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [候補選択と推論制御の設計](projects/project-01.md) · [配布モデル](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF)

### [Prompt Ledger](projects/project-02.md)

生成履歴を整理するローカルアプリです。描きたいものと除外したいものを別々に比較し、両方が似ている組を重複と判定します。

[実装を見る](https://github.com/yoikoarmor/prompt-ledger) · [判定例と設計](projects/project-02.md)

### [Orbital Commons](projects/project-03.md)

宇宙都市をつくり、惑星間の輸送網を組むシミュレーションです。36天体を舞台に、60件の依頼を収録したWindows版を日本語と英語で公開しました。

[Windows版を入手](https://github.com/yoikoarmor/orbital-commons-play) · [動画を見る](https://youtu.be/PcQEuAFy1Vk) · [プレイの流れ](projects/project-03.md)

## ゲームAIの評価

リバーシの探索を変えると、同じ開始局面で対戦結果はどう変わるか。32局面で先後を入れ替え、64対局で比較しました。

[ブラウザで対戦する](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) · [実験の条件と結果](projects/experiments.md)

## English

I build tools for image generation and games. In my creative tools, people can compare suggestions, keep their original instructions, and decide what to use.

- [Forge extension](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) — Preview multiple prompts and pin one before generating an image.
- [Prompt Ledger](https://github.com/yoikoarmor/prompt-ledger) — Compare positive and negative prompts separately to organize image metadata locally.
- [Orbital Commons](https://github.com/yoikoarmor/orbital-commons-play) — Build cities and plan shipments across 36 celestial bodies in a bilingual Windows game.
- [Reversi AI](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) — Play in the browser or read about the [64-game comparison](projects/experiments.md).
