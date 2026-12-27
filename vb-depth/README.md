# バーチャルボーイ風変換ツール

画像をAI深度推定で解析し、赤と黒のバーチャルボーイ風画面で立体的に表示する単体HTMLツールです。フルカラーモード、プルプル（擬似3D）、交差法、平行法・VR、スマホ傾き表示に対応しています。

- 公開ページ: https://syaotan35p.github.io/vb-depth/
- 画像は端末内で処理され、外部へ送信されません。
- AI深度推定を使う場合のみ、初回にTransformers.js（CDN）とDepth Anything V2 Smallモデル（Hugging Face）を約20〜27MBダウンロードします。次回以降はブラウザキャッシュが使われます。

## ライセンス・権利表記

- Depth Anything V2 Small: Apache License 2.0
- Transformers.js: Apache License 2.0
- ONNX Runtime: MIT License
- デモ画像はこのツール用に生成したオリジナル画像です。
- NintendoおよびVirtual Boyは任天堂株式会社の商標です。本ツールは非公式のファンメイドであり、任天堂とは関係ありません。
- 読み込む画像は、利用権のあるものだけにしてください。
