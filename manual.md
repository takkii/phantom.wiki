### Phantom

> realの開発版、現在はPHPに対しての入力補完リスト。

※ どちらも辞書を読み込み、単語数を増やす(PHP7とPHP8から単語を抽出)。

> Pythonバージョンが3.4以下で例外が発生します。3.5から通常の補完リストが流れます。

※ Python4に対応するとき、ユーザテストを行ってから条件分岐を更新します。

_動作時、[PHP-complete]と表示。_

> :h phantom@ja

日本語ヘルプを表示します。

> :h phantom@en

英語ヘルプを表示します。

#### 環境構築

※ 適宜、コマンドは変更する。

```markdown
cd $HOME

# 本体
git clone git@github.com:takkii/phantom.git

# 辞書
git clone git@github.com:takkii/config.git

# 本体に移動
cd phantom

# インストール (configレポジトリ + 依存ライブラリ)
ruby install.rb

# アンインストール (configレポジトリ + 依存ライブラリ)
ruby uninstall.rb

# ログファイル記録場所、フォルダの作成
ruby log_folder.rb

# 開発時、init.vimに書く
set runtimepath+=~/phantom

# Vim-Plugを利用するときに追加
Plug 'takkii/phantom'
```

_以上_