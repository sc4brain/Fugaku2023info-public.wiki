-[プロファイラ使用手引書古い版](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/manuals/tcsds-1.2.34/lang/Tool/j2ul-2568-01z0.pdf)  
-[プロファイラ使用手引書　最新版　2024/3](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/manuals/tcsds-1.2.40/lang/Tool/j2ul-2568-01z0.pdf)  
- チューニング講習会資料
- [「富岳」利用セミナー（中級編）単体性能の最適化手法2（Part3）](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/guidances/Fugaku_tuning_seminar_part3_202409.pdf)

    第一部で取り上げなかったCPU単体性能のFortranでの各種最適化
手法を取り上げます。
- [「富岳」利用セミナー（中級編）第二部　MPI・LLIO編  （Part2）](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/guidances/Fugaku_tuning_seminar_part2_202407.pdf)

    第二部では並列性能最適化に向けて、通信やI/Oの最適化の際に考
慮すべき事項を取り上げます。効率的な通信やI/Oのためのノード
やプロセスの配置に関する各種事項、「富岳」のストレージ構
成、I/O性能を最適化・高速化する技術であるLLIOの機能概略、
MPI通信性能情報（MPI統計情報）の採取方法、及び「富岳」の
MPI通信に固有な事項を説明しています。
- [「富岳」利用セミナー（中級編）第一部　プロファイラと単体性能の最適化手法1 （Part1）256P](https://www.fugaku.r-ccs.riken.jp/doc_root/ja/guidances/Fugaku_tuning_seminar_part1_202406.pdf)

    第一部ではCPU単体性能最適化の中で特に重要な最適化手法である
SIMD化、ソフトウェアパイプライニング、プリフェッチについ
て、概念説明やプロファイラを用いて最適化の効果を確認する方
法を説明しています。
  
- 第二部： 
  
- 第三部　：単体性能の最適化手法2  




-[以下のものは、fipp/fappで性能を取得することはできません。](https://www.fugaku.r-ccs.riken.jp/faq/20220301_01)

1. 富士通コンパイラにて構築されていない一般のコマンドなどを測定対象にしている (例: hostname)
2. シェルスクリプトを測定対象にしている (例: ワークフロー)
3. system関数のようなプログラム内部でプロセスを生成している (例: 「京」などで提供されていたmsh)
4. RPATH属性に言語系ライブラリパスを含んでいる (-Wl,-rpath,/opt/FJSVxtclanga/tcsds-1.2.34/lib64)
5. pthreadによるthread並列をしている (-lpthread)