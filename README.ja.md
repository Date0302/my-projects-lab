# クラウドエンジニアリング・ポートフォリオ

**サーバーレスアーキテクチャ、セキュリティ自動化、コスト考慮型 GenAI システムに注力する AWS 認定クラウドエンジニア。**

コンピュータサイエンス専攻の学生（2027 年卒業予定）· PMP · クラウドエンジニアリングとプリセールス / ソリューションエンジニアリングに関心

[注目プロジェクト](#featured-projects) · [アーキテクチャ図一覧](#architecture-gallery) · [クイックスタート](#quick-start) · [最新情報](#whats-new)

<p align="center">
  <a href="https://github.com/Date0302/my-projects-lab/actions/workflows/ci.yml"><img src="https://github.com/Date0302/my-projects-lab/actions/workflows/ci.yml/badge.svg" alt="CI Pipeline"></a>
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">
  <img src="https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/AWS-Serverless-orange?logo=amazon-aws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/github/last-commit/Date0302/my-projects-lab" alt="Last Commit">
  <img src="https://img.shields.io/github/stars/Date0302/my-projects-lab?style=social" alt="GitHub stars">
</p>


<a id="whats-new"></a>

## 🆕 最新情報

- **2027-01** — CI パイプラインを修復し全てグリーンに。リポジトリの Topics、説明、プロフィールへのピン留めが完了。
- **2026-12** — README をクラウドエンジニアリング・ポートフォリオとして再構成。コントリビューションガイドを追加。A\* 可視化を修復し、動作を検証済み。

#### 🌐 Language / 言語 / 语言

&nbsp;&nbsp;🇺🇸 English: [README.md](README.md)                     &nbsp;&nbsp;🇯🇵 日本語: [README.ja.md](README.ja.md)                        &nbsp;&nbsp;🇨🇳 中文: [README.zh-CN.md](README.zh-CN.md)

## 📊 ポートフォリオ概要

| 指標 | 数値 |
|:----:|:----:|
| 🏗️ **エンドツーエンド AWS プロジェクト** | **3** |
| 🧩 **使用 AWS サービス** | **15+** |
| 📐 **アーキテクチャ設計書** | **10+** |
| ⚡ **サーバーレス Lambda 関数** | **8** |
| 🤖 **コア分野** | **AI + クラウド + セキュリティ** |
| 🔄 **CI/CD 対応** | ✅ |
| 🌐 **多言語ドキュメント** | **English / 中文 / 日本語** |
| 🔒 **最小権限 IAM 設計** | ✅ |

## 🎯 なぜこのリポジトリを作ったのか？

本リポジトリは実践的なクラウドエンジニアリング能力を示すことを目的としています —— 単なるソースコードではありません。

☁️各 AWS プロジェクトには以下が含まれます：

| ✓ アーキテクチャ図 | ✓ IAM ポリシー | ✓ デプロイガイド |
|:-----------:|:----------:|:---------:|
| ✓ 監視設定 | ✓ セキュリティ設計 | ✓ サンプルデータ |
| ✓ プロジェクト管理計画 | ✓ 多言語ドキュメント | ✓ トラブルシューティングガイド |

## 🗂️ プロジェクト一覧

| プロジェクト | 解決する課題 | コアアーキテクチャ | 主なトレードオフ | 根拠 |
|---|---|---|---|---|
| [コスト考慮型 GenAI ドキュメントアシスタント](./AWS%20Project/Cost-Aware%20GenAI%20Document%20Assistant/README.md) | クエリごとに LLM の全コストを払わずにドキュメント QA を実現 | S3 + SQS + Lambda + Bedrock RAG | コスト考慮型ルーティング：ベクトル検索 vs. 直接 LLM 呼び出し | アーキテクチャ図、IAM 設計 |
| [サーバーレス画像処理システム](./AWS%20Project/Images%20Processing%20Project/README.md) | ユーザーのアップロード後にサムネイルとメタデータを自動生成 | Cognito + 署名付き URL + S3 + SQS + Lambda + DynamoDB | 同期処理より非同期パイプラインを優先 | CI でテスト済みの画像サービス |
| [セキュリティインシデント自動化 & コンプライアンス監査プラットフォーム](./AWS%20Project/Security%20Incident%20Automation%20%26%20Compliance%20Audit%20Platform%20Project/README.md) | セキュリティログの集中分析と自動対応 | CloudTrail + KMS + EventBridge + Step Functions + Athena | 利便性より監査可能性と最小権限を優先 | IAM ポリシー、監査クエリ |
| [アルゴリズム & データサイエンス](#algorithms) | 古典的アルゴリズムと ML の実装 | Python | フレームワークより可読性を優先 | 実行可能なソースコード |

<a id="featured-projects"></a>

## 🏆 注目プロジェクト

### ☁️ AWS クラウドプロジェクト

#### 1. コスト考慮型 GenAI ドキュメントアシスタント

> **インテリジェントなコスト最適化サーバーレス RAG システム —— 精度とコストのバランスを実現**

**アーキテクチャフロー**
```
S3 アップロード → SQS → Lambda（ドキュメントプロセッサー）
                    ↓
            埋め込み生成器 → ベクトルストア
                    ↓
クエリルーター（ベクトル検索 / 直接 LLM）→ Bedrock → レスポンス
```

**AWS サービス**：Lambda · S3 · SQS · Bedrock · IAM · CloudWatch

**主な特徴**
- 🧠 コスト考慮型クエリルーティングにより、ベクトル検索と直接 LLM 呼び出しをインテリジェントに選択
- ⚡ 4 つの Lambda 関数が連携する非同期パイプライン設計
- 🔒 完全な最小権限 IAM アーキテクチャ

➡️ **[詳しく見る →](./AWS%20Project/Cost-Aware%20GenAI%20Document%20Assistant/README.md)**

#### 2. サーバーレス画像処理システム

> **自動スケールする画像アップロード＆処理パイプライン —— サーバー運用ゼロ**

**アーキテクチャフロー**
```
Cognito ユーザー → Lambda（アップロード URL 生成）→ S3 署名付き URL
                                              ↓
                                        S3 アップロードイベント
                                              ↓
                                      SQS → Lambda（画像プロセッサー）
                                              ↓
                                    DynamoDB（メタデータ）+ SNS（通知）
```

**AWS サービス**：Lambda · S3 · SQS · Cognito · DynamoDB · SNS · CloudWatch

**主な特徴**
- 🔐 Cognito 認証に基づく安全な署名付き URL アップロード
- 📦 オリジナル画像と処理済み画像を分離して保存し、ユーザーディレクトリごとに隔離
- 📊 カスタム S3 ストレージメトリクス、CloudWatch ダッシュボードと連携

➡️ **[詳しく見る →](./AWS%20Project/Images%20Processing%20Project/README.md)**

#### 3. セキュリティインシデント自動化 & コンプライアンス監査プラットフォーム

> **AWS 集中型セキュリティログ分析 —— 自動検出 & 監査対応**

**アーキテクチャフロー**
```
CloudTrail → S3（KMS 暗号化）
                ↓
        EventBridge ルール → Lambda → Step Functions（インシデント対応）
                ↓
            Athena（アドホッククエリ）→ QuickSight（ダッシュボード）
```

**AWS サービス**：CloudTrail · S3 · KMS · EventBridge · Lambda · Step Functions · Athena · QuickSight · IAM

**主な特徴**
- 🛡️ エンドツーエンド KMS 暗号化 + 最小権限 IAM
- 🔄 自動インシデント検出 + Step Functions 対応ワークフロー
- 📈 コンプライアンス対応アーキテクチャ、Athena 監査クエリをサポート

➡️ **[詳しく見る →](./AWS%20Project/Security%20Incident%20Automation%20%26%20Compliance%20Audit%20Platform%20Project/README.md)**

<a id="architecture-gallery"></a>

## 🖼️ アーキテクチャ図一覧

<table>
<tr>
<td align="center">
<b>画像処理システム</b><br>
<img src="assets/image-processing.png" width="320">
</td>
<td align="center">
<b>セキュリティ監査プラットフォーム</b><br>
<img src="assets/security-platform.png" width="320">
</td>
<td align="center">
<b>GenAI ドキュメントアシスタント</b><br>
<img src="assets/genai.png" width="320">
</td>
</tr>
</table>

<a id="algorithms"></a>

## 🐍 アルゴリズム & データサイエンス

| プロジェクト | 説明 | 技術ポイント |
|:----:|:----:|:------:|
| [A\* 経路計画](./Python%20code/Python%20code/A-start.py) | 古典的ヒューリスティック探索アルゴリズム | ヒューリスティック探索、経路最適化 |
| [K-Means クラスタリング](./Python%20code/Python%20code/K-means.py) | 教師なし機械学習クラスタリング | セントロイドクラスタリング、教師なし学習 |
| [ファジィ推論システム](./Python%20code/Python%20code/Fuzzy_Inference.py) | ファジィロジック推論エンジン | メンバーシップ関数、ルールベース推論 |
| [VGG-16](./Python%20code/Python%20code/VGG-16.py) | CNN 画像分類モデル | ディープラーニング、転移学習 |
| [ウェブクローラー](./Python%20code/Python%20code/Web%20Crawler.py) | ウェブデータスクレイピングと抽出 | HTTP リクエスト、HTML 解析 |

## 🛠️ 技術スタック

| カテゴリ | 技術 |
|------|------|
| **☁️ クラウドコンピューティング** | AWS Lambda, S3, SQS, SNS, Cognito, DynamoDB, CloudTrail, Athena, QuickSight, EventBridge, Step Functions, Bedrock, KMS, IAM, CloudWatch |
| **🐍 プログラミング言語** | Python, Java, C++, SQL |
| **🏗️ インフラストラクチャ** | サーバーレスアーキテクチャ、IAM ポリシー、CI/CD（GitHub Actions） |
| **🤖 機械学習 / AI** | RAG、ベクトル埋め込み、K-Means、ファジィロジック、CNN（VGG-16）、A* アルゴリズム |
| **🔧 ツール** | Git、Draw.io、Pillow、Boto3 |

## 🗺️ ロードマップ

今後の計画：

- [ ] Terraform / AWS CDK —— 全プロジェクトの Infrastructure as Code 化
- [ ] Amazon EKS —— Kubernetes コンテナオーケストレーション
- [ ] マルチアカウント Landing Zone —— 企業級 AWS Organization アーキテクチャ
- [ ] CI/CD 強化 —— 完全自動化テストとデプロイパイプライン
- [ ] AI Agent —— ツール呼び出し機能を備えた自律型 AI エージェント
- [ ] オブザーバビリティスイート —— X-Ray + CloudWatch 統合監視

## 📁 プロジェクト構成

```
my-projects-lab/
├── AWS Project/
│   ├── Cost-Aware GenAI Document Assistant/   # コスト考慮型 RAG システム
│   ├── Images Processing Project/             # サーバーレス画像処理パイプライン
│   └── Security Incident Automation &         # セキュリティログ分析 & コンプライアンス監査
│       Compliance Audit Platform Project/
├── Python code/                               # アルゴリズム、機械学習、ツール
├── Java code/                                 # Java アプリケーションとサンプル
├── C++ code/                                  # システムプログラミングプロジェクト
├── LICENSE
├── SECURITY.md
└── README.md
```

<a id="quick-start"></a>

## 🚀 クイックスタート

```bash
# リポジトリをクローン
git clone https://github.com/Date0302/my-projects-lab.git

# プロジェクトディレクトリに移動
cd my-projects-lab/AWS\ Project/Images\ Processing\ Project/

# プロジェクトの README に従ってデプロイ
```

各 AWS プロジェクトには、完全なデプロイガイド、アーキテクチャ図、IAM ポリシーテンプレートが含まれています —— ご自身の AWS アカウントに直接デプロイ可能です。

## 💰 コスト、セキュリティ & クリーンアップ

これらは学習・ポートフォリオ用プロジェクトであり、本番システムではありません。ご自身の AWS アカウントにデプロイする場合：

- **コスト**：サーバーレスコンポーネント（Lambda、SQS、SNS、EventBridge）はアイドル時の費用が小さい一方、ストレージ（S3、DynamoDB）、KMS キー、CloudTrail、Athena クエリ、Bedrock モデル呼び出しには料金が発生する場合があります。デプロイ前に請求アラームを設定してください。
- **セキュリティ**：IAM ポリシーは最小権限に従い、アップロードには Cognito 認証済みの署名付き URL を使用し、セキュリティログは KMS で暗号化されています。AWS 認証情報、アカウント ID、個人データをコミットしないでください —— [SECURITY.md](SECURITY.md) をご覧ください。
- **クリーンアップ**：実験後は、作成したスタックやリソース（S3 バケットとオブジェクト、DynamoDB テーブル、削除予定の KMS キー、CloudTrail 証跡）を削除し、Cost Explorer で課金が続いていないことを確認してください。

## 📬 お問い合わせ

クラウドアーキテクチャ、セキュリティ、AI 関連の機会についてお気軽にご連絡ください。
- 📧 **メール**：LQHJFCQY@gmail.com
- 🔗 **GitHub**：[Date0302](https://github.com/Date0302)

Issue や Pull Request も歓迎します！🙌

このポートフォリオが AWS アーキテクチャの学習やクラウド面接の準備に役立ったら、⭐ を付けていただけると嬉しいです —— より多くの人にプロジェクトを見つけてもらえます。

## 📄 ライセンス

本プロジェクトは MIT License のもとで公開されています。詳細は [LICENSE](LICENSE) ファイルをご覧ください。
