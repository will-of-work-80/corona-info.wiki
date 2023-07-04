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

- React
  - Facebook社が開発したWebサイト上のUIパーツを構築するためのJavaScriptライブラリ
  - フレームワークでなく、あくまでもUIを構築するだけのライブラリ
  - Reactでデータを更新すると、HTMLの内容も自動で更新されるため、jQueryとは異なり、データの更新とHTMLの書き換えを両方行う手間がかからない。
  - 公式URL : https://ja.legacy.reactjs.org/
  - Reactの特徴
    - 宣言的なView、JSX記法を使ってUIを宣言するため、わかりやすいソースコードになり、結果的にバグの発生を防ぎやすくなる。
    - コンポーネント指向でそれぞれのUIの状態を個別で管理できる。
    - 一度学習すれば、どこでも使える（Learn Once, Write Anywhere）
      - Web開発には`React.js`、スマホアプリ開発には`React Native`、AR/VR開発には`React 360`などといったように分野別に分かれているが、記述方法がほとんど同じであるという点が魅力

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

- SEO
  - Search Engine Optimizationの略で「検索エンジン最適化」を意味
  - `SEO対策`とも呼ばれ、具体的にはGoogleなどの検索エンジンのオーガニック検索結果（自然検索結果）で、特定のWebサイトをインデックスさせたり上位表示させるためにそのWebサイトを改善すること
  - このSEOを適切に行えば、検索流入の増加が期待できる。

- bash（バッシュ）
  - シェルの種類のひとつ　※　Shell(シェル) : 人間様からの入力をコンピュータさんに伝えるプログラム
  - bashはshをもとにしてパワーアップしたシェル
  - `Bourne Again Shell (ボーン・アゲイン・シェル)`の略で、Linuxでコマンドなどの命令文を記述したシェルを実行するために使われる。
  - 

- zsh
  - `Z Shell（ゼット・シェル、ズィー・シェル）`の略で、シェルの種類のひとつ
  - 2019年、WWDC19の基調講演でApple社は次にリリースする`MacOS X Catalina`より標準のシェルを`zsh`に変更すると発表。そして現在、Macを購入したり最新のバージョンにアップデートしてターミナルを開くとbashではなくzshがデフォルトで起動される。
  - MacOS Xは`bash`から`zsh`に変更された経緯としてはbashのライセンスとセキュリティによる事情がある。

    MacOS Mojaveまでに搭載されているbashはバージョンが3で、既にbashのバージョンは5になっているのにここで止まっていた理由のはbash4からGPL3が採用されたことにある。

    Apple社としてはこれを受け入れられず、bashが古いままであることによるセキュリティ問題があり、zshの採用に至ったものと思われる。

