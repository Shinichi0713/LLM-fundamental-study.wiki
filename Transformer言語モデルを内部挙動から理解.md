## イントロ
Transformerモデルについて考える

## コンテンツ
周りの情報を、まとめて、注意機構に混ぜましょう
![image](https://github.com/user-attachments/assets/c8f75d1c-0cb7-46ec-b8d1-7386358351ec)

![image](https://github.com/user-attachments/assets/547d122a-b582-4be8-b1ed-0bb5e46d6a2e)

アテンション重み＝モデルのごく一部のみに注目した分析が可能となる
表現同士を混ぜ合わせて単語表現を更新する。

ある単語が、どの単語に注目したかを確認することが出来ている。
![image](https://github.com/user-attachments/assets/f3a6ac0b-3ad8-48f0-b40f-66f834b9beed)

一部の注意機構のアテンションが特定の単語の関係性に注目が集まっている。
→モデルは中の言語構造を注意しているのではないか。

![image](https://github.com/user-attachments/assets/a9094b02-5af8-4bd1-b01f-3d0b75e63c15)

どのトークンもCLSにかなり大きな注意が向く。
全体の90%以上の重みが文頭トークンに集中している。→違和感を感じる。

![image](https://github.com/user-attachments/assets/a44f447f-7359-4933-a827-2c7ab2c06ad6)

## 分析の拡張
処理をひとまとまりに式変形してみた。

![image](https://github.com/user-attachments/assets/61fd2729-290b-46ad-96ef-ea2ca078bf2b)

ノルムは、どれほど情報を混ぜたかを図ることが出来る。
一番出来上がりに大きな影響を持つベクトルは何か？

アテンションのみを見ていると、アテンション重みが偏っている。
しかしノルムを見ると、変な箇所への注目がほとんどないことが分かった。
実態は、きちんと言語に注目が掛かっていた。

![image](https://github.com/user-attachments/assets/17e483fe-6e57-4b75-b219-75f50fea975d)

特殊tokenから情報はほとんどとってきていない。→no-operation
注意機構が欲しい情報がない時に、特殊tokenにアテンションをかけている。
原因は、ソフトマックスで書くヵ所にトータル重み1とするような働きを持っている。

![image](https://github.com/user-attachments/assets/3c966a6b-83b8-425b-a2fd-f3512b654883)

分母に+1するだけで、合計1に割り振る制約がなくなる→expが非常に小さい時に、全体に0の重みを割当てることが出来るようになる。

![image](https://github.com/user-attachments/assets/f4b1528a-6aa9-4803-b69f-44a07909d5fa)

## 分析スコープを層全体まで拡大
FFNはパラメータに知識を記憶して、単語表現に意味を追加している。
![image](https://github.com/user-attachments/assets/5fc307c7-9524-4e29-8f9e-7d9da3e58f45)
W'は後ろから注目することが出来る→FFNも混ぜ合わせに寄与
![image](https://github.com/user-attachments/assets/ce5883c5-7225-4ae3-a0f2-367f1a96ba44)

FFNは中に存在している。
最終的にベクトル和という形に表現することになる。
→ノルムにより、どこからどこまで混ぜ合わせが起きているかを計測する
![image](https://github.com/user-attachments/assets/556dc89e-76a6-4810-a975-4bd38dac15a7)

特に混ぜ合わせが増幅したペアを確認すると、大方7カテゴリの特徴的なカテゴリが出来た。
レイヤごとに挙動が異なる。
FR/ARはランダムにとってきた。
FFNは特徴的な合成をしていそう。→サブワードのような表層的な言葉のつながりをみてる。後半になると、意味的に関係を持つペアにアテンションが掛かり易くなる。
![image](https://github.com/user-attachments/assets/06b6bd84-ee92-4a2b-ad7c-20a87d14246d)

FFNは知識を記憶し、表現に追加する機構ではなく、関係の深いペアの合成を強める機構と解釈することも出来るのではないか？
