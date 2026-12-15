# セキュリティ設計と脅威モデル

[English](security.en.md) | 日本語

## 守る対象

- 記事の機密性（`readScope`）と完全性（`writeScope`、履歴）
- アカウント（MFA、トークン）
- 運用基盤（AWS リソース、デプロイ経路、同じアカウント内の他の資産）

## 認証

- Cognito User Pool で MFA を必須にしています。方法は TOTP と、パスキー（WebAuthn）です。パスキーはユーザ検証（生体認証や端末のパスワード・PIN）を必須にしていて、それだけで MFA を満たします（`MULTI_FACTOR_WITH_USER_VERIFICATION`）。リライングパーティ ID はログイン用のホスト（`auth.<host>`）なので、偽のドメインでは使えません（フィッシング耐性）。パスキーは、各ユーザが Web 画面の「アカウント」から追加します。いったん managed login でサインインし直し（Cognito 側のログインセッションがないと登録画面は `result=invalid_session` で戻ってきます）、登録画面で登録したあと、アプリに戻った時点で、そのユーザのパスキー MFA を有効にします（`AdminSetUserMFAPreference`。Cognito は、パスキーの登録前の有効化と、ほかの MFA を同じ要求で有効にしない有効化を受け付けないので、TOTP の有効化と 1 回の要求で行います。TOTP は代わりの手段として残ります）。パスキーの追加は監査ログに記録し、通知します（盗んだセッションで攻撃者が自分のパスキーを足し、居座る手口への対策）。招待制で、パスワードは 12 文字以上かつ 4 種類の文字をすべて含む必要があります。メールアドレスを変更しても、確認が済むまでは元のアドレスのまま保持します（`keepOriginal`）。ユーザ自身による属性の書き換えはできません。
- Managed login と PKCE を使います（Web と CLI はどちらも public client）。許可している認証フローは `ALLOW_USER_AUTH`（managed login で、パスキーを含むサインイン方法を選べるようにするために必要）と `ALLOW_REFRESH_TOKEN_AUTH` だけです。SRP や、パスワードを直接送る認証フローは使えません。`ALLOW_USER_AUTH` は、Cognito のサインイン API（`InitiateAuth`）をスクリプトから直接呼べるようにもします。その場合も MFA は必要で、発行されるトークンには `aws.cognito.signin.user.admin` スコープが付きます。MCPWiki の API は、このスコープを持つトークンを拒否します（managed login では要求しないスコープです）。アクセストークンの有効期限は 1 時間、リフレッシュトークンは Web で 12 時間、CLI で 7 日です。
- アクセストークンは Lambda の中で検証します（`src/backend/auth.ts`）。検証するのは RS256 署名（JWKS）、`iss`、`token_use=access`、`exp` / `iat`、`client_id` の許可リストです。
- ロール変更や無効化の際は、Cognito を操作する前と後の両方で `minIat = now + 1` を記録します。それより前に発行されたトークンは即座に拒否されます。
- Web のトークンは `sessionStorage` に置きます（`localStorage` の使用は lint で禁止）。

## 認可

- 判定は `src/shared/permissions.ts` の 1 か所で行います。テストでは全組み合わせを検証しています。
- 閲覧できない記事は 404 を返します。検索は、閲覧できる候補だけに絞ってから順位を付けます（スコアから存在を推測されないため）。一覧のカーソルは AES-GCM で暗号化しています。ID が衝突したときの応答は汎用のメッセージにし、S3 にも書き込みません。
- 過去の版は、その版を書いたときの `readScope` でも判定します。
- 削除、復元、ユーザ管理、インポート、再インデックスは Web 用クライアントのトークンに限っています。レビュー済みにする操作には編集権限が必要です。
- **権限の拡大は Web からだけ可能です**（CLI / MCP / API は縮小のみ）。
- **記事の一括操作**（レビュー済みにする、権限の変更）は Web 画面の管理者だけが使えます。1 回の要求は 100 件までで、記事ごとに通常の検査、履歴、監査ログを適用し、要求全体の結果も監査ログに残します（`bulk`）。
- **全記事の一括ダウンロード**は Web 画面の管理者だけが使えます。ZIP は推測できない名前で S3 の `exports/` に置き、有効期限 5 分の署名付き URL で渡し、ライフサイクルルールで 1 日後に削除します。Lambda に与える権限は `exports/*` の Put と Get だけです。実行は監査ログに記録します。
- 入力は `src/shared/validate.ts` で検証します。サイズ上限、制御文字・C1 制御文字・bidi 制御文字の禁止、拡張キーの予約語と `__proto__` 等（ネストの深さを問わず）の禁止、そして保存前の往復検証（シリアライズした結果を必ず読み戻せること）を行います。

