# 環境設定

## Mac

bashではなくzshを利用する前提で作成しています。

1. homebrew インストール

　　Run `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

2. nodebrew インストール

　　Run `brew install nodebrew`

　　Run `nodebrew install-binary v18.13.0`

　　Run `nodebrew use v18.13.0`

3. Node.jsを実行できるように、PATHを次のように通します。

　　Run `echo 'export PATH=$HOME/.nodebrew/current/bin:$PATH' >> ~/.zshrc`

4. git インストール

　　Run `brew install git`

　　Run `git version`

　　Run `git config --global user.name "※ご自身のユーザー名"`

　　Run `git config --global user.email "※ご自身のメール"`

## Windows

