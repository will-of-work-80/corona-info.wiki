# Development Guide

## Scope
- 開発手順

## Coding style guide

* Lintルールとformatterを利用
  * ツールに設定できるものはこちらで対応
* コーティングスタイルドキュメント
  * ツールで対応ができない、例外事項などは以下のコーティングスタイルを参考


### コーティングスタイル

- [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)
- [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)
- [Strict Mode](https://ja.legacy.reactjs.org/docs/strict-mode.html)を有効にする
  - 潜在的なReactの使い方に関するバグの洗い出しに便利。
  - javascriptのコードをより厳しくエラーチェックすることができる仕組み。 通常エラーとなっていなかったバグになりそうなコードに対して、エラーを表示することができる。 
