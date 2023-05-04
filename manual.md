### 環境構築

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

# Use Vim-Plug (Now, not use. because Private repo).
Plug 'takkii/phantom'
```

_以上_