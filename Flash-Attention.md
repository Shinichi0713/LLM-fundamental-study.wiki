## Purpose
フラッシュアテンションの仕組みについて理解、合わせて実装法、効果について確認する

## Background
TransformerがNNのデファクトスタンダードとなっている。  
Transformerを支える技術がScaled Dot-Product Attention (SDPA)。  
SDPAには優れた機構であると同時に、長い系列を扱う時に駅山稜が膨大となるという欠点がある。  
上記課題に対して、アテンションに制限を加えて疎にしたり、ソフトマックス部分を置き換えることなどにより、計算量を下げる様々な方法が提案されてきた。  
Flash Attentionは計算の内容自体は元のSDPAと同じ。だけど、計算アルゴリズムとGPUメモリへのあくせす方法を工夫することで、GPUメモリ使用量を系列長に対して線形に抑え、計算速度も速くなるという手法。  
ちなみに、Hugging Faceには以下のように記載されている。  
> In practice, there is currently absolutely no reason to not use Flash Attention if available. The algorithm gives mathematically the same outputs, and is both faster and more memory-efficient.
ということで、使える状況であれば使うべき。(出力に変化はないので)

## attention machanizm

![image](https://github.com/user-attachments/assets/117c7483-4510-4b2f-a3a7-258fb972c2b0)















## 参考
flash attention accelerate generative ai revolution  
https://www.youtube.com/watch?v=gBMO1JZav44

Flash Attentionを使ってLLMの推論を高速・軽量化できるか？  
https://qiita.com/jovyan/items/11deb9d4601e4705a60d

論文
https://arxiv.org/abs/2205.14135