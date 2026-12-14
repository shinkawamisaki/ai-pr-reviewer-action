# AI PR Reviewer (by Misaki)

Gemini、Claude、GPT-4o など複数のAIモデルに対応した、ルールベースで厳格な AI Pull Request レビュアー GitHub Action です。

このアクションは、プロジェクト独自のルール（例: `AGENTS.md` や `CONTRIBUTING.md`）に基づいてPull Requestのコードを自動でレビューします。セキュリティリスク、ハードコードされたシークレット、アーキテクチャ上の欠陥などを検知し、GitHubの「Suggested Changes（修正案の提案）」形式で具体的な修正コードをフィードバックします。

## 主な機能 (Features)
- **マルチプロバイダー対応**: Gemini / Claude / GPT-4o など、LiteLLM が対応する100以上のモデルを `model` パラメータ1つで切り替え可能。
- **厳格なルール適応**: あなたのリポジトリ独自のルールに従ってコードをレビューします。
- **Fail-Closed ゲート (v3)**: 合格は AI が「RESULT: PASS」を明示した場合のみ。プロンプトインジェクションの成功や形式逸脱で判定が得られない場合は「検閲不能」としてブロックします（`strict_verify` で制御）。
- **審査基準は base コミットから読む (v3)**: ルール・判例・プロンプトは PR 適用「前」のコミットから取得します。「ルールを骨抜きにするPR」をその骨抜き後のルールで審査してしまう自己参照の穴を塞ぎます。
- **プロンプトインジェクション対策 (v3)**: diff を `<diff>` デリミタで囲み、diff 内に埋め込まれた指示を実行しないようプロンプトで明示します。
- **判例ファイル対応 (v3)**: ルール（憲法）とは別に、過去の人間判断を記録した判例ファイル（`active_rules_file`）をルールより優先して適用できます。
- **プロンプトの外部ファイル化 (v3)**: レビュープロンプトをリポジトリ内のファイルに差し替え可能（`prompt_file`）。promptfoo 等の回帰テストと本番が同一プロンプトを読む構成にできます。
- **セキュリティ・ファースト**: AIにデータを送る前に、ソースコード内の機密情報（パスワードやトークン、IPアドレスなど）を自動でマスク（秘匿化）します。変数参照（`${VAR}` 等）は実値ではないためマスクせず、誤検知を防ぎます。
- **開発者体験 (DX) の向上**: 
  - そのまま取り込める具体的な修正コード（````suggestion````）を提案します。
  - Draft状態のPRでは、違反があってもマージをブロックせず開発の妨げになりません。Commit Status は Success ではなく **Pending** とし、Ready 転換後の再実行までゲートを閉じたまま保ちます（draft→ready のすり抜け防止）。
  - 毎回新しいコメントを投稿してタイムラインを荒らすのではなく、AIのコメントを上書き（Update）して綺麗に保ちます。
- **除外設定 (Ignore Patterns)**: `*.lock` や `dist/*` などの不要なファイルを除外して、APIコストの節約とノイズ削減が可能です。
- **レート制限への配慮**: API の無料枠利用時でも安定して動作するよう、簡易的なリトライロジックを内蔵しています。
- **ログの永続化（蓄積）**: レビュー結果を任意のパスにファイル出力できます。GitHub Actionsの Artifacts 機能と組み合わせることで、過去の全レビュー結果を「証跡」として溜めておくことが可能です。

## 使い方 (Usage)

各バージョンは同じ番号のタグ（`vX.Y.Z`）で公開しています。`v3` は最新の 3.x を指す移動タグで、
ワークフローの `uses: shinkawamisaki/ai-pr-reviewer-action@v3` はこれを参照します。

### 1. APIキーの取得とシークレット登録

使いたいプロバイダーのAPIキーを取得し、導入先リポジトリの **Settings > Secrets and variables > Actions** に登録してください。

