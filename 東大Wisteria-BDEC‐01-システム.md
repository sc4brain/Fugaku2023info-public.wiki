* [top page](https://www.cc.u-tokyo.ac.jp/supercomputer/wisteria/service/)  
 * [利用支援ポータル](https://wisteria-www.cc.u-tokyo.ac.jp/cgi-bin/hpcportal.ja/index.cgi)  

 * matlab > 利用支援ポータル 「ドキュメント閲覧」-「MATLAB 利用方法」のページにマニュアル 　
 * [第199回 お試しアカウント付き並列プログラミング講習会「Wisteria実践」（Aquariusは後半部）](https://www.cc.u-tokyo.ac.jp/events/lectures/199/20230214-2.pdf#page=29.00)   
 * [2021 python導入](https://www.cc.u-tokyo.ac.jp/public/VOL23/No6/12_202111Python.pdf)
 * [conda 備忘録: スパコンとUbuntuで Python環境構築](https://qiita.com/jsasaki/items/c807e155753468a0cfbc)   


# system  
** Wisteria-O(Odyssey)   
ほぼ富岳互換 FCC/gcc  
** Wisteria-A(Aquarius)  
インテル　nvidia gcc  
[ソフトウェア仕様](https://www.cc.u-tokyo.ac.jp/supercomputer/wisteria/system.php#software)  

# ログイン  
ssh [USERNAME]@wisteria.cc.u-tokyo.ac.jp (ログインノード)  * > > 
# ジョブ実行  
## 基本はpsjub  
 
<details> 

<summary>***aquarious 例　Aquarius用MPI並列ジョブ（Intel MPI）</summary>

`#!/bin/sh`
`#------ pjsub option --------#`  
`#PJM -L rscgrp=regular-a`  
`#PJM -L node=2`  
`#PJM --mpi proc=72`  
`#PJM -L elapse=1:00:00`  
`#PJM -g group1`  
`#PJM -j`  
`#------- Program execution -------#`  
`module load intel`  
`module load impi`  
`mpiexec.hydra ./a.out`  

</details>
<details> 

<summary>*** odessey 例 </summary>
        
`#!/bin/sh`  
`#------ pjsub option --------#`  
`#PJM -L rscgrp=regular-o`  
`#PJM -L node=2`  
`#PJM --mpi proc=96`  
`#PJM -L elapse=1:00:00`  
`#PJM -g group1`  
`#PJM -j`  
`#------- Program execution -------#`  
`mpiexec ./a.out`  
</details>
「regular-o」または「regular-a」を指定した場合は、ノード数に応じて自動的にリソースグループが選択されます。　　
  
  
## inteactive　job 例    
  
~~pjsub --interact -g group1 -L rscgrp=interactive-a,node=1　--mpi proc=36~~  
 `pjsub --interact --mpi "proc=36" -g hp230164a -L rscgrp=interactive-a, -L "node=1"`  
`pjsub --interact -g group1 -L rscgrp=interactive-o,node=1 --mpi proc=48`  

## jupyterHub  
https://wisteria08.cc.u-tokyo.ac.jp:8000/jupyterhub/　　で仮想端末。  
pysub [option] LINENO [,LINENO…][-LINENO]  
で実行.  
**Apache Guacamole 環境(vncserver)  
  
# ストレージ領域  
## 今日ファイル領域（基本のプログラムとデータ）  
` /work/グループ名/ユーザー名`
 `/work/グループ名/share　シェア`
homeディレクトリへのアクセスが計算ノードからは必須のときは　ホームをchhome コマンドで/work/グループ名/ユーザー名　などに設定する
## 高速ファイルシステム  
`/data/scratch/グループ名/ユーザー名  temporal 一週間できえる`
`/data/perm/グループ名/ユーザー名 　きえない`

# コンパイラ  
## 環境設定  
### odysseyむけ  

[username@wisteria01 work]$ module load odyssey  
### aquariusむけ  
[username@wisteria01 work]$ module load aquarius  
のあと  
[username@wisteria01 work]$ module load cuda  
[username@wisteria01 work]$ module load gcc  
[username@wisteria01 work]$ module load ompi  
（MPI 並列でNVIDIA CUDA SDK を使用する設定）  

[username@wisteria01 work]$ module load nvidia  
[username@wisteria01 work]$ module load ompi  
（NVIDIA HPC SDK のコンパイラおよびOpenMPI ライブラリを使用する設定）  

# 実行・mpiexec  

# プロファイラ  
表 6-1 Wisteria/BDEC-01 システムで利用可能な開発ツール一覧  
ソフトウェア名称 対象システム 概要  
プロファイラ Odyssey Fujitsu Development Studio の性能情報計測ツール  
並列実行デバッガ Odyssey Fujitsu Development Studio のデバッグツール  
統合開発環境 Odyssey Eclipse にFujitsu Development Studio 向け機能を拡張したコンパイル・ジョブ実行などを操作可能なツール  
VTune プロファイラー Aquarius Intel OneAPI のパフォーマンス分析ツール  
Arm DDT Aquarius C/C++/Fortran90 向けデバッガー  
Arm MAP Aquarius C/C++/Fortran90 向けプロファイラー  


