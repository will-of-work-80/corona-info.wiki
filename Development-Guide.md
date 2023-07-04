# Coding style guide

* Lintルールとformatterを利用
  * ツールに設定できるものはこちらで対応
* コーティングスタイルドキュメント
  * ツールで対応ができない、例外事項などは以下のコーティングスタイルを参考


## コーティングスタイル

- [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)
- [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)
- [Strict Mode](https://ja.legacy.reactjs.org/docs/strict-mode.html)を有効にする。
  - 潜在的なReactの使い方に関するバグの洗い出しに便利。
  - javascriptのコードをより厳しくエラーチェックすることができる仕組み。 通常エラーとなっていなかったバグになりそうなコードに対して、エラーを表示することができる。 

## 用語
- Git
  - 分散型バージョン管理システム、ファイルのバージョン管理が簡単にできるツール
  - 以下のような特徴がある。
    - 古いバージョンに簡単に戻せる。
    - 新旧のファイルを一元管理できる。
    - 編集した履歴を複数人で共有できる。
    - 複数人で修正した部分を一つに統合できる。

- Github
  - プログラムのソースコードを、オンラインで共有・管理するサービス
  - `Git`はソースコードのバージョン管理が行えるシステムで`GitHub`はこの`Git`をオンラインで使えるようにして、多くのプログラマーが活用できるようにしたサービス

- Figma
  - UIデザインや[ワイヤーフレーム](https://www.profuture.co.jp/mk/words/wireframe)の作成に便利な、ブラウザ上で共同編集できるデザイン[プラットフォーム](https://www.profuture.co.jp/mk/words/platform)
  - ツールのダウンロードをしなくてもブラウザでも使用することができるため、利便性が高く、デザイナー以外の方の確認でも簡単に使用することができる。
  - 長所（メリット）
    - ブラウザ上で手軽に利用できる
    - 一つのファイルを複数人で編集できる
　    - デザイン制作に必要なツールはほとんど搭載
　    - 様々な職種の人の利用が可能
　    - 無料プランがある。

- Typescript
  - オープンソースのプログラミング言語、JavaScriptを拡張して開発された新しいプログラミング言語
  - 変数の型を定義する静的型付けを採用
    - JavaScriptは実行時にデータ型を決める動的型付け　※ 動的型付けには、実行時にデータ型が自動で決まるため実行するまでエラーの存在に気付きにくく、バグが起こりやすい

      ※ 静的型付けとは、変数やメソッドの戻り値に特定の「型（string、intなど）」を指定できる機能
  - TypeScriptでシステム開発するメリット
    - エラーを防止できる。
      変数のデータ型をコード内で宣言できる静的型付けの言語で、型と値が異なるとコンパイルエラーが発生するため、バグを防止できる。
    - インターフェースとクラスの定義が可能
    - JavaScriptとの互換性がある。
      TypeScriptは、JavaScriptのフレームワークやライブラリを使用できるため、JavaScriptの開発環境や実行環境があれば構築せずにそのまま使える。

      JavaScriptで作られたファイルを呼び出して使うことも可能

- Strict mode
  - javascriptのコードをより厳しくエラーチェックすることができる仕組み
  - 参考URL : https://cyzennt.co.jp/blog/2021/04/01/javascript%EF%BC%9Astrict%E3%83%A2%E3%83%BC%E3%83%89%E3%81%A8%E3%81%AF/
  - スクリプトでは`"use strict";`を指定して有効化するが、Next.jsでは`next.config.js`で以下のオプションを指定して有効化する。
```js
// next.config.js
const nextConfig = {
  reactStrictMode: true,
}
```

