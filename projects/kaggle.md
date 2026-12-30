# Kaggleで試したこと

[← ポートフォリオ](../README.md) · [Kaggleプロフィール](https://www.kaggle.com/yoikoarmor)

## Pokémon TCG｜対戦相手が変わる中で、何を試すか

強化学習に初めて取り組んだ競技です。最初に公開したNotebookでは、学習済みLSTMに盤面と履歴を渡し、ルール上選べる手から次の行動を決めます。提出ファイルを組み立てて、対戦環境で動作を確認する手順も記録しました。

ある戦術への対策が広まると、以前は不利だった戦術がまた有効になる。私は対戦環境を見て、どのデッキを想定し、何を試すかを決める役割を主に担いました。上位に入ったあとも環境は変わり、対策の更新が追いつかず順位を維持できませんでした。

次に取り組むなら、流行の異なる時期の対戦相手を残し、新しい方策がどの相手に強く、どの相手に弱くなったかを並べて比較します。

[初期の提出パイプライン](https://www.kaggle.com/code/yoikoarmor/pokemon-tcg-gen0-lstm-pipeline-ja)

## NVIDIA Nemotron｜推論過程を学習させるデータを選ぶ

自分で作ったデータと公開データを使い、推論問題への答え方を学習させました。最終的に採用したのは、性能の高いモデルが作った解答の手順を小型モデルに学ばせる知識蒸留です。

自分の実験では、最初に自作したデータより、高性能な教師モデルが生成した推論例を調整して使うほうがスコアを伸ばせました。公開Notebookには、既存のLoRAから教師ありの追加学習を進める手順を載せています。次は、どの問題で差がついたかを追えるように、例の出典と推論の種類を揃えて比較したいです。

[公開Notebook](https://www.kaggle.com/code/yoikoarmor/nvidia-nemotron-1/notebook?scriptVersionId=317531255) · [大会のリーダーボード](https://www.kaggle.com/competitions/nvidia-nemotron-model-reasoning-challenge/leaderboard)

## Biohub｜細胞の画像から改善点を探す

顕微鏡の連続画像から、ある時刻の細胞が次の時刻のどの細胞に対応するかを予測する課題です。画像を見ながら追跡が難しそうな場面を探し、公開解法に自分で学習したモデルを加えました。

画像を見て立てた仮説で暫定順位が上がったときが、この競技で一番嬉しかった瞬間でした。資格の勉強と並行した時期には、思いついた案を実装して結果を確かめるペースが落ちました。次は追跡が難しい場面を小さな検証セットにまとめ、変えた部分だけを短時間で比較できるようにします。

[公開Notebook](https://www.kaggle.com/code/yoikoarmor/biohub-b2-frame-flow-2x2-v1-t4x2?scriptVersionId=345013544) · [大会の課題](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development)
