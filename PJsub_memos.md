#### man pjsub  
- -x "variable=value  変数指定  
- -X 環境変数読み込み　PJM_O_変数名　に変換  
- {-o|--out} pathname 標準出力指定  
- --mpi x＝y　MPIジョブのパラメータ指定  
- {-L|--rsc-list} "resource=value" リソース関係のパラメータ指定  
- --llio "param=value[,...]"   Lightweight Layered IO-Accelerator (LLIO) 機能のパラメーターを指定  
-  --comment comment コメント付加
##### 8.8.1 環境変数およびpjsubオプション  
- 'pjsub -x PJM_LLIO_GFSCACHE=パス名' 使用する第二ストレージを指定 
  - 指定可能なパス名は/vol0002,/vol0003,/vol0004,/vol0005,/vol0006  
- 'pjsub -x PJM_LLIO_SHAREDTMP=パス名' 共有テンポラリ領域のMDTとして利用するvolumeを指定  
- '#PJM -g <groupname>   '　が必要らしい  

####  [8.6. I/Oのプロファイリング](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/use_latest/LayeredStorageAndLLIO/IOprofiling.html#i-o)  
- 8.6.1. LLIO性能情報
1. ジョブ投入時に--llio perfオプションを指定してジョブ実行します。  
1. ジョブ終了後、LLIO性能情報が出力されていることを確認します。  
'例) <jobname>.<jobid>.llio_perf'  
1. LLIO性能情報から各領域の状況を確認します  
#### [8.5. 留意事項](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/use_latest/LayeredStorageAndLLIO/LLIOconsiderpoints.html#llioconsiderpoints)  
- ジョブが同時にopenする最大ファイル数は、LLIOが提供する3つの領域の合計で、1,024 * (ジョブが使用する計算ノード数)以下  
-l lio_transferで転送し共有ファイルとして利用する場合は、異なるファイルとしてカウント
- 同一のファイルを複数の計算ノードからopenする場合は、計算ノード数によらず1ファイルとしてカウント  
- 同一ファイルを利用するプロセスが存在するノード数7,000以下にする  
- 同一ファイルを利用するプロセスの総数が28,000以下にする  
#### [8.5.1.2. ファイルの WRITE について](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/use_latest/LayeredStorageAndLLIO/LLIOconsiderpoints.html#id7)[¶](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/use_latest/LayeredStorageAndLLIO/LLIOconsiderpoints.html#write)  
- 1つのディレクトリ配下に作成するファイル・ディレクトリの数は、10万個まで
  -同時に作成を行う場合は、1000個まで  
  
    例) 1000 ランクごとにディレクトリを変えて出力する指定  
    mpiexec -stdout-proc ./%/1000R/%j.stdout \  
    -stderr-proc ./%/1000R/%j.stderr ./a.out  

#### [ジョブ運用ソフトウェア エンドユーザ向けガイド](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/manuals/jos/j2ul-2534-01z0.pdf)  
##### 2.3.2.10バッチジョブの標準出力、標準エラー出力ファイルの指定  
- 標準出力指定 '-o filename' or  --out xxx  
- 標準エラー出力指定　-e filename or -err xxx  
- 標準エラー出力を標準出力に向けます '-j'  
- stats出力先　--spath  
-meta文字
  - ジョブID %j  
  - ジョブ名 %n 
　- ランク番号　%r (ただし　spawnないとき）  
  - %/Nr ランク番号やspawn番号を数値N単位で切り捨て  
    - バルク番号　%b　(バルクジョブ使用時)
- 例　1  
’$ pjsub -o '%j[%b].stdout' -e '%j[%b].stderr'’  

- 例　2  
    export PLE_MPI_STD_EMPTYFILE=off # 標準出力/標準エラー出力への出力がない場合はファイルを作成しない  
    mpiexec -stdout-proc ./output.%j/%/1000r/stdout -stderr-proc  
    ./output.%j/%/1000r/stderr ./a.out  
  [_LNlogin]$ ls -F output.jobid/  
    0/  1000/  2000/  3000/  ...  
　　[_LNlogin]$ ls -F output.jobid/0/  
  stderr.1.0 stderr.1.1 ... stderr.1.999  
  stdout.1.0 stdout.1.1 ... stdout.1.999  
##### 参照  
[6.4.3.大規模ジョブ実行時の標準出力／標準エラー出力の指定について](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/use_0.9/MPI/HowToSpecifyStdoutStderrForHugeJobs.html)  
[6.4.1. 標準出力／標準エラー出力／標準入力の指定方法](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/use_0.9/MPI/HowToSpecifyStdoutStderrStdin.html)  
