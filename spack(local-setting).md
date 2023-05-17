# 参考ページ　　<br>
https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/FugakuSpackGuide/intro.html　<br>
https://docs.abci.ai/ja/tips/spack/　<br>　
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

＃設定　　<br>
