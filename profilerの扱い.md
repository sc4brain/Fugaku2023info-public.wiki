-[プロファイラ使用手引書古い版](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/manuals/tcsds-1.2.34/lang/Tool/j2ul-2568-01z0.pdf)  
-[プロファイラ使用手引書　最新版　2024/3](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/manuals/tcsds-1.2.40/lang/Tool/j2ul-2568-01z0.pdf)  

- [「富岳」利用セミナー（中級編）単体性能の最適化手法2（Part3）](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/guidances/Fugaku_tuning_seminar_part3_202409.pdf)
- [「富岳」利用セミナー（中級編）第二部 （Part2）](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/guidances/Fugaku_tuning_seminar_part2_202407.pdf)
- [「富岳」利用セミナー（中級編）第一部 （Part1）](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/guidances/Fugaku_tuning_seminar_part1_202406.pdf)

-[以下のものは、fipp/fappで性能を取得することはできません。](https://www.fugaku.r-ccs.riken.jp/faq/20220301_01)

1. 富士通コンパイラにて構築されていない一般のコマンドなどを測定対象にしている (例: hostname)
2. シェルスクリプトを測定対象にしている (例: ワークフロー)
3. system関数のようなプログラム内部でプロセスを生成している (例: 「京」などで提供されていたmsh)
4. RPATH属性に言語系ライブラリパスを含んでいる (-Wl,-rpath,/opt/FJSVxtclanga/tcsds-1.2.34/lib64)
5. pthreadによるthread並列をしている (-lpthread)