## 添付ファイル

| 脅威 | 対策 |
|---|---|
| 権限のない閲覧 | 添付は記事の `readScope` に従います。閲覧できない記事の添付は 404 を返します。Cookie を使わないため、画面はトークン付きで署名付き URL（有効期限 5 分）を取得し、`blob:` URL として表示します |
| スクリプトを含むファイル（SVG、HTML）による XSS | 形式は許可制です（PNG、JPEG、GIF、WebP、PDF）。アップロード後にマジックバイトで形式を確認し、一致しなければ破棄します。アップロード用の署名付き URL は期限まで何度でも使えるので、配信と MCP への受け渡しは確認した版（S3 のバージョン）に固定します。配信時は `Content-Type` を固定し、PDF は常に `attachment` として返します |
| 巨大なファイルの送り付けや、保存先の書き換え | 署名付き POST のポリシーで、保存先のキー、`Content-Type`、申告したサイズ（上限 10MB）を固定します。1 記事 100 ファイルまでで、書き込みのレート制限も適用します |
| 他人のアップロードの横取り | 完了の処理は、アップロードを始めた本人だけが行えます |
| ファイル名を使った攻撃 | 表示名から、パス、制御文字、bidi 制御文字、引用符を除去します。CLI はダウンロード時に、サーバーが返した名前をパスとして使いません |
| MCP 経由での悪用 | MCP からはアップロードできません。取得できるのは 3MB までの画像だけです |
| データの消失 | Lambda に与えている削除権限は `attachments/*` の DeleteObject だけで、バージョン削除の権限は与えていません。削除や破棄をしても、S3 のバージョンから復元できます |

## Web (XSS / クリックジャッキング)

- marked で変換したあと DOMPurify で無害化し、CSP（`script-src 'self'`、`img-src 'self' data:`、`object-src 'none'`、`frame-ancestors 'none'`、`base-uri 'none'`）を掛けます。DOM はすべて `textContent` で組み立て、`innerHTML` は lint で禁止しています。
- リンクと画像は、ブラウザが実際に解決する URL のオリジンで判定します（`/\evil.com` のような偽装を防ぐため）。外部の画像は CSP で読み込めません（閲覧者を追跡する画像の埋め込みを防ぐため）。
- HSTS、`X-Content-Type-Options`、`X-Frame-Options: DENY`、`Referrer-Policy`、`Permissions-Policy`、`COOP` を付けています。

## 拡張

拡張（[docs/extensions.md](extensions.md)）のバンドルは、Wiki と同じオリジンで動きます。そのため、利用者のトークンを読め、利用者（管理者を含む）ができる操作は何でもできます。拡張は、既定では OFF です。

- **承認した版だけが動く**: `config.json` の SRI ハッシュと一致するバンドルしか、ブラウザは実行しません。ハッシュは、この Wiki のシークレット `MCPWIKI_EXTENSIONS` に書きます。拡張のリポジトリの CI が侵害されて、バケットのバンドルが書き換えられても、ハッシュが合わないので動きません。CloudFront が拡張のバケットから配信するのは、設定した `script` の 1 ファイルだけです（バケットに別のファイルを置いても、Wiki のオリジンからは見えません）。このパスには `default-src 'none'; sandbox` の CSP を付けるので、HTML として開かれてもスクリプトは動きません。新しい版を動かすには、この Wiki の配備（prod は承認 2 回）が要ります。
- **広げるのは接続先だけ**: CSP の `script-src 'self'` は変えず、`connect-src` に、設定に書いたホスト名だけを足します。値は合成のときに検証し、パス、ワイルドカード、IP アドレス、CSP の区切り文字は拒否します。
- **バケット**: 拡張のバケットは、拡張のスタックが持ちます。読み取りは、この Wiki の配信の ARN だけに許してもらいます。CloudFront は GET と HEAD だけを受け付けます。
- **失敗の切り離し**: 読み込めない、契約バージョンが違う、例外を投げる拡張があっても、Wiki 本体は動き続けます。
- **ログ**: バケットのドメインと接続先は、CI のログでマスクと伏せ字にします。
- **外し方**: 設定から消して配備し直せば、テンプレートは元どおりになります（テストで確かめています）。

