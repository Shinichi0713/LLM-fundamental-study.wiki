## 概要
ModernBERTは2018年に発表されたBERTの後継であり、Answer.AIとLightOnによって開発されました。  
今回発表されたModernBERTはbaseとlargeの2種類です。  
[ModernBERT-base](https://huggingface.co/answerdotai/ModernBERT-base)：22層、149億パラメータ
[ModernBERT-large](https://huggingface.co/answerdotai/ModernBERT-large)：28層、395億パラメータ

ModernBERTは従来のBERTに比べて高速・高性能で長文処理が可能です。  

![image](https://github.com/user-attachments/assets/35054c44-2f64-4070-8b1f-63f9fc443bd7)

ModernBERTはGLUEスコアが高く処理時間も短いため、効率の良いモデルと言えます。実用性が高く、特にリソースに限りのある環境や高速処理が求められるタスクにおいてModernBERTは実力を発揮するでしょう。

>GLUEスコア：英語圏における自然言語のベンチマーク。同義語の言い換えや質疑応答といった言語に関するテストデータが含まれていて、総合的な言語能力のスコアを算出する。10種類のタスクから構成されています。

## ModernBERTの処理速度
ModernBERTの処理速度が高速になった理由として3つの技術。  
- UnpaddingとSequence Packing
- Alternating Attention
- Flash Attention
各技術についての説明は以下通り。  

#### UnpaddingとSequence Packing
モデルが処理するデータには、通常、ミニバッチ間でシーケンスの長さを揃えるためにパディングトークンと呼ばれる不要なトークンが挿入されます。  
Unpaddingは、これらのパディングトークンを除去し、実際に意味のあるトークンのみを処理する手法です。  

Sequence PackingはUnpaddingと併用される技術であり、モデルの計算リソースを効率化するためにシーケンスを埋め込む手法です。  


