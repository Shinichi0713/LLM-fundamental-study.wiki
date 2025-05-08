## AIエージェント機能開発とは？
複数のAIエージェントを組合わせることで実現する。

ユーザー入力に基づいて適切なエージェントにクエリを動的にルーティングするインテリジェントな意図分類を提供。

PythonとTypeScriptの両方の言語をサポートしており、さまざまなエージェントからのストリーミングおよび非ストリーミングの両方の応答に対応。

## Multi-Agent Orchestratorの特徴

* インテリジェントな意図分類
Multi-Agent Orchestratorは、ユーザー入力の内容と会話のコンテキストを分析し、最適なエージェントにクエリを動的にルーティングします。これにより、異なる分野やタスクに特化した複数のエージェントが効率的に活用
* 柔軟なエージェント応答
エージェントからのストリーミング応答と非ストリーミング応答の両方をサポートします。この機能により、リアルタイムの対話が必要なシナリオやバッチ処理が適したケースのいずれにも対応可能
* コンテキスト管理
このフレームワークは、エージェント間で会話コンテキストを共有し、複雑なマルチターン会話を一貫性を持って処理
* 拡張可能なアーキテクチャ
特定のニーズに応じて、容易に新しいエージェントを統合したり、既存のエージェントをカスタマイズ
* ユニバーサルデプロイメント
Multi-Agent Orchestratorは、AWS Lambdaやローカル環境、または他のクラウドプラットフォームなど、任意の環境で実行できます。
* 事前に構築されたエージェントと分類子

## AWS bedrock
### AIエージェント導入の現状
〇AIエージェント開発の現状
マネジドサービスを使ったエージェントサービスが作成出来る。

