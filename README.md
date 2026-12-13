# 三浦 健斗 / Kento Miura

[Tech Blog](https://blog.g-gen.co.jp/archive/author/ggen-miurak)

Cloud Infrastructure & Security Engineer | Google Cloud | Cloud Governance | Zero Trust | IaC / DevSecOps | Technical Leadership

**Google Cloud Partner Top Engineer 2026** · **Google Cloud Partner All Certification Holders 2025** · Certified ScrumMaster

ネットワーク・クラウドインフラ・セキュリティ領域で9年以上の実務経験を持つエンジニアです。Google Cloud を中心に、クラウドガバナンス、ゼロトラスト、IaC / CI/CD を専門としています。

ネットワーク機器やセキュリティ製品の設計・構築からキャリアを始め、通信キャリア向けネットワークサービスやパブリッククラウド運用を経て、現在は Google Cloud パートナー企業で官公庁向けクラウドプラットフォームの開発・運用に携わっています。スクラムチームの開発リーダーとして設計・実装とチームのリードを担いながら、Claude Code や MCP を使った開発プロセスの改善にも取り組んでいます。

Google Cloud 認定資格14種（2025年時点の全資格）の取得実績があり、技術ブログ31本の執筆やウェビナー登壇を通じた技術発信も行っています。

## 主な専門領域
- **ガバナンス / IaC**：Google Cloud のガードレール設計と、Terraform による IaC・CI/CD
- **ゼロトラスト**：マルチクラウドの ID 基盤とアクセス制御
- **セキュリティソリューション**：Google SecOps（SIEM / SOAR）の検証・提案、Google Workspace セキュリティ
- **AI 駆動開発**：Claude Code・MCP を使った開発と、チーム向け skills の作成

## 経歴

### Google Cloud パートナー企業（2023年～現在）

**官公庁向けクラウドプラットフォーム構築（2024年～現在）**
- **IaC / ガバナンス**：組織レベルの Organization Policy や、用途別の IaC テンプレート（ユーザー棚卸しの自動化など）を Terraform で設計・提供。CI/CD パイプラインも構築（Atlantis、GitHub Actions）
- **ゼロトラスト**：マルチクラウド環境のゼロトラストを支える SSO 基盤・アクセス制御のうち、一部のアプリケーションを設計・開発し、基盤の運用・保守も担当。Cloud Identity を共通 IdP とし、Context-Aware Access や Chrome Enterprise Premium を活用。アプリケーションはサーバーレス構成で構築
- **セキュリティ自動化**：暗号鍵のアラートなど、複数プロジェクトに展開するセキュリティ自動化アプリを開発し、E2E テストも整備
- **コスト可視化 / 監査ログ**：マルチクラウドの利用料金ダッシュボード構築および監査ログ管理（BigQuery、Looker Studio）
- **開発リーダー**：PO・スクラムマスターを含む8名のスクラムチーム（開発者6名）で開発リーダーを担当。要件定義から基本設計・実装までを担いながら、メンバーの技術支援、タスク・スケジュールの調整を実施。相対見積もりへの移行提案、Jira を使ったスプリントごとの工数可視化、PR テンプレートやテスト仕様書の見直しなど、開発プロセスの改善も推進
- **AI 駆動開発**：Claude Code を活用した開発。チーム向けのカスタム skills も開発し、品質の平準化と工数削減を推進（例：テスト仕様書の作成支援、E2E 動作確認の自動化、脆弱性の影響度をアプリケーションコードと照らして分析）。AI の活用で技術検証などの工数を削減し、生まれた余力で他案件やプリセールスにも並行して対応

**セキュリティ領域のプリセールス（2026年）**
- **Google SecOps**：SIEM / SOAR デモ構築と顧客への説明

**顧客案件・技術サポート（2023年～）**
- **インフラ / セキュリティ**：運用支援、Compute Engine へのサーバー移行、Cloud Armor による DDoS 対策（毎月1件以上あった被害をゼロに）
- **生成 AI**：Gemini と Vertex AI Search を使った Cloud Run 上の PoC
- **技術サポート**：Google Cloud / Google Workspace の問い合わせ対応（140件以上）

**ナレッジ共有**
- 技術ブログ31本、ウェビナー登壇

### 2023年以前
ネットワーク SIer（2017年～2021年）で SSL-VPN・ロードバランサー・セキュリティ製品の設計・構築・技術サポートを担当し、通信事業者（2021年～2023年）で SDN ベースのネットワークサービス構築とパブリッククラウド運用を経験。

<details>
<summary>詳細を見る</summary>

#### 通信事業者（2021年～2023年）

**パブリッククラウド運用（2023年）**
- Azure をはじめとするパブリッククラウドの運用：Azure Monitor を用いたアラートのトリアージ、改善提案（インスタンスのサイズ変更、ディスク拡張など）、月次レポート作成
- パブリッククラウド向けサポートデスクの内製化プロジェクト：現状のヒアリング、サポート体制の設計、電話受付時のトークスクリプト作成、スケジュール策定、承認用資料の作成、メンバー向けトレーニングの実施

**通信キャリア向けネットワークサービス（2021年～2023年）**
- SDN ベースの法人向けネットワークサービス（セキュアインターネットアクセス、SSL-VPN リモートアクセス）で顧客テナントの構築・変更を担当。10名チームのサブリーダー
- 基盤リニューアル後の半年間で約150テナントを構築し、他顧客や納期に影響する大きな事故はゼロ
- Google Apps Script と Ansible / YAML による業務改善・自動化：パラメーター駆動の構築手順書、インベントリのアラートなどの運用ツール

#### ネットワーク SIer（2017年～2021年）
- SSL-VPN・ロードバランサー製品（Array AG / APV、Radware Alteon、A10 Thunder）や、ファイアウォール・プロキシ・セキュリティ製品（Palo Alto、FortiGate、Cisco ASA、ProxySG、Menlo Security、Zscaler、Tenable）の詳細設計、構築、現地導入、技術サポート
- 金融・製造・医療などの業種で Array AG 導入案件を20件以上担当。チームリーダー
- 月10～15件の技術問い合わせ対応（再現検証、ベンダーエスカレーションを含む）
- 24時間稼働のコールセンター網で、Zoom 通信のローカルブレイクアウトのため全国12拠点のルーターに QoS を展開。停止を避けるためラボで事前検証

</details>

## 登壇・執筆

### 登壇
- 2025/07 [これで安心！ Google Workspace の DLP（データ損失防止機能）で始める情報漏えい対策](https://g-gen.co.jp/events/20250717_dlp_for_google_workspace.html)（ウェビナー、スピーカー）

### ブログ（[G-gen Tech Blog](https://blog.g-gen.co.jp/archive/author/ggen-miurak)）

**Pick up**
- [Google SecOpsのAIエージェントでアラートの一次対応を自動化する](https://blog.g-gen.co.jp/entry/google-secops-ai-agent-alert-automation)
- [Cloud Runの脆弱性とシークレットをSecurity Command Centerで検知する](https://blog.g-gen.co.jp/entry/cloud-run-vulnerability-and-secret-detection-with-scc)
- [Gemini CLIとGitHub Actionsでプルリクエストのレビューを自動化してみた](https://blog.g-gen.co.jp/entry/automating-github-pr-review-with-gemini-cli)
- [Google Workspaceのエンドポイント管理でモバイルデバイスを安全に管理する](https://blog.g-gen.co.jp/entry/endpoint-management-with-google-workspace)
- [コンテキストアウェアアクセスでGoogle Workspaceのセキュリティを強化してみた](https://blog.g-gen.co.jp/entry/context-aware-access-with-google-workspace)

<details>
<summary>すべての記事を見る（31本）</summary>

**2026年**
- 2026/11 [Antigravity CLIとData Agent KitでBigQueryのデータクレンジングと集計を自然言語で実行する](https://blog.g-gen.co.jp/entry/antigravity-with-data-agent-kit)
- 2026/11 [Cloud Runの脆弱性とシークレットをSecurity Command Centerで検知する](https://blog.g-gen.co.jp/entry/cloud-run-vulnerability-and-secret-detection-with-scc)
- 2026/10 [Google Workspaceの管理者ロールを期限付きで付与する承認ワークフローをGASで構築する](https://blog.g-gen.co.jp/entry/google-workspace-temporary-admin-role-approval)
- 2026/09 [Google SecOpsのAIエージェントで脅威を検出できるか評価する](https://blog.g-gen.co.jp/entry/google-secops-detection-engineering-agent)
- 2026/06 [Google SecOpsのAIエージェントでアラートの一次対応を自動化する](https://blog.g-gen.co.jp/entry/google-secops-ai-agent-alert-automation)
- 2026/06 [Gemini CLIからAntigravity CLIへ移行してCloud Runアプリを開発してみた](https://blog.g-gen.co.jp/entry/gemini-cli-to-antigravity-cli-migration)
- 2026/03 [DropboxからGoogleドライブへのデータ移行を検証してみた](https://blog.g-gen.co.jp/entry/migration-from-dropbox-to-google-drive)
- 2026/03 [Google Workspace CLIとGemini CLIを使い自然言語でGoogle Workspaceを管理する](https://blog.g-gen.co.jp/entry/using-google-workspace-cli-via-gemini-cli)
- 2026/02 [Google SecOps MCP serverを使ってみた](https://blog.g-gen.co.jp/entry/using-secops-remote-mcp-server)
- 2026/02 [Google Antigravityでバイブコーディングしてみた](https://blog.g-gen.co.jp/entry/getting-started-with-google-antigravity)

**2025年**
- 2025/12 [Gemini CLIとGitHub Actionsでプルリクエストのレビューを自動化してみた](https://blog.g-gen.co.jp/entry/automating-github-pr-review-with-gemini-cli)
- 2025/12 [WindowsのイベントログをGoogle SecOpsで収集してクエリしてみた](https://blog.g-gen.co.jp/entry/collect-windows-event-log-for-google-secops)
- 2025/09 [Microsoft SharePoint OnlineからGoogle ドライブへのデータ移行を検証してみた](https://blog.g-gen.co.jp/entry/migration-from-sharepoint-online-to-google-drive)
- 2025/07 [GeminiアプリでGitHubリポジトリを解説させてみた](https://blog.g-gen.co.jp/entry/import-github-repository-into-gemini-app)
- 2025/06 [Chrome Enterprise Premiumでブラウザのセキュリティを強化してみた](https://blog.g-gen.co.jp/entry/chrome-enterprise-premium-url-filtering-and-dlp)
- 2025/05 [動的グループを使ってGoogleグループの管理を効率化してみた](https://blog.g-gen.co.jp/entry/google-workspace-dynamic-groups)
- 2025/04 [Google Apps Managerを使ってGoogle Workspaceをコマンドラインで管理してみた](https://blog.g-gen.co.jp/entry/using-cli-for-google-workspace-with-gam)
- 2025/04 [Cloud Run Threat Detectionを検証してみた](https://blog.g-gen.co.jp/entry/cloud-run-threat-detection)
- 2025/03 [distrolessでコンテナイメージの脆弱性に対処してみた](https://blog.g-gen.co.jp/entry/distroless-container-security)
- 2025/03 [Google VaultでGoogle Workspaceのデータ保持とコンプライアンス対応を強化する方法](https://blog.g-gen.co.jp/entry/data-retention-and-compliance-with-google-vault)
- 2025/02 [Google WorkspaceのDLPでGmailの機密情報漏洩を防ぐ](https://blog.g-gen.co.jp/entry/data-loss-prevention-with-gmail)
- 2025/02 [Microsoft OneDriveからGoogle ドライブへのデータ移行を検証してみた](https://blog.g-gen.co.jp/entry/migration-from-microsoft-onedrive-to-google-drive)
- 2025/01 [Google WorkspaceのDLPでGoogleドライブの機密情報漏洩を防ぐ](https://blog.g-gen.co.jp/entry/data-loss-prevention-with-google-drive)
- 2025/01 [Google Workspaceのエンドポイント管理でモバイルデバイスを安全に管理する](https://blog.g-gen.co.jp/entry/endpoint-management-with-google-workspace)

**2024年**
- 2024/12 [Microsoft TeamsからGoogle Chatへのデータ移行を検証してみた](https://blog.g-gen.co.jp/entry/migration-from-microsoft-teams-to-google-chat)
- 2024/12 [インベントリレポートを使ったGoogle ドライブのセキュリティリスク管理](https://blog.g-gen.co.jp/entry/google-drive-inventory-security)
- 2024/12 [Google WorkspaceをIdPとしてSlackにSSOする方法](https://blog.g-gen.co.jp/entry/sso-from-workspace-to-slack-with-saml)
- 2024/12 [コンテキストアウェアアクセスでGoogle Workspaceのセキュリティを強化してみた](https://blog.g-gen.co.jp/entry/context-aware-access-with-google-workspace)
- 2024/12 [GitHub監査ログをWorkload Identity認証でBigQueryにエクスポートしてみた](https://blog.g-gen.co.jp/entry/exporting-github-audit-log-to-bigquery)
- 2024/10 [Secure Web ProxyでVMからのWebアクセスを制御してみた](https://blog.g-gen.co.jp/entry/configuring-secure-web-proxy)
- 2024/06 [Cloud NGFWのIPS機能を試してみた](https://blog.g-gen.co.jp/entry/trial-for-cloud-ngfw-ips)

</details>

## スキル
- **Google Cloud**：IAM、Organization Policy、Config Controller、Security Command Center、Cloud Run / Cloud Run Jobs、Cloud Scheduler、Workflows、Firestore、Cloud Storage、BigQuery、Cloud Armor、Cloud Load Balancing、Cloud NGFW、Secure Web Proxy、Vertex AI、Looker Studio
- **セキュリティ**：Google SecOps（SIEM / SOAR）、Chrome Enterprise Premium、Cloud Identity、Context-Aware Access、Google Workspace の DLP / Vault / エンドポイント管理
- **IaC / CI/CD**：Terraform、Atlantis、GitHub Actions、Ansible
- **プログラミング / 自動化**：Python、Google Apps Script
- **ネットワーク**：SSL-VPN、ロードバランサー、ファイアウォール、SDN、Zscaler、Menlo Security、Tenable、SSL 証明書
- **その他のクラウド**：AWS、Azure、OCI
- **AI ツール**：Claude Code（カスタム skills）、Gemini CLI、Antigravity、MCP
- **その他**：スクラム、技術ドキュメント作成、トラブルシューティング、チームリード

## 表彰
- Google Cloud Partner Top Engineer 2026
- Google Cloud Partner All Certification Holders 2025
- FY27 Best Performer Award（社内表彰）— チーム内の課題へのオーナーシップ、リーダー的業務・メンバー育成・実装、未経験領域への積極的な挑戦が評価され受賞

## 資格・取得実績
- **Google Cloud 認定資格 14種の取得実績**（2025年時点の全資格。Professional 9種を含む、一部失効済み）
- Certified ScrumMaster（Scrum Alliance）
- さくらのクラウド検定 ベーシック・アドバンスド
- Microsoft Certified: Azure Fundamentals（2023）

<details>
<summary>Google Cloud 認定資格（取得実績）の一覧を見る</summary>

- Cloud Digital Leader
- Associate Cloud Engineer
- Associate Google Workspace Administrator
- Associate Data Practitioner
- Generative AI Leader
- Professional Cloud Architect
- Professional Cloud Developer
- Professional Cloud DevOps Engineer
- Professional Cloud Network Engineer
- Professional Cloud Security Engineer
- Professional Cloud Database Engineer
- Professional Data Engineer
- Professional Machine Learning Engineer
- Professional Security Operations Engineer

</details>
