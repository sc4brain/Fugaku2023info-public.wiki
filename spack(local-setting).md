# 参考ページ　　<br>
富岳マニュアル<br>
https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/FugakuSpackGuide/intro.html　<br>
abxiマニュアル<br>
https://docs.abci.ai/ja/tips/spack/　<br>　
富岳にdonkeycarパッケージをインストールする<br>
https://qiita.com/hara2dev/items/3a3c3a314708033eca83<br>
# 概要
[Spack](https://spack.io/)とは、Lawrence Livermore National Laboratoryで開発されている高性能計算向けのソフトウェアパッケージ管理システムです。 Spackを使うことにより、同一ソフトウェアをバージョン、設定、コンパイラを様々に変えて複数ビルドし、切り替えて使うことができます。<br>
# 導入　　<br>

basedir 　　<br>
~/work/localspack　　<br>
で 　　
git clone https://github.com/RIKEN-RCCS/spack.git　　<br>
cd spack　で　　<br>
~/worklocals packk/spackに移動　<br>　
 git checkout fugaku-v0.17.0　　<br>
. ./share/spack/setup-env.sh (参考ページはパスが間違っている)　　<br>
spack compilers　　<br>
して富士通コンパイラとGCCが表示されることを確認　　<br>

＃ 設定　　<br>
~/.spackを作成　（700ならOK）
~/.spack/upstreams.yaml 
に
upstreams:
  spack-public-instance:
    install_tree: /vol0004/apps/oss/spack/opt/spack
を設定
. ~/work/localspack/spack/share/spack/setup-env.sh
でspack環境へ。
spack repo add /vol0004/apps/oss/spack/var/spack/repos/local
> ~/.spackに repos.yamlが追加される

~/.spack/linux　フォルダを作成
cp /vol0004/apps/oss/spack/etc/spack/packages.yaml ~/.spack/linux/
logout >login後
もう一度
. ~/work/localspack/spack/share/spack/setup-env.sh　（このコマンドはスクリプトとして保存しておくべき）
でspack環境にはいって状態確認

# 使用方法