## MCP / LLM 固有の脅威

| 脅威 | 対策 |
|---|---|
| 記事本文に仕込まれたプロンプトインジェクション | 応答ごとにランダムな境界タグで本文を区切り、本文から区切りを偽装できないようにしています。server instructions で、本文をデータとして扱うよう明示しています |
| インジェクションによる権限拡大 | Web 以外のチャネルでは権限を広げられません（MCP だけでなく CLI のトークンも同じ） |
| インジェクションによる削除 | 削除ツールがなく、サーバー側でも Web 以外からの削除を拒否します |
| LLM による上書き事故 | 楽観ロック、S3 のバージョン履歴、MCP から作成した記事は既定で `draft`、`generated.by` で出所を記録 |
| 大量の呼び出し | ユーザ単位のレート制限（MCP の書き込みも書き込みとして数える）、グラフ探索の上限、Markdown 処理の計算量を線形に抑制（ReDoS 対策）、Lambda の予約同時実行数 |
| DNS リバインディング | `/mcp` で `Origin` を検証します |

## インフラ

- S3: 全バケットでパブリックアクセスを遮断し、SSL を強制して暗号化しています。Web バケットへは OAC 経由でのみアクセスできます。Lambda には削除権限がありません。
- API Gateway を直接呼ばれないよう、CloudFront が付ける秘密ヘッダを Lambda が検証します。秘密は Secrets Manager から実行時に取得するので、Lambda の設定には現れません。
- Lambda の IAM は最小権限です。予約同時実行数（dev 20 / prod 100）を設定し、共有アカウントの同時実行枠を使い切られないようにしています。
- TLS 1.2 以上、ACM の自動更新（DNS 検証）、証明書の期限アラーム、CAA（Amazon のみ）を設定しています。
- 検知と通知: 次の操作は、その場で詳細をメールで通知します（SNS。通知先はシークレット `MCPWIKI_ALARM_EMAIL`）。ユーザの招待、ロールの変更と無効化・再有効化、権限の一括変更、全記事のダウンロード、インポート、サイト設定の変更。アプリを通さない Cognito のユーザ管理（コンソール、CLI、`scripts/create-admin.sh`）も、アカウントの CloudTrail と EventBridge で検知して通知します。エラーの急増（スキャンや総当たり）などのアラームも同じ宛先に届きます。2026 年 10 月の JPCERT/CC 等の注意喚起で、気付きにくい兆候として挙げられた「作った覚えのないアカウント」「無効にしたはずのアカウントの再有効化」「大量のデータ取得」に対応します。
- 注意喚起が出たときの確認: `node scripts/ioc-check.mjs` で、公表された IP アドレスや User-Agent とリクエストログを照合し、4xx の多い送信元、探索されたパス、最近の重要な管理操作を一覧できます（手順は [docs/deploy.md](deploy.md#9-運用)）。
- 脆弱性の報告先: `/.well-known/security.txt`（RFC 9116）で、GitHub の非公開の報告フォームを案内します。
- ログ: Lambda の構造化ログ（実際のクライアント IP は CloudFront Function が付けるヘッダから、User-Agent は 200 文字までを記録します。トークンと本文は記録しません）、監査イベント、API と CloudFront と S3 のアクセスログ、WAF のログ（認証ヘッダと Cookie は伏せ字）、監査ログ（保持 400 日）。CloudTrail はアカウント既存のマルチリージョン証跡を使います。
- prod: AWS Backup（毎日、35 日保持、ボールトロック）、PITR、削除保護、RETAIN。

## dev / prod の分離（共有アカウント）

dev と prod を同じアカウントに置く場合、既定の CDK bootstrap では次の問題があります。bootstrap ロールは AdministratorAccess の実行ロールを持ち、deploy ロールはどのスタックでも更新・削除できます。そのため dev のパイプラインを奪われると、アカウント全体を握られます。MCPWiki はこれを次の仕組みで防いでいます。

1. **dev 専用の bootstrap**（qualifier `mwdev`、`scripts/bootstrap-dev.mjs`）。deploy、publishing、lookup、実行のすべてのロールに permissions boundary `MCPWikiDevBoundary` を付けます。
2. **dev のスタックが作るロールすべてに boundary を強制します**（スタックの `permissionsBoundary` に加え、CDK 内部のプロバイダのロールは synth 後の処理で補います）。boundary 自体が「boundary の付いていないロールの作成」を拒否するので、付け漏れがあればデプロイが失敗します（安全側に倒れます）。
3. **`MCPWikiDevBoundary`**（`src/infra/guard-stack.ts`、管理者が手動でデプロイ）の内容:
   - 使用するサービスだけを許可（EC2 などは拒否）
   - IAM の変更と PassRole は `MCPWiki-dev*` のロールだけ（boundary の付与が条件）。boundary の削除は拒否
   - AssumeRole は dev のロールと `cdk-mwdev-*` だけ（既定の bootstrap ロールへの昇格を遮断）
   - 他の CloudFormation スタックに属するリソースと、`mcpwiki:env=prod` タグの付いたリソースへの操作を拒否
   - prod のデータ（S3、DynamoDB、Lambda、SSM、ログ、Backup）と、既定の CDK アセットバケットを、名前でも拒否
   - CloudFront の関数とポリシーはタグを付けられないので、上のタグによる拒否が効きません。関数の変更は dev の名前（`*MCPWikidev*`）だけに限り、ポリシー（レスポンスヘッダ、キャッシュ、OAC など）のその場の更新は一律に拒否します。Wiki のレスポンスヘッダポリシーは内容のハッシュを論理 ID に含めるので、変更は作り直し（作成と削除）になります（CloudFormation は名前を変えただけではその場で更新します）。prod の配信に付いているポリシーは、CloudFront が削除を拒否します
   - Route 53 の変更は dev のホスト名配下だけ（同じゾーンにある他のサイトを守る）
4. **GitHub OIDC**: dev のロールは `environment:dev` かつ `ref:refs/heads/main` のときだけ引き受けられ、`cdk-mwdev-*` しか AssumeRole できません。prod のロールは `environment:prod` かつ `ref:refs/tags/v*` に限り、GitHub の承認も必要です。

IAM Policy Simulator で確認済みの結果: 境界下のロールからの prod スタックの更新、既定 bootstrap ロールの引き受け、IAM ユーザの作成、他のロールへのポリシー付与、prod のデータへのアクセス、他スタックのリソース操作、他のホスト名の DNS 変更は、すべて拒否されます。dev 自身の操作は許可されます。CloudFront の関数とポリシーに関する拒否（2026-10 の 2 回目のレビューで追加）は、合成結果をテスト（`test/guard.test.ts`）で検査しています。配備した境界での IAM Policy Simulator による確認は、別途行ってください。

**残るリスク:** CloudFormation 以外の方法で作られ、名前の規則にもタグにも当てはまらないリソース（手作業で作ったものなど）は、boundary の拒否条件に含まれません。完全に分離するには、アカウントを分けてください。

## 依存ライブラリの侵害（サプライチェーン）への対策

公開パッケージが侵害され、悪意あるコードが仕込まれる事態を想定しています。確実に検出する手段はないので、次の層を重ねて確率と影響範囲を下げています。

| 層 | 仕組み |
|---|---|
| すぐには取り込まない | Dependabot の cooldown（7 日、メジャー更新は 14 日）。CI でも公開から 7 日未満の版を拒否します（`scripts/supply-chain/review-lockfile.mjs`） |
| 怪しい兆候の検出 | 更新 PR ごとに npm レジストリを照会し、次を検査します: インストールスクリプトの追加、provenance（署名付きビルド証明）の欠落、レジストリ以外からの取得、sha512 以外の完全性ハッシュ（いずれも拒否）、公開者の変更と新規の推移的依存（警告）。`npm audit signatures` でレジストリ署名も検証します |
| 既知の悪性パッケージ | OSV-Scanner（OpenSSF malicious-packages を含む）を PR ごとと毎週実行し、取り込み済みの依存も継続的に照合します。例外は `osv-scanner.toml` に理由と期限（`effectiveUntil`）付きで記録し、期限を過ぎると再び失敗します |
| 実行時の依存は人が読む | ブラウザに同梱される依存（`marked` / `DOMPurify`）が変わると、旧版との差分を artifact に保存し、`runtime-deps-reviewed` ラベルが付くまで止めます |
| インフラへの影響 | 変更前後で CloudFormation を合成して比較します。依存だけの PR で IAM、ポリシー、CloudFront、Cognito などが変われば、`infra-diff-reviewed` ラベルが付くまで止めます。prod のリリース時は前回のタグとの差分を承認前に表示します（`scripts/supply-chain/template-diff.mjs`） |
| 権限の分離 | 依存のコードが動くジョブ（テスト、ビルド、synth、上記の検査）には認証情報がありません。AWS の認証情報を持つデプロイ用ジョブでは、`tools/deploy` の `aws-cdk` CLI（依存なしの 1 パッケージ）だけを `--ignore-scripts` でインストールし、合成済みのアセンブリをデプロイします（lint で検査） |

ラベルによる承認は、人が確認した結果を記録する手段です（`supply-chain-reviewed` は登録情報に関する指摘を受け入れます）。導入時の点検（バックフィル）では、公開から 7 日未満だった 12 パッケージを、`npm install --before` で 7 日以上前に公開された版に置き換えました。
**残るリスク:** 7 日以上気付かれない侵害や、正規の公開者による悪意ある変更は検出できない場合があります。OSV-Scanner のアクションが内部で使うコンテナイメージはタグ指定です。

## CI/CD と継続的なセキュリティレビュー

| 層 | 仕組み |
|---|---|
| コード | CodeQL (security-extended。CLI の仕様であるファイル↔HTTP の 2 ルールだけを `.github/codeql/codeql-config.yml` で理由付きで除外し、Windows の `.cmd` エディタ起動の 1 件だけを `codeql.yml` のゲートで「ルール + ファイル + 指摘の fingerprint」を指定して理由付きで承認済みとして扱う。承認済みの指摘も notice として毎回出力するので、不要になれば気付けます)、独自の lint（XSS につながる API、トークンの保存先、依存の許可リスト、MCP / CLI の削除禁止、ログに秘密を残さない、コードへの bidi 制御文字の直書きの禁止（Trojan Source）、メールアドレスから ID を作る `EmailSubscription` の禁止）、セキュリティ回帰テスト（`test/security.test.ts`） |
| 依存 | `npm audit`（実行時の依存）、`npm audit signatures`、Dependency Review（PR）、Dependabot（npm と Actions） |
| 秘密情報 | gitleaks（全履歴）、GitHub の Secret scanning と push protection |
| IaC | cdk-nag（AwsSolutions。例外はすべて理由を記録）、checkov（合成済みテンプレート。除外は `.checkov.yaml` に理由付きで記載） |
| パイプライン | zizmor、lint による「SHA 固定・`permissions` の明示・`id-token` は deploy ジョブのみ・`pull_request_target` 禁止」の検査、OpenSSF Scorecard |
| 実行環境 | デプロイ後のスモークテスト（ヘッダ、認証、リダイレクト）、OWASP ZAP baseline（毎週、dev）、AI セキュリティレビュー（任意、PR） |
| 公開時の情報管理 | Public リポジトリでは、ログ、サマリ、artifact を誰でも読めます。環境固有の値（アカウント ID、ホストゾーン、ホスト名、User Pool ID など）はマスクと伏せ字にし（`scripts/ci/mask.sh`、`scripts/ci/redact.mjs`）、合成済みのアセンブリは Environment シークレットを鍵に暗号化と改ざん検知を行います（`scripts/ci/seal.sh`、encrypt-then-MAC）。lint で強制しています。アラームの通知先（`MCPWIKI_ALARM_EMAIL`）は、そのままの形と記号を除いた形の両方をマスクし、公開の出力からはメールアドレスをすべて伏せ字にします。CI はダミーのアドレスで合成し、アドレスが購読先以外（論理 ID、構成上のパス、マニフェストなど）に出ていないことを検査します（`scripts/ci/check-email-exposure.mjs`） |
| デプロイ | build / synth は認証情報なしで実行し、deploy ジョブだけが OIDC を使います（`--ignore-scripts`、キャッシュなし、合成済みアセンブリをそのままデプロイ） |

## 2026-10 のセキュリティレビュー（対応状況）

| 重大度 | 指摘 | 状態 |
|---|---|---|
| High | dev の CI ロールから CDK bootstrap を経由してアカウント全体を操作できる | 対応済み（dev / prod の分離） |
| High | サプライチェーン（タグ指定のアクション、install scripts、ワークフロー全体での id-token） | 対応済み |
| Medium | Markdown 処理の ReDoS | 対応済み（線形化と入力上限） |
| Medium | 往復できない frontmatter で記事が壊れる | 対応済み（検証、保存前の往復確認、壊れた文書でも読めるようにする） |
| Medium | CLI のトークンで権限を拡大できる | 対応済み（Web 以外は縮小のみ） |
| Medium | 検索で閲覧できない記事の内容を推測できる | 対応済み |
| Medium | 通知メールの購読が CI デプロイで消える / ログの不足 / 秘密が環境変数に平文 / 共有の同時実行枠 | 対応済み |
| Low | 過去の版の範囲、ID 衝突、境界の偽装、トークン失効の競合、レビュー済みの権限、MCP の書き込み制限、カーソル、再インデックス、リンクの判定、属性の書き換え、外部画像、バックアップ、CAA など | 対応済み |
| Medium | 侵害の兆候（作った覚えのないアカウント、無効にしたアカウントの再有効化、大量のデータ取得）に気付く仕組みがない（2026 年 10 月の JPCERT/CC などの注意喚起を受けた点検） | 対応済み（重要な操作とアプリを通さない Cognito の操作の通知、User-Agent の記録、`scripts/ioc-check.mjs`）。公表された IP は、稼働開始以降のログに見つかりませんでした |
| Medium | 多要素認証が TOTP だけで、偽のログイン画面に弱い | 対応済み（パスキー。ユーザ検証を必須とし、MFA を満たす） |
| Medium | アラームの通知先のアドレスが、記号を除いた形で dev の公開デプロイログに出た（CDK の `EmailSubscription` がアドレスから論理 ID を作るため。GitHub のマスクは元の形にしか効かない） | 対応済み（該当の実行のログを削除、固定の ID に変更、lint と CI の検査、記号を除いた形もマスク）。prod には出ていません |
| Low | テストのコードに bidi 制御文字が直書きされていた | 対応済み（エスケープに置換し、lint で禁止） |
| Medium | dev の boundary が、タグを付けられない CloudFront の関数とポリシーを守れず、dev から prod の viewer-request 関数とセキュリティヘッダを書き換えられた | 対応済み（関数は dev の名前に限定、ポリシーの更新を拒否し、ヘッダポリシーは内容のハッシュで作り直す） |
| Medium | 拡張のバケットの任意のファイルが Wiki のオリジンで配信され、SRI を通さずにスクリプトを実行できた | 対応済み（設定した `script` だけを配信し、sandbox の CSP を付ける） |
| Low | 添付の署名付きアップロードを再利用すると、形式の確認後に中身を差し替えられた | 対応済み（確認した版に配信を固定） |
| Low（受容） | WAF の本文ルールの一部が count のまま | 記事の本文に HTML やコード例が入るため。描画時の無害化と CSP で補っています |

## 既知の制約

- Cognito Plus（脅威保護）は使っていません（コストのため）。
- dev には WAF を付けていません（コストのため）。スロットリング、予約同時実行数、ユーザ単位のレート制限で補っています。
- オリジン用シークレットのローテーションは手動です（値を更新したあと再デプロイ。切り替えの間、短時間 403 が出ます）。
- パスキーを使えない場面のために、パスワードと TOTP でのサインインを残しています。TOTP は偽のログイン画面に弱いので、全員がパスキーに移ったら外すことを検討します。
- MCPWiki からは、利用者が登録したパスキーの一覧を取得できません（`aws.cognito.signin.user.admin` スコープのトークンが必要で、API はこれを拒否しています）。登録済みの端末でもう一度登録しようとすると、ログイン画面に「Passkey is not supported」と表示されます。
- アプリを通さない Cognito の操作の検知は、アカウントの CloudTrail（マルチリージョン証跡）に依存します。対象はユーザ単位の管理操作だけで、ユーザプールの設定変更（CloudFormation のデプロイでも行われる）は通知しません。
