### links
- [8.2.4. 共通ファイル配布機能 (llio_transfer)](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/use_latest/LayeredStorageAndLLIO/TheSecondLayerStrage.html?highlight=transfer#llio-transfer)

- [8.2.4.2. 共通ファイル配布のヒント](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/use_1.08/LyeredStorageAndLLIO/TheSecondLayerStrage.html#id9)  

# キャッシュによる先読み  
- 事前準備  
-- **容量**  第2階層ストレージのキャッシュ領域 = 87GiB - (ノード内テンポラリ領域 + 共有テンポラリ領域)なので未設定なら87 GB使える  
- **ファイル配布**  llio_transferで対象fileをひとつずつ指定  
    'yourPATH=/your/folder'  
    'yourexe=nrniv -mpi'  
    llio_transfer ${CACHEPATH}/${yourexe}  

