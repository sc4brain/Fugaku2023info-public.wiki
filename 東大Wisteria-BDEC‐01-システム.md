* system
Wisteria-O(Odyssey) 
ほぼ富岳互換　
FCC/ICC pjsub 

Wisteria-A(Aquarius)
インテル　nvidia gcc

* ログイン
ssh [USERNAME]@wisteria.cc.u-tokyo.ac.jp (ログインノード)
* > > 
* ジョブ実行
** jupyterHUb
https://wisteria08.cc.u-tokyo.ac.jp:8000/jupyterhub/　　で仮想端末。
pysub [option] LINENO [,LINENO…][-LINENO]
で実行
**Apache Guacamole 環境(vncserver)
* ストレージ領域
** 今日ファイル領域（基本のプログラムとデータ）
 /work/グループ名/ユーザー名
 /work/グループ名/share　シェア
homeディレクトリへのアクセスが計算ノードからは必須のときは　ホームをchhome コマンドで/work/グループ名/ユーザー名　などに設定する
** 高速ファイルシステム
/data/scratch/グループ名/ユーザー名  temporal 一週間できえる
/data/perm/グループ名/ユーザー名 　きえない

* コンパイラ
** 環境設定
odysseyむけ
[username@wisteria01 work]$ module load odyssey
aquariusむけ
[username@wisteria01 work]$ module load aquarius
のあと
[username@wisteria01 work]$ module load cuda
[username@wisteria01 work]$ module load gcc
[username@wisteria01 work]$ module load ompi
（MPI 並列でNVIDIA CUDA SDK を使用する設定）

[username@wisteria01 work]$ module load nvidia
[username@wisteria01 work]$ module load ompi
（NVIDIA HPC SDK のコンパイラおよびOpenMPI ライブラリを使用する設定）
* ジョブ管理
** 基本psjub
にコンプレックスリソースグループ「regular-o」または「regular-a」を指定した場合は、ノード数に応じて自動
的にリソースグループが選択されます。
**inteactive
*** 最小
interactive-o
share-interactive
pjsub --interact -g group1 -L rscgrp=interactive-a,node=1
*mpiexec 

* プロファイラ
表 6-1 Wisteria/BDEC-01 システムで利用可能な開発ツール一覧
ソフトウェア名称 対象システム 概要
プロファイラ Odyssey Fujitsu Development Studio の性能情報計測ツール
並列実行デバッガ Odyssey Fujitsu Development Studio のデバッグツール
統合開発環境 Odyssey Eclipse にFujitsu Development Studio 向け機能を拡張し
たコンパイル・ジョブ実行などを操作可能なツール
VTune プロファイラー Aquarius Intel OneAPI のパフォーマンス分析ツール
Arm DDT Aquarius C/C++/Fortran90 向けデバッガー
Arm MAP Aquarius C/C++/Fortran90 向けプロファイラー


