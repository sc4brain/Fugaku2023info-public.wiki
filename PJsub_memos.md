##### 8.8.1 環境変数およびpjsubオプション  
- 'pjsub -x PJM_LLIO_GFSCACHE=パス名' 使用する第二ストレージを指定 
  - 指定可能なパス名は/vol0002,/vol0003,/vol0004,/vol0005,/vol0006  
- 'pjsub -x PJM_LLIO_SHAREDTMP=パス名' 共有テンポラリ領域のMDTとして利用するvolumeを指定  
- '#PJM -g <groupname>   '　が必要らしい   