![image](https://github.com/user-attachments/assets/0b0ee787-6fc1-4c96-b5cd-67547dcb6715)

OSSやbedrockを使ってAIエージェントをつくることが出来る。

〇リスクを計測する必要性  
- AIチャットボットの誤解答は企業が責任を負う。  
- マクドナルドは注文がAIによって、間違ってオーダーをとっていた。  
![image](https://github.com/user-attachments/assets/d9ea32c5-6aa5-4bdf-badd-91ea534fe2e6)

以下のような環境化では、リスクを監視する必要がある。  
![image](https://github.com/user-attachments/assets/551393ca-3dbf-4fe7-9cf9-0d80252adf31)

KPIは計測のみで対応までを指示するものではない。  
実績が出ている事例をもとにゴールを共有。  
ML Enablement Workdhopによるチームの組成。  

〇広めるフェーズのチェック
AIエージェントの導入は長期的。

![image](https://github.com/user-attachments/assets/637f7297-42b3-4118-807c-4693f5c82ac3)

サマリ
1. AIエージェントの取り組みは今後10年にわたって続く
2. 生成AIの活用は試す、任せる、広めるの3Step
3. 各ステップの良くある課題を解決するサービス
重要なことは、AIエージェントに取り組んでから、継続出来た人が勝者になる。
そのためには、リスクを分かっている、効果を計測する。

### Weights&Biasesの仕事を楽にするAI Agent開発
自分の仕事を楽にするためのAIエージェントを扱っている。  

情報をコピーして移す。

![image](https://github.com/user-attachments/assets/3d9a703d-e1f4-4a30-b74e-0754149e51c7)
英語文を日本語にして変換する。

開発はamazon bedrock Agent
![image](https://github.com/user-attachments/assets/7ad4d8fc-3873-4d31-bc7f-b027c9885b46)
slackがtrigger→EC2で実行→lambdaのツールを実行

**FC Agent開発の流れとポイント**

![image](https://github.com/user-attachments/assets/1b8b8c13-bb71-4db3-9962-4ecb2732c563)

プロンプトをアップデートして、自分たちの中でプロンプトをアップデートする仕組み。
![image](https://github.com/user-attachments/assets/7fb04962-4fe1-4640-b4dc-31e604368c5c)

### ペアーズにおける評価ドリブンなAIエージェント開発
話者：ML Ops Engineer  
〇AIエージェント現状
AI workflow / AI agentの用途  
障害対応の報告書、社内情報の検索  
AI エージェント：支援の話

〇AI Agentの違い
システムに求められる予測可能性によって、どの程度自律性を持たせることが出来るかによってきます。  
![image](https://github.com/user-attachments/assets/f7c9e1ba-e90f-4335-bb9e-1575a0c2cc7f)

MCPによって、AIがファイルシステムへの操作を行うことが出来るようになる。  
![image](https://github.com/user-attachments/assets/ab3acd08-a8f1-4956-95c4-3eec756b62ea)

LLM Opsの難しさ
![image](https://github.com/user-attachments/assets/8ae6ecf1-fe3c-46b2-bdf8-bab3d97d634a)

LLMの課題
- 出力評価
- 従来のMLOps手法が通用しない
- モデル/プロンプトの出力精度低下

LLMOpsの難しさ
AI Agent時代により、更に課題が出てきた

ペアーズで利用しているMCP KB Retriever Tool  
![image](https://github.com/user-attachments/assets/8ae6ecf1-fe3c-46b2-bdf8-bab3d97d634a)

RAGは準備、クエリ、検索、後処理で改善のアプローチがある。  
![image](https://github.com/user-attachments/assets/3bfd51c6-f171-4151-9fe2-e19c71131235)

オフライン評価のプロセス  
![image](https://github.com/user-attachments/assets/fc526cf2-9f58-48f5-872a-943b110e7b2f)


![image](https://github.com/user-attachments/assets/2a28ffed-1d4b-4b3a-bf3e-d260171a5424)

AI Agentの評価
評価法が先に確立されるべき。  
Ragasで評価、レバレージでアノテーション。  

LLMAs a Judgeでオンライン評価。
評価の性能と、判断の性能は同一モデルでも異なる。

AI Agentの評価と向き合う

![image](https://github.com/user-attachments/assets/db543478-8cb3-4345-b80e-7add75acbeb8)

![image](https://github.com/user-attachments/assets/0894b5f0-8a70-4985-a0c0-5a3780ccecbd)

Langfuse + Mastraでトレーシングする。

最終出力だけでなくLAAJでオンライン評価し、カスタムスコアとして保存。  

<span style="color: blue;">※Agentic Ragが自作AI Agentを行う上でおススメ</span>

### AI coding Agentの効果検証
TIS株式会社  
〇AI coding Agentとは？
AIがコード自動生成、保管、デバッグ、ドキュメント作成を支援するツール  
github copilot、Cursorなど

〇Cline  
bedrockの組合せは利用のハードルが低い。  
![image](https://github.com/user-attachments/assets/199a613e-f208-457d-9f32-ed4216d21916)

チャットに指示を出すとアプリケーションが完成する  
自然言語で指示する。  
AIが即時にコードを提案。  
→エンジニアの役割が、AIに意図を正確に伝える仕事になる可能性がある。  
指示を以下に言語化するかということが重要となる。  

〇MCPサーバー
AWSドキュメンテーションサーバー：何かあるたびにAWSドキュメントを参照することが出来る   
コーディング規約を守らせるということが重要となる→clinerulesなるドキュメントを記載すると実施出来る。  
![image](https://github.com/user-attachments/assets/b0fcbd61-00c4-4bd4-ada4-fc55dfae2235)

メモリバンク：あるタスクで使ったメモリを他のタスクで使うことが出来るようになる。  
![image](https://github.com/user-attachments/assets/abcd7de5-34d9-4085-98a9-4815561acdbb)

〇プロンプトの要件
1. 指示は具体的に書く方が良い。  
2. はじめは小さくつくり、次足ししていくのが良い。
人間は成果物全体を確認して修正してく。  
出来上がったコードが想定通りではなかったら、無駄になってしまうことがある。  
少しづつ作っては保存→継ぎ足して完成を目指す。  
3. clinerulesを解像度高く記載する

〇注意点
1. コストはあっという間に積みあがっていく
2. clineの中のブラウザ機能は使い過ぎない
ブラウザ機能を使うと、インターネットを参照しに行く  
ブラウザの画像を使ってマルチモーダルで把握している  
こまめに中断するリスクに備えておくべき  

〇コーディング以外からの活用
1. コードからドキュメントから書き起こす
コードから、設計書を作成することが出来る
2. プロモーションやマーケティングに活用
インタービュー記事を生成することが出来る
![image](https://github.com/user-attachments/assets/8847d18e-9e17-4906-8198-045a3f2988bc)

〇Amazon Q Developer CLI Agent
AWSを直接参照するタスクに簡単に対応することが出来る  
![image](https://github.com/user-attachments/assets/7749e63c-6892-46bb-a626-e91c43879eae)

環境情報を参考にしながら、CLI用の構成図を作成することが出来る。

