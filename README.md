# yoikoarmor

**AI Engineering · Applied Machine Learning · Human-in-the-loop Systems**

使う人の判断を支えるAIを作っています。モデルの学習・推論だけでなく、使えるUIへの組み込み、評価、再現性まで一貫して取り組んでいます。

[English](#english) · [Hugging Face](https://huggingface.co/yoikoarmor) · [Kaggle](https://www.kaggle.com/yoikoarmor) · [note](https://note.com/yoikoarmor)

## Selected Projects

### 01 | Forge向け LLMプロンプト生成拡張

画像生成を行う人が候補を比較し、元の指定を残したまま選べる制作支援ツール。

- QwenのLoRAによるプロンプト生成。Forge / Forge Neoへ統合。
- 複数候補のプレビューと選択、VRAMに応じた重みの読み込み切り替え。
- RTX 5090 / 32 GBでQwen3.5-9Bの生成時間を **10.09秒 → 3.58秒（約2.8倍）** に短縮した実機測定を公開。

[GitHub](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko) · [Hugging Face LoRA](https://huggingface.co/yoikoarmor/yoiko-Qwen3.5-9B-lora) · [GGUF](https://huggingface.co/yoikoarmor/Qwen3.5-9B-yoiko-img-prompt-gen-instruct-7-Q4_K_M-GGUF) · [技術解説](projects/forge.md)

### 02 | Prompt Ledger

生成画像のメタデータからプロンプトを整理するローカルアプリ。Positive / Negativeを別々に埋め込み比較し、重複・除外条件を判定します。GUI・CLI・JSON APIで同じ判定を使用。

[GitHub](https://github.com/yoikoarmor/prompt-ledger) · [設計・評価](projects/prompt-ledger.md)

### 03 | Reversi AI

ゲームAIの探索と意思決定を比較する研究デモ。人が探索AIと対戦できます。対戦実験では、開始局面と先後を揃えた条件で改善を評価しました。

[ブラウザで遊ぶ](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/) · [実験概要](projects/reversi.md)

### 04 | Orbital Commons

宇宙都市建設・惑星間輸送のシミュレーション。Windows向けプレイ版V2.2を公開。36天体、60件の依頼、段階的なチュートリアルを収録。

[リリースと画面](https://github.com/yoikoarmor/orbital-commons-play) · [紹介動画](https://youtu.be/PcQEuAFy1Vk)

## Machine Learning / Kaggle

| 競技・テーマ | 主な取り組み |
| --- | --- |
| NVIDIA Nemotron Model Reasoning Challenge | **Bronze Medal** |
| Biohub | グラフ構造の予測・候補辺の再評価（Public LB 0.93649、最終順位とは別） |
| Pokémon TCG | LSTMによる行動評価、合法手制約、探索との比較 · [Notebook](https://www.kaggle.com/code/yoikoarmor/pokemon-tcg-gen0-lstm-pipeline-ja) |
| Name That LLM | テキスト分類、埋め込み・追加学習データ・検証設計を比較（自己ベスト Public LB 0.741） |

[実験と評価の方針](projects/experiments.md) · [Kaggleプロフィール](https://www.kaggle.com/yoikoarmor)

## Technical Interests

| 領域 | 使用技術・関心 |
| --- | --- |
| LLM / ML | Python, PyTorch, Transformers, LoRA/PEFT, 量子化, Embedding |
| Decision-making | 強化学習、探索（MCTS等）、Policy / Value、制約付き最適化 |
| Inference | CUDA、ローカルLLM、VRAM管理、性能計測 |
| Product | Gradio、Web UI、FastAPI、SQLite、Git、テスト・ドキュメント |

## 開発で大事にしていること

- 使う人が候補を見比べ、最終判断をできる設計にする。
- 変更前のベースラインを残し、評価条件を揃えて比較する。
- 成功した結果だけでなく、採用しなかった案や実験の限界も記録する。

---

## English

I am a computer engineering student interested in AI systems that support human decision-making. I build and evaluate local LLM workflows, creator tools, game-playing agents, and applied ML experiments.

- **[Forge prompt generation](https://github.com/yoikoarmor/sd-forge-llm-prompt-gen-yoiko):** LoRA-based candidate generation and human selection, with a reported 10.09 s to 3.58 s generation benchmark on an RTX 5090.
- **[Prompt Ledger](https://github.com/yoikoarmor/prompt-ledger):** local metadata processing and embedding-based prompt comparison.
- **[Reversi AI](https://reversi-ai-research-demo.yoikoarmor.chatgpt.site/):** interactive game AI demo and controlled evaluation.
- **[Orbital Commons](https://github.com/yoikoarmor/orbital-commons-play):** a released space logistics simulation.

[Kaggle](https://www.kaggle.com/yoikoarmor) · [Hugging Face](https://huggingface.co/yoikoarmor)
