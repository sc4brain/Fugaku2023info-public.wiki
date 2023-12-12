# 参考ページ　　<br>
## マニュアル類<br>
[富岳マニュアル](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/FugakuSpackGuide/intro.html)<br>
<br>
[abxiマニュアル](https://docs.abci.ai/ja/tips/spack/)<br>
　<br>
[富士通マニュアル](https://doc.cloud.global.fujitsu.com/lib/common/jp/hpc-user-manual/Spack/)  <br>
[spack 公式](https://spack.readthedocs.io/ja/latest/index.html)  

## blog系<br>
[富岳にdonkeycarパッケージをインストールする](https://qiita.com/hara2dev/items/3a3c3a314708033eca83)<br>
<br>

[パッケージマネージャspackについて調べる．](https://zenn.dev/hishinuma_t/articles/package_spack)<br>
  
spackを使った再現可能な環境の構築① [spack environment]<br>
https://www.nabe-intl.co.jp/takeruboost/spack%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E5%86%8D%E7%8F%BE%E5%8F%AF%E8%83%BD%E3%81%AA%E7%92%B0%E5%A2%83%E3%81%AE%E6%A7%8B%E7%AF%89%E2%91%A0-spack-environment/<br>
https://www.exa-corp.co.jp/technews/download/EVF2021_2-3.pdf<br>
https://github.com/coolerking/spack_tutorial_v0.16.2_jpn<br>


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
指定方法
ハッシュ
 /に続いてハッシュを指定  
spack uninstall /ffwtsvk  
spack load lammps /vr5iwt5  
名前  
名前@ヴァージョン%コンパイラ  
例 openmpi@4.1.3 %gcc@12.2.0   


