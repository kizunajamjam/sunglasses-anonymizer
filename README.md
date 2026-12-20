# サングラス匿名化

写真に写った人の目元に、黒いサングラスを自動で重ねて匿名化する Web アプリです。写真は端末の中だけで処理し、外部には送りません。

- アプリ: https://kizunajamjam.github.io/sunglasses-anonymizer/

## 特徴

- **顔を自動で検出**：MediaPipe の顔検出・顔のランドマーク・姿勢推定のモデルを使い、目の位置に合わせてサングラスを重ねる
- **写真を送らない**：モデルをリポジトリに同梱し、ブラウザの中だけで処理する
- **インストール不要**：URL を開くだけで、スマホでもパソコンでも使える

## 技術

HTML / JavaScript（1 ファイル）、MediaPipe Tasks Vision（WebAssembly）、GitHub Pages
