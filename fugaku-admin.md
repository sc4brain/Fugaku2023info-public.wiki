2022/4/1よりホーム領域の制限値を20 GiB，6000 i-nodeに設定しました．使用量が超過している場合は以下の対処をお願いします．  
[確認方法]  
• データ使用量確認  
 accountd  -g ＜グループ名＞  
グループの共通ディスクの権限と使用量がでる
 accountd  
個人の使用量がでる（つまりhomeディレクトリを含む）
 accountd  -i -g ＜グループ名＞  
グループのinodeの使用量がでる
[3.1.8. ユーザ課金情報表示（ディスク）](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/support_tool/3_SystemManagement/3-1-8_AccountD.html)  



accountd -i  
個人のinode使用量がでる  
 accountj -g ＜グループ名＞  
計算時間使用量がでる  

accountj -r 1 -h -g ＜グループ名＞  
グループの計算時間の使用量がrunningのものを含めて　ノード時間単位ででる  

 chkdiskspace -g ＜グループ名＞  
グループのディスクスペース利用がディスク毎に表示    

pwd -P 現在のディレクトリの実体を表示  

フォルダ以下のinodeを調べる  
> ` for dir in `ll|grep ^d|grep -v "\./"|awk '{print $9}'`; do echo  `find ./$dir -true|wc -l` `pwd`/$dir; done | sort -`
http://tagutagu.com/blog/view/28  
> find . |wc -l がわかりやすい.


-通常  
 accountj -g グループ名 
単位はMEGA‐秒
https://www.fugaku.r-ccs.riken.jp/doc_root/ja/user_guides/support_tool/3_SystemManagement/3-1-7_AccountJ.html  

- pjstat 
1. history  
 pjstat --history day=10 --data  
10日間の過去のジョブ投入を　,区切りで表示  
２. fulldata　　
pjstat --data  
,区切りのテクストとして表示される。これでファイル名がフルで表示できる。  