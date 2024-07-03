


# 概要
[Spack](https://spack.io/)とは、Lawrence Livermore National Laboratoryで開発されている高性能計算向けのソフトウェアパッケージ管理システムです。 Spackを使うことにより、同一ソフトウェアをバージョン、設定、コンパイラを様々に変えて複数ビルドし、切り替えて使うことができます。<br>
# 導入
## installまで
<details>
>basedir 　　<br>
>~/work/localspack　　<br>
>で<br>
>git clone https://github.com/RIKEN-RCCS/spack.git　　<br>
>cd spack　で　　<br>
>~/worklocals packk/spackに移動　<br>　
> git checkout fugaku-v0.17.0　　<br>
>. ./share/spack/setup-env.sh (参考ページはパスが間違っている)　　<br>
>spack compilers　　<br>
して富士通コンパイラとGCCが表示されることを確認　　<br>
</details>
## settingまで

<details>
~/.spackを作成　（700ならOK)<br>
~/.spack/upstreams.yaml <br>
に<br>
upstreams:<br>
  spack-public-instance:<br>
    install_tree: /vol0004/apps/oss/spack/opt/spack<br>
を設定<br>
. ~/work/localspack/spack/share/spack/setup-env.sh<br>
でspack環境へ。
spack repo add /vol0004/apps/oss/spack/var/spack/repos/local
> ~/.spackに repos.yamlが追加される

~/.spack/linux　フォルダを作成
cp /vol0004/apps/oss/spack/etc/spack/packages.yaml ~/.spack/linux/
logout >login後
もう一度
. ~/work/localspack/spack/share/spack/setup-env.sh　（このコマンドはスクリプトとして保存しておくべき）
でspack環境にはいって状態確認
</details>
# 使用方法
## ソフト名指定方法
ハッシュ
 /に続いてハッシュを指定  <br>
spack uninstall /ffwtsvk  <br>
spack load lammps /vr5iwt5  <br>
名前  <br>
名前%コンパイラ@ヴァージョン　<br>
例 openmpi@4.1.3 %gcc@12.2.0   <br>
Variants 指定　name=<value> <br>
例　spack load screen arch=linux-rhel8-a64fx<br>

## public instanceでの使用  <br>
[spack find options](https://spack.readthedocs.io/ja/latest/command_index.html?highlight=find%20#spack-find)<br>
-$ spack find -x --explicit 利用可能なソフトの一覧<br>
-$ spack find -d --deps 詳細情報表示<br>
-$ spack find -l --long　依存関係の違いのみ表示<br>
-$ spack find -f --show-flags compilerフラグ表示<br>
-$ spack find -dfl のような表記も可能<br>
$ spack load  利用可能にする（パスの改変）<br>
$spack unload  利用不能にする（追加パスの削除）<br>

## local instance での新しいインストール関連 <br>
$ spack list インストール可能なソフトのリスト<br>
$ spack info 詳細情報の表示<br>
$ spack install インストール<br>
$ spack uninstall アンインストール<br>

## FAQ
xos LPG 2002 - Failed to map HugeTLBfs for data/bss: がでる場合  
export LD_LIBRARY_PATH=/lib64:$LD_LIBRARY_PATH　で無視できます。  




# 参考ページ　　<br>
## マニュアル類<br>
[富岳マニュアル](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/FugakuSpackGuide/intro.html)<br>
<br>
[abxiマニュアル](https://docs.abci.ai/ja/tips/spack/)<br>
[富士通マニュアル](https://doc.cloud.global.fujitsu.com/lib/common/jp/hpc-user-manual/Spack/)  <br>
[spack 公式](https://spack.readthedocs.io/ja/latest/index.html)  
<br>
[git-repo(Spack 公式ドキュメント v0.16.2 をもとにチュートリアルの翻訳)](https://github.com/coolerking/spack_tutorial_v0.16.2_jpn)<br>
## blog系<br>
[富岳にdonkeycarパッケージをインストールする](https://qiita.com/hara2dev/items/3a3c3a314708033eca83)<br>
<br>
[パッケージマネージャspackについて調べる．](https://zenn.dev/hishinuma_t/articles/package_spack)<br>
  
[spackを使った再現可能な環境の構築① [spack environment]](https://www.nabe-intl.co.jp/takeruboost/spack%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E5%86%8D%E7%8F%BE%E5%8F%AF%E8%83%BD%E3%81%AA%E7%92%B0%E5%A2%83%E3%81%AE%E6%A7%8B%E7%AF%89%E2%91%A0-spack-environment/)<br>
<br>
[富岳の使い方～富岳で機械学習～株式会社エクサ堀 扶](https://www.exa-corp.co.jp/technews/download/EVF2021_2-3.pdf)
2021年10月20日 新規作成
2021年10月28日 第4版
<br>
<br>