| プロバイダー | APIキー取得先 | シークレット名 |
|---|---|---|
| Google Gemini（デフォルト） | [Google AI Studio](https://aistudio.google.com/) | `GEMINI_API_KEY` |
| Anthropic Claude | [Anthropic Console](https://console.anthropic.com/) | `ANTHROPIC_API_KEY` |
| OpenAI | [OpenAI Platform](https://platform.openai.com/) | `OPENAI_API_KEY` |

### 2. GitHub Actions の設定（利用する側のリポジトリでの作業）

導入先リポジトリに `.github/workflows/ai-pr-reviewer.yml` を作成して、以下のコードをコピー＆ペーストしてください。

#### Gemini（デフォルト・無料枠あり）

```yaml
name: AI PR Reviewer (by Misaki)

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      statuses: write  # Commit Status（Draft=Pending ゲート）の投稿に必要
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run AI PR Reviewer
        uses: shinkawamisaki/ai-pr-reviewer-action@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          gemini_api_key: ${{ secrets.GEMINI_API_KEY }}
```

GitHub Variables でモデルを一元管理したい場合は、リポジトリ（または Organization）の **Settings > Secrets and variables > Actions > Variables** に `AI_REVIEWER_MODEL` を登録し、`model: ${{ vars.AI_REVIEWER_MODEL }}` と書くと、ワークフローを編集せずにモデルを切り替えられます。

#### Claude に切り替える場合

```yaml
      - name: Run AI PR Reviewer
        uses: shinkawamisaki/ai-pr-reviewer-action@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          model: 'claude-opus-4-7'
```

#### GPT-4o に切り替える場合

```yaml
      - name: Run AI PR Reviewer
        uses: shinkawamisaki/ai-pr-reviewer-action@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          openai_api_key: ${{ secrets.OPENAI_API_KEY }}
          model: 'gpt-4o'
```

### 3. 全オプション一覧

```yaml
      - name: Run AI PR Reviewer
        uses: shinkawamisaki/ai-pr-reviewer-action@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          gemini_api_key: ${{ secrets.GEMINI_API_KEY }}
          # オプション: 使用するモデル（デフォルト: 'gemini/gemini-2.5-flash'）
          model: 'gemini/gemini-2.5-flash'
          # オプション: temperature（0〜2・デフォルト: '0'＝判定の再現性を優先）。
          #   Gemini 3 系は Google の推奨どおり '1.0' を指定（下げると推論のループや性能の低下が起きうる）。
          #   '' にすると temperature を送らず、モデルの既定値を使います
          temperature: '0'
          # オプション: 読み込ませたいルールファイルのパス（デフォルト: '.clinerules'。
          #   新規導入なら、ツール非依存の慣習名 'AGENTS.md' を明示するのを推奨）
          # ※ v3 から PR の base コミットから読み込みます（自己参照の遮断）。
          #    PR で新規追加した基準ファイルは採用されず、次の PR から有効になります
          rules_file: 'AGENTS.md'
          # オプション: 判例ファイル（過去の人間判断）。ルールより優先して適用されます
          active_rules_file: 'logs/active_rules.md'
          # オプション: レビュープロンプトをリポジトリ内のテンプレートに差し替え
          # （プレースホルダ: {{rules}} / {{active_rules}} / {{diff}} / {{language}}）
          prompt_file: 'prompts/reviewer_prompt.txt'
          # オプション: fail-closed 制御（デフォルト: 'true'）。
          # 'false' にすると判定不能時（インジェクション・API障害等）にブロックせず通します
          strict_verify: 'true'
          # オプション: Commit Status の投稿（デフォルト: 'true'）。statuses: write 権限が必要
          set_commit_status: 'true'
          # オプション: Commit Status のコンテキスト名（デフォルト: 'AI PR Reviewer'）
          status_context: 'AI PR Reviewer'
          # オプション: レビュー結果をファイルとして保存したい場合にパスを指定
          output_path: 'ai-review-report.md'
          # オプション: レビュー対象から除外するファイルのパターン
          exclude_patterns: '*-lock.json,*-lock.yaml,*.lock,dist/*,node_modules/*,vendor/*'
          # オプション: 出力言語（'ja-JP' または 'en-US'）
          language: 'ja-JP'
```

### 強制ゲートとして使う（必須ステータスチェック・推奨）

Draft→Ready のすり抜け防止（Pending ゲート）は **Commit Status** が担います。ワークフローのジョブ結果ではなく、このアクションが投稿する Status コンテキスト（デフォルト: `AI PR Reviewer`）を必須チェックに指定してください。

1. リポジトリの **Settings > Branches > Branch protection rules** で対象ブランチのルールを開く
2. **Require status checks to pass before merging** を有効化
3. ステータス一覧から `AI PR Reviewer` を選択（一度実行されると候補に現れます）

これにより「Draft 中は警告のみ・Ready になったら再実行で PASS するまでマージ不可」が機械的に強制されます。

### 対応モデル一覧（例）

| モデル | `model` に指定する値 | 必要なシークレット |
|---|---|---|
| Gemini 2.5 Flash（デフォルト） | `gemini/gemini-2.5-flash` | `GEMINI_API_KEY` |
| Gemini 2.5 Pro | `gemini/gemini-2.5-pro` | `GEMINI_API_KEY` |
| Claude Opus 4.7 | `claude-opus-4-7` | `ANTHROPIC_API_KEY` |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | `ANTHROPIC_API_KEY` |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | `ANTHROPIC_API_KEY` |
| GPT-4o | `gpt-4o` | `OPENAI_API_KEY` |
| GPT-4o mini | `gpt-4o-mini` | `OPENAI_API_KEY` |
| Gemini via **Vertex AI** | `vertex_ai/gemini-2.5-flash` 等 | 不要（WIF/ADC 認証・下記） |

その他 LiteLLM が対応するモデルは [LiteLLM Providers](https://docs.litellm.ai/docs/providers) を参照してください。

Gemini 3 系のモデルを使うときは、`temperature: '1.0'` を併せて指定してください（Google は Gemini 3 系の temperature を既定の 1.0 から下げないよう勧めています。下げると推論のループや性能の低下が起きうるためです）。デフォルトの `'0'` は判定の再現性を優先した値です。

### Vertex AI 経由で使う（API キー不要・GCP 請求に一本化）

AI Studio の API キーを発行せず、**Workload Identity Federation (WIF)** で GCP の Vertex AI を呼べます。
コストは GCP プロジェクトの Cloud Billing（後払い）に載り、AI Studio のプリペイドクレジット管理が不要になります。

GCP 側の準備（Terraform 等で）: レビュー用サービスアカウント + `roles/aiplatform.user` + 対象リポジトリからの `roles/iam.workloadIdentityUser` バインド。

```yaml
permissions:
  contents: read
  pull-requests: write
  statuses: write
  id-token: write   # WIF に必要

steps:
  - uses: actions/checkout@v4

  - name: Auth (WIF)
    id: auth
    uses: google-github-actions/auth@v3
    with:
      project_id: 'your-gcp-project'
      workload_identity_provider: 'projects/123456789/locations/global/workloadIdentityPools/your-pool/providers/your-provider'
      service_account: 'ai-reviewer-sa@your-gcp-project.iam.gserviceaccount.com'

  # 本アクションは Docker コンテナで動くため、ホストと別のパス空間になる。
  # auth が書いた ADC（external_account JSON と OIDC トークンの file 参照）を
  # コンテナ内パスに読み替えたコピーを作って渡す。
  - name: ADC をコンテナ内パスへ変換
    run: |
      sed -e "s|$GITHUB_WORKSPACE|/github/workspace|g" \
          -e "s|$RUNNER_TEMP|/github/runner_temp|g" \
          "${{ steps.auth.outputs.credentials_file_path }}" > "$GITHUB_WORKSPACE/gha-adc-container.json"
      echo "GOOGLE_APPLICATION_CREDENTIALS=/github/workspace/gha-adc-container.json" >> "$GITHUB_ENV"

  - name: Run AI PR Reviewer
    uses: shinkawamisaki/ai-pr-reviewer-action@v3
    env:
      VERTEXAI_PROJECT: 'your-gcp-project'
      VERTEXAI_LOCATION: 'asia-northeast1'
    with:
      github_token: ${{ secrets.GITHUB_TOKEN }}
      model: 'vertex_ai/gemini-2.5-flash'
```

### 4. ログの確認・蓄積方法

`output_path` を設定した場合、GitHub Actions の実行完了後に、以下の手順で AI の指摘内容をダウンロードして確認できます。

1. 対象リポジトリの **Actions** タブを開く。
2. 最新のワークフロー実行結果をクリック。
3. 画面最下部の **Artifacts** セクションにある `ai-review-report` をクリックしてダウンロード。

```yaml
      # レビュー結果を GitHub Artifact として保存する例
      - name: Upload review report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ai-review-report
          path: ai-review-report.md
```

### 5. プロジェクトルールの追加（推奨）

AIに「どういう基準でレビューしてほしいか」を教えるため、リポジトリの直下に `AGENTS.md`（AI エージェントへの指示を置く慣習名。Claude Code / Codex / Cursor 等も読む）や `REVIEW_GUIDELINES.md` というファイルを作成し、`rules_file` でパスを指定します。既定値は後方互換のため `.clinerules`（Cline 時代の名称）のままです。

> **注意: CodeRabbit を併用している場合。** CodeRabbit は `**/AGENTS.md` や `**/CLAUDE.md` を規約ファイルとして自動検出します。このアクションとは別の独立したレビュアーとして運用したい（同じ憲法で二重に審査させたくない）場合は、`.coderabbit.yaml` で `knowledge_base.code_guidelines.enabled: false` を設定してください。

`AGENTS.md` の記述例:
```markdown
# プロジェクト憲法
1. パスワードやAPIキーは絶対にハードコーディングしないでください。必ず環境変数を使用してください。
2. 適切なエラーハンドリングを行ってください。単なる `except:` などの記述は禁止です。
3. 内部のIPアドレスは設定ファイルから読み込めるようにしてください。
```

## 制限事項 (Limitations)

- **プロンプトインジェクション**: v3 で多層対策（`<diff>` デリミタ＋指示の明示＋Fail-Closed 判定）を導入しましたが、LLM の性質上、操作の可能性をゼロにはできません。AIレビューの結果は参考情報として扱い、最終的な判断は必ず人間が行ってください。
- **機密情報マスキングの範囲**: マスキング処理はキーワード（password / secret / token 等）に続くリテラル値を対象としています。JWTやBearerトークンなど、非標準の変数名を持つシークレットは検出されない場合があります。

## 必要な権限 (Permissions)
- `pull-requests: write` — PRへのコメント投稿（必須）
- `statuses: write` — Commit Status の投稿（v3 推奨。無い場合は警告を出してコメントのみで動作し、Draft=Pending ゲートは機能しません）

うまく動かない場合は、リポジトリの **Settings > Actions > General > Workflow permissions** が「Read and write permissions」になっているか確認してください。


## 依存の更新

依存は `requirements.in`（直接依存・人が編集）と `requirements.txt`（全推移依存をバージョンと
ハッシュで固定した生成物）の二層です。Docker ビルドは `pip install --require-hashes` で
インストールするため、固定と一致しない配布物は入りません。ベースイメージも `Dockerfile` で
パッチバージョンまで固定しています。

更新するときは `requirements.in` のバージョンを変えてから再生成し、ハッシュ付きでインストール
できることを確認してからコミットしてください（`uv` は `brew install uv` または
https://docs.astral.sh/uv/ ）。

```bash
uv pip compile requirements.in --python-version 3.11 --universal --generate-hashes -o requirements.txt
uv venv --python 3.11 --seed /tmp/venv && /tmp/venv/bin/pip install --require-hashes -r requirements.txt
```

`requirements.txt` を手で編集しないでください。上げる前に PyPI の公開日と OSV（既知脆弱性）を
確認する運用を推奨します。

## 変更履歴 (Changelog)

### [3.2.0] - 2026-12-14
- **`temperature` の入力を追加**（デフォルト `'0'`＝これまでと同じ動き）。Gemini 3 系は Google の推奨どおり `'1.0'` を指定する。
  `''` にすると temperature を送らず、モデルの既定値を使う。0〜2 の数値でない値はエラーで止める（打ち間違いで判定の揺れ方が
  知らないうちに変わるのを防ぐ）
- temperature を受け付けないモデルで外して 1 回だけ再試行する動き（3.1.3）は、指定した値でも同じ

### [3.1.7] - 2026-09-20
- **単体テストを追加**（`tests/test_reviewer.py`、33 件、API 呼び出しなし）と CI（`.github/workflows/tests.yml`）。
  3.1.2〜3.1.6 で本番で踏んだ不具合（プロバイダ判定、temperature 非対応モデル、除外一覧がステータス投稿を壊す）を
  再発防止のテストとして固定
- テストできるように、diff の除外処理（`filter_diff`）、プロンプト組み立て（`build_prompt`）、判定の解析
  （`parse_verdict`）を純粋関数に切り出した。動作は変更なし

### [3.1.6] - 2026-09-19
- **修正**: 3.1.5 で、除外ファイルがある PR では判定後に `TypeError: 'str' object is not callable` で落ちていた
  （ローカル変数 `status` がコミットステータス投稿関数を上書きしていた）。変数名を変更

### [3.1.5] - 2026-09-19
- **注入対策**: `{{excluded_files}}` に入るファイル名は PR 作成者が自由に付けられるため、同梱プロンプトで
  `<excluded_files>` で囲み「信頼しないデータ」として指示 0 のガード対象に含めた。エンジン側でも制御文字を
  除去し長さを制限する
- 除外ファイルに `(added)` / `(modified)` / `(deleted)` を付け、AI が「新規追加なのに配線が無い」と誤推論しないようにした

### [3.1.4] - 2026-09-19
- **修正**: `exclude_patterns` で除外したファイルを、AI が「参照先ファイルの欠落」として FAIL にしていた。
  除外したファイル名の一覧を新しいプレースホルダ `{{excluded_files}}` でプロンプトに渡す（同梱プロンプトに
  節を追加）。独自プロンプトにプレースホルダが無い場合は diff の先頭に注記を入れる

### [3.1.3] - 2026-09-19
- **修正**: `temperature=0` を受け付けないモデル（例 `claude-sonnet-5`。LiteLLM が `UnsupportedParamsError` を返す）で
  レビューが「AI API call failed」で止まっていた。その場合は temperature を外して再試行する（notice を出す。
  判定の再現性は下がる）。`claude-haiku-4-5` や Gemini は従来どおり temperature=0 で動く

### [3.1.2] - 2026-09-19
- **修正**: `model` にプロバイダ接頭辞の無いモデル名（例 `claude-sonnet-5`、`claude-opus-4-7`）を指定すると
  OpenAI 扱いになり `No API key found for provider 'openai'` で止まっていた。プロバイダ判定を LiteLLM の
  解決結果（`get_llm_provider`）に合わせ、`claude-*` は Anthropic、`gpt-*` は OpenAI として鍵を確認する。
  `vertex_ai/*` など鍵を使わないプロバイダは事前確認をスキップする

### [3.1.1] - 2026-09-19
- **依存の固定**: `requirements.txt` を全推移依存（62 パッケージ）のバージョン＋ハッシュ固定に変更し、
  Docker ビルドを `pip install --require-hashes` に。直接依存は `requirements.in` に分離
  （litellm 1.101.0 / requests 2.34.2 / google-auth 2.58.0。いずれも OSV に既知脆弱性なしを確認）
- ベースイメージを `python:3.11.16-slim` に固定
- 動作変更なし（入力・出力・判定ロジックは 3.1.0 と同じ）

### [3.1.0] - 2026-07-03
- **Vertex AI サポート**: `model: vertex_ai/gemini-2.5-flash` 等で、API キーの代わりに WIF/ADC 認証の Vertex AI を利用可能に（コストを GCP の Cloud Billing に一本化できる）
- litellm が optional 依存にしている `google-auth` を明示追加（無いと `vertex_ai/*` 指定時に `ImportError: No module named 'google'` で落ちる。litellm 1.90.2 で実測）
- README に GitHub Actions での WIF 構成例（Docker アクション内の ADC パス変換を含む）を追記。実リポジトリの PR で動作検証済み
- API キー方式（`gemini/*` / `claude-*` / `gpt-*`）の既存動作に変更なし

### [3.0.0] - 2026-06-12
セキュリティゲートとしての構造強化（Fail-Closed 化）。

- **[Breaking] Fail-Closed 判定**: 合格は「RESULT: PASS」の明示一致のみ。判定不能な出力（インジェクション成功・形式逸脱）は `strict_verify: 'true'`（デフォルト）でブロックされます。従来の「FAILを含まなければ合格」は廃止
- **[Breaking] 審査基準を PR の base コミットから読むよう変更**（`rules_file` / `active_rules_file` / `prompt_file`）。ルールを骨抜きにするPRを骨抜き前のルールで審査します
- `<diff>` デリミタと指示0によるプロンプトインジェクション対策
- レビュープロンプトを外部テンプレートファイル化（`prompt_file` で差し替え可能。本番と回帰テストで同一プロンプトを共有する構成が可能に）
- 判例ファイル対応（`active_rules_file`。ルールより優先適用）
- Commit Status 投稿（`set_commit_status` / `status_context`）。Draft PR の FAIL は Success ではなく **Pending** とし、draft→ready 転換のすり抜けを防止
- マスク処理の誤検知修正: 変数参照（`${VAR}` / `process.env.X` 等）をマスクしないよう改善

### [2.0.0] - 2026-05-12
- マルチプロバイダー対応（LiteLLM 経由で Gemini / Claude / GPT-4o ほか100以上のモデルをサポート）
- `model` 入力パラメータを追加（デフォルト: `gemini/gemini-2.5-flash`）
- `anthropic_api_key`、`openai_api_key` 入力パラメータを追加

### [1.0.0] - 2026-05-10
- 初回リリース（Gemini 2.5-flash 対応、マルチ言語、除外設定、ファイル出力機能搭載）

## 作者 (Author)

**shinkawa.misaki**

- **GitHub**: [shinkawamisaki](https://github.com/shinkawamisaki)
- **Email**: [shinkawa.misaki@gmail.com](mailto:shinkawa.misaki@gmail.com)

## ライセンス
Apache License 2.0
