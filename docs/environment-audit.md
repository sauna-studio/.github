# 開発環境の監査

## 2026-12-13 JST の確認結果

[開発ツールの監査 #7](https://github.com/sauna-studio/.github/issues/7) では、API と Web の開発に使った環境を調べた。表のツール名から提供元の手順を参照できる。実行ファイルやアプリがあっても、MCP が接続できたことや実機で動作したことは意味しない。

| ツールと公式手順 | 利用可否と今回の実行結果 | 代替手段 | 未検証の範囲 |
| --- | --- | --- | --- |
| [XcodeMCPKit](https://github.com/lynnswap/XcodeMCPKit) | PATH に `xcode-mcp-server` は見つからず、プロキシは未使用。セッションには別の Xcode MCP ツールが公開されていた | 標準の `xcodebuild -version` で Xcode 27.3 を確認 | プロキシ経由の接続、承認処理、ビルド |
| [NeoSimulator](https://github.com/lynnswap/NeoSimulator) | 0.10.3 のアプリを確認。起動していない | `xcrun simctl list runtimes` で iOS 27.3 を確認 | アプリ経由の起動と操作、画面確認 |
| [Swift Build の Custom Xcode Build Service](https://github.com/lynnswap/swift-build/blob/main/Utilities/CustomXcodeBuildService/README.md) | PATH に `custom-xcode-build-service` は見つからず、サービスの置換は実施していない | 標準の Swift 6.4.4 で API の `swift build --force-resolved-versions` とテストが成功 | カスタムサービス経由のビルド |
| [SwiftUI Expert Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) | ローカルのスキル一覧と `SKILL.md` の配置を確認。今回の API と Web の実装では使用していない | リポジトリの手順と Xcode の開発者向けドキュメント | SwiftUI の実装への適用と Simulator での動作 |
| [TablePro](https://tablepro.app/features/ai-mcp) | 0.87.0 と同梱の `tablepro-mcp` を確認。MCP は未接続 | Apple container 1.7.1 の使い捨て環境で PostgreSQL 18 の統合試験を実行 | TablePro からの照会と MCP のアクセス制御 |
| [Atlas](https://atlasgo.io/getting-started) | プロジェクトで固定した CE 1.3.0 を使用。隔離 DB で migration の再適用、schema の一致と差分検出を確認 | 制限ロールでの SQL 試験 12 件も成功。SQL 試験だけでは migration の再適用を検証できない | 本番 DB への適用。拡張機能の扱いは [API #64](https://github.com/sauna-studio/sauna-api/issues/64) で追跡 |
| [Safari MCP](https://webkit.org/blog/18136/introducing-the-safari-mcp-server-for-web-developers/) | Safari 27.3 付属の `safarimcp` で `--version` と `--help` を実行。MCP は未接続 | Chromium で Web の画面操作を確認 | Safari での自動操作と実機での WebAuthn |
| [Playwright](https://playwright.dev/docs/browsers) | Bun 1.4.4 で lockfile を固定して導入した `@playwright/test` 1.65.2 を使用。Chromium でデスクトップ幅とモバイル幅を含む 36 件、別途実 API と仮想認証器を使う認証 2 件が成功 | ブラウザでの手動確認と API の統合試験を併用できる | iPhone・iPad 実機、Safari での表示と操作 |

実行記録は [API の統合試験](https://github.com/sauna-studio/sauna-api/pull/112)、[Web の空き状況](https://github.com/sauna-studio/sauna-web/pull/50)、[Web の認証試験](https://github.com/sauna-studio/sauna-web/issues/3#issuecomment-7654103349) を参照。API の全体試験で一時的に失敗した事象は、再実行の成功後も [API #111](https://github.com/sauna-studio/sauna-api/issues/111) で調査中。

GitHub MCP で Issue を読み取り、GitHub CLI 2.105.0 で Project、PR、CI と Codex のレビュー結果を確認した。検証用の Python 依存関係と actionlint は一時ディレクトリに隔離した。この監査のためのシステム設定の変更、認証情報の追加、権限の拡大、課金サービスの導入は行っていない。

## 2026-11-01 JST の初回記録

以下は初回監査時点の記録であり、その後の導入や接続状況は上の表を参照する。

### 確認できたこと

- GitHub CLI 2.101.0 / GitHub MCPでsauna-studio/.githubへのADMIN権限を確認。CLI利用者はzunda-pixel、Org membershipはactive/admin。
- 初期状態はpublic .githubのみ、LICENSEのみ、clean main。既存アプリ変更なし。GoogleChatAppと個人Project9は操作対象外。
- 認証scopeはrepo/workflow/project/read:org/gist。token値の取得・ファイル保存はしない。
- Organization Actions policiesのAPIは403 (admin:org不足)。scope拡張や組織全体の権限変更は未実施。repo単位Actionsはenabled。
- Swift6.4.2 / Xcode27.2 / Node26.10.0 / npm11.19.1 / Python3.9.6を実行確認。
- GitHub MCPでrepo metadataを取得。Xcode MCPはセッションに公開済み。アプリがまだないためAppleビルド/Simulator動作は未検証。
- Safari MCP実行ファイル /usr/bin/safarimcp を確認しhelp実行。現在セッションでは未接続。safarimcp stdio用設定はアプリ開発時に追加し、Safariの自動操作許可を勝手に有効化しない。
- skill-installerの公式helperでAvdLee/SwiftUI-Agent-Skillのskills/swiftui-expert-skillをユーザー領域に導入。次ターンから利用可能。まだSwiftUI実装には使っていない。

- 構造検証はHomebrew Python3.14の一時venvで実施。macOS標準Python3.9はtomllibを持たないため本validatorの要件(Python3.11+)を満たさない。
- 追加資料3件を全読し、.githubのみpublic/他8repo privateという資料中の案(後続ユーザー明示で全publicに変更)、計画ID体系、schema.sql正本/forward-only、hosted Checkout、天候閉鎖、read-only Bot/MCPを追加確認。資料原本は個人のDownloadsパスを含むためコミットしない。

### 未導入・未接続

- TablePro MCP: このセッションのツールとして利用不可、DB接続先も未作成。実DBテストは未実施。
- PostgreSQL18 / Docker / Atlas / Terraform: PATHに実行ファイルなし。DB/infra Issueで公式バージョンを選定し導入・実行検証する。本構築に本番GCP資格情報は不要。
- XcodeMCPKit: ローカルソースと公式READMEを確認。現在のXcode MCP (xcrun mcpbridge)とは別物。proxy未導入・未使用。auto-approveを有効化しない。
- NeoSimulator: ローカルソースと公式リポジトリを確認。未ビルド・未使用。
- lynnswap/swift-build / Custom Xcode Build Service: 公式repo確認。Xcodeのグローバルbuild service置換は未実施。標準xcodebuild/swiftを代替とする。
- Playwright / Svelte関連Skills: Webコード作成時にproject devDependencyとして導入し、ブラウザ実行を確認する。現在Web動作検証なし。

### 引継ぎ元と参照

共有ChatGPT会話はタイムアウトで取得不能。提示要件を正本とし、元のMVP50件は未照合。blindlog-apiのGitHub上のPackage.swiftとtweetbotのテーマ実装を確認。blindlogの独自branch依存や別事業の環境設定はコピーしない。

- https://chatgpt.com/share/6ae603ff-1330-83ee-a7ca-510c48e0e64b
- https://github.com/zunda-pixel/blindlog-api
- https://github.com/zunda-pixel/tweetbot
- https://github.com/googleapis/google-cloud-swift
- https://github.com/lynnswap/XcodeMCPKit
- https://github.com/lynnswap/NeoSimulator
- https://github.com/lynnswap/swift-build
- https://github.com/AvdLee/SwiftUI-Agent-Skill
- https://webkit.org/blog/18136/introducing-the-safari-mcp-server-for-web-developers/

Wiki cloneは未初期化のためRepository not found。GitHub Wiki有効化とwiki git repository初期化は別。docs/wikiにレビュー可能な原稿を準備し、GitHub UI初期化後に同期する。

### 完了状態の補足

全9repoは最新ユーザー明示によりpublic。初期構築9PRは独立Review/Security ReviewとCI成功確認後にmerge済み。その後ユーザーからGitHub上の自動Codex指摘対応・返信・@codex review反復・指摘ゼロ確認を今後のmerge条件に追加する指示を受領した。全9既存PRを実APIで検査した時点でCodex reviews/commentsは0。MCPのGitHub連携一覧にsauna-studioがなく、コメント書込は403のためCLIで.github#9にレビュー依頼済み。未着を指摘ゼロと扱わない。

Rulesetsは全9repoでactive、PRと実在するCI contextを必須、bypassなし、mainのforce push/delete禁止。唯一ownerのためrequired approving reviewsは0。Codex GitHubレビュー条件はAGENTSとPR運用で追加し、機械的に実装したrequired status checkとは区別する。

Wiki原稿は準備済み、Wiki機能有効。Wiki git repositoryは未初期化。BrowserはGitHub未ログイン、MCPにWiki初期化機能がないため最初のページ公開は未実施。Environmentsはdevelopment/staging/productionを作成したがbranch policyのみで、本番承認gate・deployment・Secrets設定は未実施。

横断グラフの実API照合が完了: planning Issue94件、blocked-by180本、parent/subissue87本、全94件のProject membershipを確認。ProjectのSub-issue自動追加がenabledであるため一覧index反映前の重複応答が発生した。Issue.projectItemsを参照する同期で復旧した。途中のネットワークエラーは隠さず停止し、冪等再実行で補完した。

共通Workflowは初期075c669をsquash後に解決できないCI実障害を確認。追補PRではdefault branch履歴上の84222ffへcallerを修正し実Actionsを再検証。初期化scriptにmain祖先検査と4回帰テストを追加した。新しいCodexレビュー条件に従い、追補PRとMVP PRは外部レビュー未着の間はopenとする。
