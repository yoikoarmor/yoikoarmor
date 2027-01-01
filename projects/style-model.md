# yoiko_style_model｜画像のタッチを整えるモデル

[← 分野別の実績](../README.md#分野別の実績) · [Forgeでプロンプトを選ぶ](forge.md)

自分で生成した画像を使い、線の形や細部の描き込みを好みの画風に寄せました。Civitaiで **V2.2(BETA-style)** を公開しています。Forgeのチェックポイント欄で選んで使える **Illustrious系の画像生成モデル** です。

## 「夕暮れの港」を描くときの流れ

[プロンプト生成LLM](prompt-model.md) は「夕暮れの港」を `harbor at sunset, lighthouse, fishing boats` のような英語のプロンプトに変えます。その文から絵を作るのが `yoiko_style_model` です。英語のプロンプトを直接入力しても使えます。

![2つのテキストエンコーダーが描画条件を作り、U-Netでノイズを繰り返し取り除き、VAEで港の絵に戻すSDXLの構造](../assets/diagrams/sdxl.png)

1. **言葉を読み取る**　CLIP-LとOpenCLIP bigGが同じ文を読み、港、灯台、夕焼けといった指定を数値に変えます。
2. **ノイズから形を作る**　U-Netが文章の情報と現在の状態からノイズを予測し、サンプラーが画像の圧縮表現を少しずつ更新します。図の下側のオレンジの矢印は、この繰り返しです。
3. **色と形を画像に戻す**　最後にVAEのデコーダーが、圧縮表現からピクセルの色を復元します。

図はSDXLの構成を簡略化したものです。右端の港は構造を説明するために描いたイラストで、実際の出力例は配布ページで確認できます。

## 配布版を試す

Forgeでチェックポイントを選び、モデルカードの指定語 `yoiko_line-shape` を描きたい内容に添えます。シード、解像度、プロンプトをそろえてチェックポイントだけを替えると、線や陰影の違いを比べられます。

```text
yoiko_line-shape, harbor at sunset, lighthouse, fishing boats
```

**[Civitaiで V2.2(BETA-style) の作例と配布ファイルを見る](https://civitai.com/models/2015124/yoikostylemodel?modelVersionId=2793016)**

Civitaiでは配布ページに成人向けの設定が付いています。

[Illustriousのモデルカード](https://huggingface.co/OnomaAIResearch/Illustrious-XL-v1.0) · [SDXLの構成](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/blob/main/model_index.json)
