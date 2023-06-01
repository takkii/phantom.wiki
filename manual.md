### Phantom

> realの開発版、現在はPHPに対しての入力補完リスト。

※ どちらも辞書を読み込み、単語数を増やす。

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

# Write to init.vim etc.
set runtimepath+=~/phantom

# Use Vim-Plug.
Plug 'takkii/phantom'
```

_以上_