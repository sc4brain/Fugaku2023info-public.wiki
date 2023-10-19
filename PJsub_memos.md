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
- '#PJM -g /<groupname>   '　が必要らしい  


