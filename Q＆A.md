### Linkタグの中にaタグを設定する理由は？
- SEOの対策
- しかし、Next.js 13以降は`aタグ`をネストしなくて良くなった
  - 参考URL : https://zenn.dev/k_kazukiiiiii/articles/5e8a72ec1a5d27

### package.jsonとは？
- Node.jsにおいてインストールするパッケージが記述されたファイル
- 主に利用されている
  - name, version, description, license などはパッケージのメタデータ
  - dependencies
    - 本番環境やローカル環境どちらでも利用するパッケージを指定
  - devDependencies
    - ローカル環境やテスト環境で利用するパッケージを指定　(例　eslintやjestなど)
  - scripts
    - サーバー起動、ビルドなど実行コマンドの一覧

### `Squash and merge`と`Rebase and merge`の違いは？
  - Squash and merge は、PRに含まれるコミットを1つにまとめる。 

    その後、そのコミットをマージ先のbaseブランチへマージする。 
  - Rebase and merge は、PRに含まれるコミットをマージ先ブランチに追加する。 

    このとき、マージコミットは作られず、コミットが個々に追加される。

...

随時、追加予定




