# Kaggleの参加記録

[← ポートフォリオ](../README.md) · [Kaggleプロフィール](https://www.kaggle.com/yoikoarmor)

| 大会 | 大会中の暫定順位（スコア） | 最終順位 |
| --- | ---: | ---: |
| Pokémon TCG | 205位（946.3） | 3,075位 / 6,807チーム |
| NVIDIA Nemotron | — | **417位 / 4,185チーム（上位10％）** |
| Biohub | 11位（0.934） | 754位 / 3,947チーム |

[大会ごとの最終順位をKaggleで見る](https://www.kaggle.com/yoikoarmor/competitions)

## Pokémon TCG｜LSTMによる行動選択

強化学習に初めて取り組んだ大会です。流行するデッキが変わるたびに、どの相手を想定して実験するかを自分で決めました。

初期の公開Notebookでは、学習済みLSTMに盤面と履歴を入力し、ルール上選べる手から次の行動を決定します。提出ファイルの作成と対戦環境での動作確認の手順を掲載しています。

### 盤面の記憶と行動候補を結び付ける

![対戦状態をLSTMで更新し、残差接続を通した盤面情報を価値と方策に分け、合法な候補を方策側で評価する構造](../assets/diagrams/tcg-agent.png)

**初期の提出版（Gen0）** では、盤面全体と選べる行動を別々のネットワークで数値に変換します。前の手から持ち越した記憶と、今の盤面の両方を使います。

1. **状態を更新する**　盤面の特徴をLSTMに入力し、前回の内部状態を更新します。図の下を通る線は、今の盤面の特徴をLSTMの出力に直接足す残差接続です。
2. **盤面と手を評価する**　Valueは局面全体の評価です。Policyでは、各候補の特徴と盤面の情報を組み合わせ、ルール上選べる行動ごとに点数を付けます。
3. **手を選ぶ**　通常の単一選択では、戦術上の補正を反映して候補を選びます。複数選択や未対応の場面では、ルールベースの処理に切り替えます。

[初期の提出パイプライン](https://www.kaggle.com/code/yoikoarmor/pokemon-tcg-gen0-lstm-pipeline-ja)

## NVIDIA Nemotron｜推論過程の知識蒸留

自作データと公開データで追加学習を試しました。自作データで学習したときよりも、高性能な教師モデルが生成した推論例を調整して使ったときのほうが、スコアが伸びました。

最終解法では、教師モデルが答えを導く過程を小型モデルに学ばせる知識蒸留を採用しました。

公開Notebookでは、NVIDIA Nemotron 3 Nano 30B A3Bに学習済みのLoRAを読み込んで追加学習しました。

[公開Notebook](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) · [大会のリーダーボード](https://www.kaggle.com/competitions/nvidia-nemotron-model-reasoning-challenge/leaderboard)

## Biohub｜連続画像での細胞追跡

顕微鏡で撮影した連続画像の中で、同じ細胞を追跡する課題です。画像を見て追跡の誤りを調べ、公開解法に自作モデルを追加しました。

### 自作モデルで見直した2つの判定

- **Division Veto** で、公開解法が細胞の分裂と判定した箇所を再評価しました。
- **B2 Frame Flow** で、前の画像に写っていた細胞を次の画像のどの細胞と結び付けるか、候補ごとにスコアを付け直しました。

どちらも私が学習させ、Kaggleに `yoikoarmor` 名義で登録したモデルです。公開解法で候補を作り、2つのモデルでそれぞれの候補に0〜1のスコアを付け、分裂の判定と追跡先を見直してから提出データにまとめました。

[公開Notebook](https://www.kaggle.com/code/yoikoarmor/biohub-b2-frame-flow-2x2-v1-t4x2?scriptVersionId=345013544) · [大会の課題](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development) · [使用したモデルとデータ](https://www.kaggle.com/code/yoikoarmor/biohub-b2-frame-flow-2x2-v1-t4x2/input?scriptVersionId=345013544)

## 2大会を振り返って

Pokémon TCGで一時205位、Biohubで一時11位に入りました。両大会で最終順位を大きく落とし、上位を維持する力がまだ自分には足りないと感じました。

自分のPDCAを振り返ると、**実行（Do）がボトルネックだった** と考えています。仮説を立てても、実装して結果を確かめるまでに時間がかかりすぎました。

- **Pokémon TCG** では、対戦環境の変化に合わせて次に試す対策を決めても、実装と対戦テストが追いつきませんでした。
- **Biohub** では、資格の勉強と並行した時期に、画像を見て立てた仮説をコードにして検証する回数が減りました。

改善点は、一度に試す仮説を一つに絞り、実装から検証・提出までの時間を短くすることです。
