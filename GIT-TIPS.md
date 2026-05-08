[GitHubを使うために必要なgit初期設定・GitHubアカウント作成等設定手順](https://gktechblog.com/blg078/)  

[Git 演習](https://github.com/kaityo256/github)  
[Git、GitHubを教える時に使いたい資料まとめ](https://qiita.com/yuyakato/items/41751848add5dfd5289c)  

---- git push 　
```
例　originに　localのfugaku_isend_devブランチ　を送る。  
 git push origin  fugaku_isend_dev  
また　-u（--set-upstream）をつけることも可能。
 git -u push origin  fugaku_isend_dev 
これをやると　以後　git push origin　だけでよくなる  
```
git pull 特定のローカルブランチに特定のリモートブランチの差分をpullする　　

$ git pull origin add-whitespace-mode:test

---
アップストリームブランチ（追跡ブランチ）のせってい  
```
git push origin myfeature     # まず push（-u なし）
git branch --set-upstream-to=origin/myfeature  # 後から追跡設定
git branch --set-upstream-to=origin/myfeature l2 #ローカルブランチ l2 に、リモート origin/myfeature を追跡ブランチとして設定　　
```
-----
[git push時のユーザー名とパスワード入力を省略する](https://qiita.com/does_not_exist/items/78932ad77c4033575420) 
ローカルリポジトリの.git/configでoriginの設定を変更する。　
```
[remote "origin"]
	url = https://username:pass-token@gitlab-hogehoge.git
```
 ----ローカル操作
[Gitでソースを消す方法](https://qiita.com/yoichi22/items/71272835ebc3d1b57241)  
[git clean のオプションについてのまとめ](https://gotohayato.com/content/104/)  
------
git clean -fd untracked file の全削除 

git reset --hard　trackedファイルの巻き戻し。 


---- 
---- git statusの活用
# .txt ファイルの変更（追跡されているファイル）だけを表示
git status | grep "\.txt$"

# ステージングされている（add済み）ファイルから.jsだけを表示
git status -s | grep "^M.*\.js$"


