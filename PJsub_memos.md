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