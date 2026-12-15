# e2e バージョン履歴まとめ（0.15.0 〜 0.26.1）

作成日: 2026-12-15

## 出典と注意点

- 一次情報は、公式リポジトリ [`e2e-inc/e2e`](https://github.com/e2e-inc/e2e)（旧 `tester-army/e2e`）の [`packages/e2e/CHANGELOG.md`](https://github.com/e2e-inc/e2e/blob/main/packages/e2e/CHANGELOG.md) です。2026-12-15 時点の `main` を参照しました。
- リリース日は、npm レジストリに記録された公開日時（UTC）です。日本時間では翌日になる版があります（0.15.0、0.16.0、0.20.0、0.21.0、0.21.3、0.25.0、0.26.0）。
- 対象は、npm の `e2e` パッケージとして公開された安定版だけです。`canary` と `nightly` のプレリリースは除いています。
  - 0.14.0 以前は CHANGELOG にはありますが、npm の `e2e` という名前では公開されていません（npm の 0.1.0 は「Coming soon」の仮置きです）。
- 2026-12-15 時点の最新安定版は **0.26.1** です。次の 0.27.0 は nightly だけが出ています。
- 本文の説明とコード例は、CHANGELOG の記述を日本語に要約したものです。私たちの環境で動作を確かめたものではありません。
- このリポジトリの `hotel-e2e` と `vite-e2e` は、2026-12-15 に e2e 0.21.3 から **0.26.1** に上げました。そのときに確かめたことは、最後の章にまとめています。

## 一覧

「破壊的」の列は、CHANGELOG で **Breaking** と明記された変更があるかを示します。

| バージョン | リリース日（UTC） | 破壊的 | 概要 |
|---|---|---|---|
| [0.15.0](#0150) | 2026-09-30 | あり | 最初の公開版。Web エンジンのフィクスチャ名を `browser` に変更。`app` はターゲットに書く形に統一。`toMatchSchema`、`e2e feedback` を追加 |
| [0.15.1](#0151) | 2026-10-01 | - | npm のパッケージページと同梱スキルの修正 |
| [0.15.2](#0152) | 2026-10-02 | - | ドキュメントをパッケージに同梱。DeepSeek V4 と Claude の強制ツール選択への対応 |
| [0.16.0](#0160) | 2026-10-02 | - | 依存を軽量化（117 → 29 パッケージ）。MCP と explore のテレメトリ |
| [0.17.0](#0170) | 2026-10-04 | あり | OpenCode Console でのログイン。`playwright-core` を固定で内蔵。中断したテストを失敗と数えない |
| [0.18.0](#0180) | 2026-10-06 | あり | Node.js 22.22.3 以上 / 24.8.0 以上が必須に。MCP セッションの既定をヘッドレスに |
| [0.19.0](#0190) | 2026-10-09 | あり | `toHaveScreenshot` による画像比較。独自形式のトレース（Markdown）。リプレイキャッシュのキーからエンジン版を除外 |
| [0.20.0](#0200) | 2026-10-12 | - | `e2e run --watch`（ウォッチモード） |
| [0.21.0](#0210) | 2026-10-14 | - | `--max-duration`、`--cache-dir` / `E2E_CACHE_DIR`、`e2e init` のフラグ指定、`openHost()` |
| [0.21.1](#0211) | 2026-10-15 | - | `e2e/runner` の `run()` を公開。パイプ時のクラッシュ修正 |
| [0.21.2](#0212) | 2026-10-16 | - | エージェントのタップに修飾キー。ワーカーが重いファイルから先に実行 |
| [0.21.3](#0213) | 2026-10-23 | - | テストフィルタ（`--changed-since`）、`e2e upgrade`、`e2e init --example`、JS 設定ファイル、`locator.or()` |
| [0.22.0](#0220) | 2026-10-30 | あり | シークレット入力後もモデルにスクリーンショットを送る。MCP の `run_code`、`drag_at`、録画 API |
| [0.23.0](#0230) | 2026-11-05 | あり | `e2e doctor`、`test.fail`、エンジンプロトコル、`resize_viewport`。`inputValue()` などの挙動を Playwright に合わせた |
| [0.23.1](#0231) | 2026-11-13 | - | `e2e explore --changed-since`、`e2e run --step`、Bun 対応、タブ切り替え |
| [0.24.0](#0240) | 2026-11-19 | あり | フィクスチャをオンデマンドで準備。ワーカースコープのフィクスチャ。`@e2e-dev/core` を分離。`test.each` |
| [0.25.0](#0250) | 2026-11-25 | あり | `request` フィクスチャ、`requires` を廃止して `platforms` に一本化、レポーターの作り直し、ファイル内並列実行 |
| [0.26.0](#0260) | 2026-11-30 | あり | 否定マッチャーの判定を Playwright に合わせた。`services`、`test.step`、`e2e merge-reports`、デスクトップ / Electron の `init` |
| [0.26.1](#0261) | 2026-12-02 | - | タイムアウトの報告とワーカーフィクスチャの修正 |

### リリースの流れ

- **9月末〜10月中旬（0.15〜0.21）**: 公開直後で、ほぼ毎日リリースが出ていました。設定の形やフィクスチャ名など、基本的な API が固まっていった時期です。
- **10月下旬〜11月（0.21.3〜0.25）**: CI での使い勝手（テストフィルタ、`doctor`、`upgrade`）と、コーディングエージェント向けの MCP 機能が大きく伸びました。0.24 と 0.25 では、フィクスチャとテスト API を Playwright / Vitest に近づける破壊的変更が続きました。
- **11月末〜（0.26）**: デスクトップアプリと Electron への対応、外部サービスを扱う `services` が入りました。

---

## 0.15.0

リリース日: 2026-09-30

npm に最初に公開された版です。それまでの canary 版から、API の名前と設定の形が大きく整理されました。

### 破壊的変更

**Web エンジンのフィクスチャ名が `web` から `browser` に変わりました。**

```ts
// 0.15.0 以降
test('トップを開く', async ({ screen, browser }) => {
  await browser.goto('/');
  await expect(browser).toHaveURL('/');
});
```

- 型も `Web` → `Browser`、`WebExpectation` → `BrowserExpectation` に変わりました。
- エンジンの生成関数 `web()` と、`WebRoute` などの型の名前はそのままです。

**テスト対象のアプリ（`app`）は、ターゲットの中にだけ書きます。**

```ts
// 0.15.0 以降
export default {
  targets: [{ engine: web(), app: { url: 'http://localhost:3000', command: { ... } } }],
};
```

- `web({ url })`、`mobile({ app })`、トップレベルの `app` などの古い書き方は、設定の読み込み時に `INVALID_CONFIG` になります。

**クレデンシャルとシークレットが別の名前空間になりました。**

- `secrets.get(name)` は `config.secrets` だけを返します。クレデンシャルのパスワードは `credentials.user(name).password` で取ります。

### 主な追加

- `getByRole` の第2引数に、アクセシブルネームを直接書けるようになりました。オブジェクト形式も引き続き使えます。

  ```ts
  screen.getByRole('button', 'Sign in');
  screen.getByRole('button', 'save', { exact: false });
  ```

- `expect(value).toMatchSchema(schema)`: Zod などのスキーマで値を検証し、型付きの値を返します。API テストで便利です。

  ```ts
  const users = expect(await response.json()).toMatchSchema(z.array(User));
  ```

- `describe`、`beforeEach` などのフックを `e2e` から直接 import できるようになりました。
- `e2e feedback`: バグ報告や機能要望を e2e チームに送るコマンドです。送信前にシークレットらしき値は伏せられます。

### 主な修正

- 120 秒応答のないモデルリクエストは中断して再送します。
- `agent.extract` がスキーマに合わせて値をでっち上げないようになりました。画面にない場合は `ASSERTION_INCONCLUSIVE` で失敗します。
- 設定の下位の階層でも未知のキーを拒否します。たとえば `app: { url, comand }` のタイプミスは `INVALID_CONFIG` になり、近いキー名（`command`）を示します。

## 0.15.1

リリース日: 2026-10-01

- npm のパッケージページに README とキーワードが載るようになりました。
- 同梱スキル（`e2e init`、`e2e guide`）の設定例を、0.15.0 の新しい形（`targets: [{ engine: web(), app: { ... } }]`）に直しました。

## 0.15.2

リリース日: 2026-10-02

- **ドキュメントがパッケージに同梱されました。** コーディングエージェントが `node_modules/e2e/docs` をオフラインで読めます。
- DeepSeek V4 で、エージェントの最初の手順が `MODEL_PROVIDER_FAILED` で失敗する問題を直しました。
- `@ai-sdk/anthropic` 経由の Claude Sonnet 5.5 など、強制ツール選択を黙って `auto` に下げるプロバイダに対応しました。
- `e2e init` がモデルゲートウェイを設定するとき、`ai` の隣に `zod` も追加します。Yarn ではピア依存が自動で入らず、設定の読み込みに失敗していました。
- `expect(value).toBeDefined()` が `null` でも通るようになりました（Playwright / Jest と同じ）。
- モデルにつながらなかった失敗（`MODEL_PROVIDER_FAILED` など）では、リプレイキャッシュを削除しなくなりました。

## 0.16.0

リリース日: 2026-10-02

- **インストールが軽くなりました。** `e2e` の依存は 117 パッケージから 29 パッケージに、容量は約 36MB から約 31MB になりました。MCP サーバーが、HTTP サーバー一式を含まない `@modelcontextprotocol/server` に移ったためです。
- 匿名テレメトリが `e2e mcp` と `e2e explore` も対象にしました。
- ロケータのマッチャーが `{ checked: false }`、`{ visible: false }` などのオプションと `{ ignoreCase }` を正しく扱うようになりました。以前は無視されていて、`toBeChecked({ checked: false })` がチェック済みの箱で通っていました。
- シークレットの値が、テスト名、手順のラベル、`agent.act` の指示文などでも伏せられるようになりました。

## 0.17.0

リリース日: 2026-10-04

### 破壊的変更

**`@e2e-dev/web` が `playwright-core` を固定バージョンで内蔵するようになりました。**

- プロジェクトで Playwright を入れる必要がなくなりました。アプリ自身のテストで使っていなければ、`playwright` は依存から外せます。

**中断したテストを「失敗」と数えなくなりました。**

- `report.json` に `run.summary.interrupted` が増え、`failed` は失敗とタイムアウトだけを数えます。

### 主な追加

- **OpenCode Console でのサインイン**: `e2e login opencode-console` で、OpenCode Zen / Go のモデルをエージェントに使えます。
- `copilot()` が、Responses API でしか提供されないモデル（`gpt-6-luna` など）を呼べるようになりました。

### 主な修正

- リプレイキャッシュが、効果の出なかった手順を通さなくなりました。キーにエージェント名とコンテキストのハッシュが入り、ペルソナ間で記録が混ざりません。
- `PROJ-016` のような ID を含む URL を `:id` として扱い、別のレコードでも記録を再生できるようになりました。
- 明示的なナビゲーションが許可リスト方式になりました。`http:`、`https:`、`about:blank` 以外は `POLICY_DENIED` です。
- `--strict-cache` で、別のキーに記録が残っている手順（アップグレード後など）を `REPLAY_STALE` で失敗させます。以前は黙ってモデルを呼んでいました。

## 0.18.0

リリース日: 2026-10-06

### 破壊的変更

**Node.js の要件が `^22.22.3 || >=24.8.0` になりました。**

- Node.js 22.12〜22.22.2、23、24.0〜24.7 では CLI が起動しません。
- 私たちの検証でも、最初は Node 22.20.0 で要件を満たしていませんでした（[検証レポート](tester-army-e2e-verification.md)）。

### 主な追加・変更

- `e2e mcp` のセッションが、既定でヘッドレスになりました。エージェントが `open_session {headed: true}` でセッションごとに選べます。
- `screen.swipe({ from, to, duration })` に `duration` が増えました。

### 主な修正

- テストがワーカーのイベントループを止めても（`while (true) {}`）、実行全体が止まらなくなりました。ワーカーを終了させて `TEST_TIMEOUT` と報告します。
- `agent.assert` と `agent.waitFor` が、同じ値が複数か所にあって一方が矛盾する場合に失敗するようになりました。たとえば、注文の合計は正しいのに支払いボタンの金額が違う場合です。
- シークレットが Playwright のトレースやダウンロードに残る問題を、いくつか直しました。

## 0.19.0

リリース日: 2026-10-09

### 破壊的変更

- `test.skip(...)` の前に `expect.soft` が失敗していたら、テストは失敗になります（Playwright と同じ）。以前は「スキップ」と報告され、終了コードは 0 でした。

### 主な追加

**`toHaveScreenshot` による画像比較**

```ts
await expect(screen).toHaveScreenshot('home.png');       // 画面全体
await expect(screen.getByRole('dialog')).toHaveScreenshot(); // 要素だけ
```

- 基準画像はテストファイルの隣に、ターゲットと OS ごとに保存されます。
- `--update-snapshots`（`-u`）で、ない画像と違う画像を書き直します。

**トレースが e2e 独自の形式になりました。**

- Playwright の zip の代わりに、テストごとの Markdown ページ（`.e2e/results/<test>/trace.md`）を書きます。どのエンジンでも使えます。
- 既定は `retain-on-failure` です。失敗したテストの下に、ターミナルがトレースの場所を表示します。
- 各手順に、操作した要素、アサーションが読んだ値、リプレイキャッシュの判断が載ります。

**その他**

- `locator.dblclick()` を `doubleTap()` の別名として追加しました。Playwright や Cypress から移したテストがそのまま動きます。
- `e2e/runner` の `list` で、実行される予定のテストをプロセス内で取れます。

### 主な修正

- **リプレイキャッシュのキーからエンジンのバージョンを外しました。** `@e2e-dev/web` を上げても、コミット済みの記録が使えます。ただし、この版より前の記録は古いキーのままなので、一度記録し直しになります。
- `--strict-cache` は、`read-write` モードでも記録を書き込まず削除もしません。

## 0.20.0

リリース日: 2026-10-12

**ウォッチモード（`e2e run --watch` / `-w`）を追加しました。**

```bash
npx e2e run --watch
npx e2e run --watch tests/checkout.e2e.ts --headed
```

- テストファイル、隣のソース、設定が保存されるたびに再実行します。
- キー操作は Vitest と同じです。

| キー | 動作 |
|---|---|
| `a` / Enter | すべてのテスト |
| `r` | 今の絞り込みで再実行 |
| `f` | 前回失敗したテストだけ |
| `u` | スクリーンショットを更新して実行 |
| `p` / `t` | ファイル / タイトルで絞り込み |
| `q` | 終了 |

- CI（`CI` が設定されている環境）と `--reporter json` では使えません。

## 0.21.0

リリース日: 2026-10-14

- **`--max-duration <ms>` と `maxDuration`**: 実行全体の時間の上限です。超えると新しいテストを始めず、残りは `time-limit` でスキップし、終了コード 1 になります。
- **`--cache-dir <dir>` と `E2E_CACHE_DIR`**: 設定を変えずに、リプレイキャッシュの場所を指定できます。複数のチェックアウトや worktree で記録を共有するのに使えます。
- **`e2e init` のフラグ**: ウィザードの質問をフラグで答えられます。端末がない環境では `--yes` が必要です。

  ```bash
  npx e2e init --yes --gateway openrouter --skills .agents/skills --mcp .mcp.json --install
  ```

- **`app.command.inheritEnv`**: ホストの環境変数を名前か前方一致でアプリに渡します。

  ```ts
  command: { executable: 'npm', args: ['run', 'dev'], inheritEnv: ['DATABASE_URL', 'STRIPE_*'] }
  ```

- `textContent()`、`inputValue()` などの読み取りが、要素が出るまでアクションのタイムアウトまで待つようになりました（Playwright と同じ）。
- `openHost()` を `e2e/runner` に追加しました。他のテストランナーから e2e のエンジンを使うためのものです。
- `e2e feedback --type bug` は、再現手順（`--repro`）がないと送信しません。

## 0.21.1

リリース日: 2026-10-15

- `e2e/runner` から `run()` を公開しました。プログラムからテストを実行し、進捗を受け取り、レポートを得られます。
- `e2e --help | head -1` のように途中で読むのをやめるパイプで、EPIPE のスタックトレースが出なくなりました。
- `--max-duration` などで止まったテストに、どの上限で止まったかを表示します。

## 0.21.2

リリース日: 2026-10-16

- エージェントの `tap` などのツールが、修飾キー（`Shift`、`Control`、`Meta` など）を受け取れるようになりました。キャッシュにも記録されます。
- ワーカーが複数あると、前回時間がかかったファイルから先に実行します。遅いファイルが最後に残って全体が長引くのを防ぎます。
- キャッシュから再生した操作について、記録時のモデルを報告します。
- `e2e mcp` サーバーが公式の MCP Registry に載りました。
- `--shard` で、スキップしたテストが全シャードで重複して数えられる問題を直しました。

## 0.21.3

リリース日: 2026-10-23（2026-12-15 に 0.26.1 へ上げるまで、このリポジトリで固定していた版）

機能追加の多い版です。

### テストフィルタ（`--changed-since`）

変更の影響を受けないテストを、AI の判定で除外します。

```ts
// e2e.config.ts
import { decisionFilter } from '@e2e-dev/decision';
export default { filters: [decisionFilter({ model })], /* ... */ };
```

```bash
npx e2e list --changed-since origin/main   # 何が除外されるかを事前に確認
npx e2e run  --changed-since origin/main
```

- フラグを付けなければ全件実行します。
- 詳しくは [調査レポートの第6章](tester-army-e2e-research.md) にまとめています。

### CLI

- **`e2e upgrade`**（別名 `e2e update`）: `e2e` と `@e2e-dev/*` をまとめて上げます。`--dry-run` で計画だけ表示します。
- **`e2e init --example <name>`**: 公式のサンプルアプリ（`with-vite`、`with-next`、`with-expo` など）から新規プロジェクトを作ります。
- **`--action-timeout` / `--assertion-timeout`**: 1回の実行だけタイムアウトを短くできます。テストを書いている間、間違ったロケータを 30 秒ではなく 5 秒で失敗させるのに使います。
- 新しい版が npm にあると、コマンドの後に通知します（1日1回、CI では出ません）。`E2E_UPDATE_CHECK_DISABLED=1` で止められます。

### テスト API

- `e2e.config.js` / `e2e.config.mjs` も自動で見つけます。JavaScript だけのプロジェクトで `--config` が要りません。
- `locator.or(other)`: どちらかに一致するロケータです。
- `screen.tree()` / `screen.debug()`: エージェントが読んでいる画面の内容を、テキストで取得・表示します。
- `agent.act` の `onAction`: 各操作の後に呼ばれるフックです。操作ごとのスクリーンショットを撮れます。

### その他

- `e2e mcp` の各操作が、同じ操作をするテストの行（`Test line: await screen.getByRole("button", "Save").tap();`）を返すようになりました。
- Playwright 1.64.1 に更新しました。
- Claude Opus 5.5 / Sonnet 5.5 で、思考ブロックの署名エラーが出る問題を直しました。

## 0.22.0

リリース日: 2026-10-30

### 破壊的変更

**シークレットを入力した後も、モデルにスクリーンショットを送るようになりました。**

- 以前は、ログインなどでシークレットを入力すると、その後はモデルに画像を送りませんでした。そのため、ログイン後の `agent.assert(..., { vision: true })` などが使えませんでした。
- スクリーンショットでは、パスワード欄などの入力欄は引き続きマスクされます。テキスト中のシークレットの値も伏せられます。

### 主な追加

- **`e2e mcp` の `run_code`**: テスト本体と同じ書き方の文を、セッションの画面で実行します。

  ```ts
  await screen.getByLabel('Email').fill('ada@example.com')
  ```

- `e2e mcp` の `open_session` に `test` を渡すと、そのテストを実行してから、終わった画面のままセッションを渡します。失敗したテストの画面を直接調べられます。
- `drag_at` / `dragAt(from, to)`: キャンバス上の図形や地図のピンなど、座標でのドラッグです。
- `app.startRecording()` / `app.stopRecording()`: 画面の一部の区間だけを動画に撮ります。
- `agent.assert` と `agent.waitFor` が `params` を受け取ります（`agent.act` と同じ）。
- `locator.filter()` が `hasNot` と `hasNotText` を受け取ります。
- `e2e init` で Web とモバイルの両方を選べます（`--engine web,mobile`）。
- Web ターゲットの `app.permissions` で、クリップボードなどの権限を与えられます。

  ```ts
  app: { url, permissions: { 'clipboard-read': 'grant', 'clipboard-write': 'grant' } }
  ```

### 主な修正

- エージェントが同じアプリ内の URL に移動した記録は、オリジンを除いて保存します。ポートやホストが変わっても再生できます。
- テストの後片付けが失敗したら、実行全体を後片付けのエラーコード（通常 3）で終了します。以前は緑のまま終わることがありました。

## 0.23.0

リリース日: 2026-11-05

### 破壊的変更

- 値を持たない要素（見出し、ボタンなど）への `inputValue()` と、チェック状態を持たない要素への `isChecked()` は、`ACTION_FAILED` を投げます（Playwright と同じ）。以前は `""` と `false` を返していました。

### 主な追加

- **`e2e doctor`**: `e2e run` が動くかを、何も起動せずに確かめます。Node.js、設定、エンジン、モデルを調べます。`--check-model` で各モデルを1回呼びます。
- **`test.fail`**: 失敗が期待されるテストに付けます。失敗すると成功扱い、通ってしまうと `UNEXPECTED_PASS` で失敗します。既知の不具合が直ったことに気づけます。

  ```ts
  test.fail('既知の不具合: 合計が更新されない', async ({ screen }) => { /* ... */ });
  ```

- **`resize_viewport` ツール**: `agent.act` と `e2e explore` が、デスクトップ・タブレット・スマホの幅でレイアウトを確かめられます。
- **エンジンプロトコル**: 別プロセス、別マシン、別言語のエンジンを JSON-RPC で動かせます。
- `e2e explore` が、主な流れを確かめた後に、境界値や絞り込みの組み合わせなどを深く調べるようになりました。`--max-steps` は 100、`--timeout` は 2 時間まで指定できます。
- `e2e mcp` に `run_tests` ツールが増えました（0.24.0 で削除）。

### 主な修正・変更

- `app.baseUrl` が末尾の `/` を含まなくなりました。`${app.baseUrl}/api/users` が `//api/users` になりません。末尾の `/` を前提にしたコードは直す必要があります。
- 呼び出しの `timeout: 0` は「独自の期限なし」になりました（Playwright と同じ）。
- 失敗したテストの表示に、アプリが出したエラー（コンソールエラー、5xx など）を最初の3件まで載せます。
- ドキュメントのリンク先が https://e2e.com/docs になりました。

## 0.23.1

リリース日: 2026-11-13

- **`e2e explore --changed-since <ref>`**: ブランチの変更が影響しうる画面を探索します。ドキュメントやテストだけの変更なら、探索せずにスキップできます。
- **`e2e run --step`**: 最初の手順の後、各手順の前で止まり、キーを押すと進みます。`--headed` と組み合わせると、手順ごとの画面を目で追えます。
- **Bun 対応**: Bun 1.4.3 以上なら Node.js なしで動きます（`bunx --bun e2e run`）。
- **タブの扱い**: 操作で新しいタブが開くとエージェントに伝え、`switch_tab` と `close_tab` で切り替えられます。
- エージェントの `upload` が、e2e 同梱のサンプルファイル（`sample:photo.png` など）を使えます。
- `screen.doubleTapAt(point)` を追加しました。
- PNG の処理がネイティブ実装になり、`toHaveScreenshot` が 4〜12 倍速くなりました。
- 実行時間の記録（`timings.json`）を残し、次回は長いファイルから先に始めます。
- JUnit レポーターが、GitLab CI で失敗時のスクリーンショットを表示できる形式で出力します。
- 組織名の変更に合わせ、リポジトリのリンクが `e2e-inc/e2e` になりました。

## 0.24.0

リリース日: 2026-11-19

### 破壊的変更

**`test.extend()` のフィクスチャを、使うときだけ準備するようになりました**（Playwright / Vitest と同じ）。

- テスト本体やフックが引数で名前を挙げたフィクスチャだけが準備されます。どこからも使われないフィクスチャは動きません。
- 副作用のため（データ投入など）に使うフィクスチャには、`auto: true` が必要です。

  ```ts
  const test = base.extend({
    seed: [async ({}, use) => { await seedDatabase(); await use(); }, { auto: true }],
  });
  ```

- テスト本体、フック、フィクスチャ関数の第1引数は分割代入で書きます。`async (fixtures) => {}` や `async (_, use) => {}` は `COLLECTION_ERROR` になります。何も使わないときは `async ({}, use) => {}` と書きます。

**`e2e mcp` から `run_tests` ツールを削除しました。** テストの実行には `npx e2e run` を使います。

### 主な追加

- **ワーカースコープのフィクスチャ**: ワーカーごとに1回だけ準備します。`beforeAll` / `afterAll` からも使えます。

  ```ts
  const test = base.extend<{}, { database: Database }>({
    database: [async ({}, use) => { const db = await connect(); await use(db); await db.close(); }, { scope: 'worker' }],
  });
  ```

- 組み込みのフィクスチャを拡張できます。たとえば、モバイルでカメラの権限を毎回拒否しておく例です。

  ```ts
  base.extend({
    device: async ({ device }, use) => { await device.setPermission('camera', 'deny'); await use(device); },
  });
  ```

- **`@e2e-dev/core` パッケージ**: エンジン、ロケータ、エージェント、キャッシュの土台を分離しました。テストランナーなしで、普通のコードからブラウザやアプリを動かせます（`launch(web())`）。
- `test.each(rows)` / `test.for(rows)`: 行ごとにテストを作ります。
- `test.skipIf(condition)` / `test.runIf(condition)`。
- `expect(locator).toHaveRole(role)`。
- `expect(locator, message)`: 失敗メッセージの先頭に説明を付けます。
- `screen.pause()`: その行でテストを止め、Enter で再開します。CI では `PAUSE_UNAVAILABLE` で失敗します。
- `e2e init` が CI の設定ファイル（GitHub Actions / GitLab CI）を書けます（`--ci github-actions`）。
- `e2e report`: `@e2e-dev/html-reporter` の HTML レポートをブラウザで開きます。
- `dot` レポーターを追加しました。
- SuperGrok のサブスクリプション名が `spacexsi` になりました（`spacexai`、`grok` は別名として使えます）。
- Playwright 1.65.1 に更新しました。

### 主な修正

- `agent.waitFor` が、画面の変化を見たらすぐ判定するようになりました。条件が満たされてから最大 3 秒待つことがなくなりました。

## 0.25.0

リリース日: 2026-11-25

破壊的変更の多い版です。

### 破壊的変更

**`requires` オプションを廃止し、`platforms` に一本化しました。**

```ts
// 0.24 まで
test('...', { requires: ['browser'] }, async () => {});
// 0.25.0 以降
test('...', { platforms: ['web'] }, async () => {});
test('...', { platforms: ['ios', 'android'] }, async () => {}); // 旧 requires: ['device']
```

- `requires` が残っているテストは、収集時にエラーになります。

**組み込みの `request` フィクスチャ（HTTP 呼び出し）を追加しました。**

```ts
test('注文 API', async ({ request }) => {
  const res = await request.post('/api/orders', { json: { sku: 'A1' } });
  await expect(res).toBeOK();
});
```

- 自分で `request` という名前のフィクスチャを定義していたら、名前を変える必要があります。

**レポーターを作り直しました。**

- インタラクティブなレポーターがないとき、テストの出力は stdout ではなく stderr に出ます。stdout はレポーターの出力だけになります。
- オプションを渡すときは `e2e/reporters` の関数を使います（`junit({ outputFile })` など）。
- `plan` イベントは非推奨になり、`collected` に置き換わりました。

**その他の破壊的変更**

- `e2e mcp` の `run_code` が JavaScript を実行するようになりました（変数、ループ、`try` / `catch` など）。
- 他のフィクスチャを拡張したフィクスチャは、スコープと `auto` を元から引き継がなくなりました。
- `report.json` のスキップ理由に `fixme` と `todo` が増えました。

### 主な追加

- **ファイル内の並列実行**: 同じファイルのテストを別のワーカーで同時に動かせます。

  ```ts
  describe('一覧', { parallel: true }, () => { /* ... */ });
  // または設定で fullyParallel: true、CLI で --fully-parallel
  ```

- `test.fixme`、`test.todo`、`test.slow()`、`test.setTimeout()`、`test.describe.only`、`test.describe.fail`。
- マッチャー: `toBeEmpty()`、`toBeEditable()`、`toBeInViewport()`、`toBeOK()`、`expect(fn).toPass()`。
- `locator.screenshot()`、`locator.blur()`、`tap({ count: 3 })`。
- `screen.tapAt({ x: '50%', y: '50%' })`: 画面サイズに対する割合で座標を指定できます。
- `app.permissions: 'all'`: エンジンが与えられるすべての権限を与えます。
- `app.url` に `file:` URL を書けます。サーバーなしでローカルの HTML を開けます。
- `e2e run --device <name>`: 1回の実行だけ、別のシミュレータや端末で動かします。
- `ctrf` レポーターと `line` レポーターを追加しました。
- `defineConfig` が戻りました。設定の型推論を保ちます。
- `e2e init` が Next.js のアプリを検出し、すぐ動く設定を書きます。
- `e2e init` が `AGENTS.md` と `CLAUDE.md` に、スキルの場所を示す1行を追加します。

### 主な修正

- 再生時に、記録した要素がなくなっていて同名の別の要素だけが残っている場合、間違った要素を操作しなくなりました。エージェントに引き継ぐか、`--strict-cache` では `REPLAY_STALE` で失敗します。
- モデルプロバイダのエラーが API キーをそのまま返しても、ターミナルやレポートに出さないようにしました。
- キーが設定されていないとき、`MODEL_PROVIDER_FAILED: the model has no credential: AI_GATEWAY_API_KEY is not set` のように分かりやすく表示します。

## 0.26.0

リリース日: 2026-11-30

### 破壊的変更

**否定のマッチャーは、条件を満たした最初の読み取りで通るようになりました**（Playwright と同じ）。

- 以前は、否定の状態が 1 秒続いて初めて通っていました。そのぶん約 1 秒速くなります。
- その「1秒待つ」動きに頼っていたテストは、すぐ通ってしまいます。次の状態を確かめる書き方に変えます。

  ```ts
  // 変更前: スピナーが出続けていることを確かめるつもりの書き方（すぐ通ってしまう）
  await expect(spinner).not.toBeHidden();
  // 変更後: スピナーの後に出る内容を確かめる
  await expect(screen.getByText('読み込み完了')).toBeVisible();
  ```

**モバイルとデスクトップの `getByText` が、アクセシブルネームではなく表示されている文字で一致するようになりました。**

- 文字を表示していない要素（アイコンボタンなど）だけは、名前で一致します。
- 名前で探していた箇所は `getByLabel(name)` に置き換えます。
- Web と Electron のエンジンは、これまでと同じです。

### 主な追加

- **`services`**: メール API や OAuth プロバイダなど、テスト対象のアプリが依存するサービスを設定に書けます。アプリより先に起動し、テストからは `services` フィクスチャで使えます。
- **`test.step(title, fn)`**: 複数の操作を名前付きの1手順にまとめます。トレースや HTML レポートで入れ子に表示されます。

  ```ts
  await test.step('カートに商品を入れる', async () => {
    await screen.getByRole('button', '追加').tap();
    await expect(screen.getByText('1 点')).toBeVisible();
  });
  ```

- **`e2e merge-reports`**: シャードに分けた実行の結果を1つのレポートにまとめます。
- `screen.scrollTo(edge)` / `locator.scrollTo(edge)`: ページやリストの端（`'top'`、`'bottom'` など）までスクロールします。
- `e2e init --engine desktop`（macOS ネイティブアプリ）と `e2e init --engine electron` を追加しました。
- エージェントに `maxContextBytes` を追加しました（既定 16384 バイト）。
- `agent.waitFor`、`agent.extract`、`e2e explore` が、モデルの設定なしで Claude Code や Codex（`@e2e-dev/acp`）で動くようになりました。
- `e2e init` が MCP サーバーを、プロジェクトのパッケージマネージャーで登録します（pnpm なら `pnpm exec e2e mcp`）。

### 主な修正

- CI の既定（read-only キャッシュ）でキャッシュに当たらなかった手順が、画面が落ち着く前に始まる問題を直しました。
- `--retries "$RETRIES"` で変数が空のとき、黙って 0 扱いにせず使い方のエラー（終了コード 2）にします。
- 同梱スキルの大きさを約半分にしました。

## 0.26.1

リリース日: 2026-12-02

修正だけの版です。

- `waitFor` などでアプリを待っている間にテストがタイムアウトしたとき、`failed` ではなく `timed-out` と報告します。
- `test.extend()` で上書きしたフィクスチャを使うワーカーフィクスチャが、別のテストチェーンのインスタンスを使い回していた問題を直しました。
- SwiftUI のサンプル（`e2e init --example with-swiftui`）が、iOS と macOS の両方で動くようになりました。
- oxc を 0.161.0 に更新しました。

---

## 0.21.3 から 0.26.1 への更新（2026-12-15 実施）

`hotel-e2e` と `vite-e2e` を、`e2e upgrade 0.26.1` で 0.21.3 から 0.26.1 に上げました。

### 変えたもの

| ファイル | 変更 |
|---|---|
| `package.json`、`package-lock.json`（両プロジェクト） | `e2e` 0.21.3 → 0.26.1、`@e2e-dev/web` 0.15.3 → 0.17.2。`@e2e-dev/core` 0.26.1 と Playwright 1.65.1 が一緒に入る |
| `.gitignore`（両プロジェクト） | `.e2e/timings.json`（0.23.1 から書かれる）と `.e2e/ctrf.json`（0.25.0 の `ctrf` レポーター）を追加。0.26.1 の `e2e init` が追加する内容に合わせた |
| `hotel-e2e/tests/assert.e2e.ts` | 「パスワードを入力したセッションでは画像を送れない」というコメントを直した（0.22.0 で変わったため）。テストの中身は変えていない |

テストコードと設定ファイルは、直す必要がありませんでした。

### 影響しそうな変更と、このリポジトリでの該当箇所

更新の前に、テストコードを検索して確かめた結果です。

| 版 | 変更 | このリポジトリでの該当箇所 |
|---|---|---|
| 0.22.0 | シークレット入力後もスクリーンショットをモデルに送る | ログイン後の `agent.assert` など、エージェントのテスト全般。画像がモデルに送られる範囲が広がるため、社内ルールの確認が必要 |
| 0.23.0 | `app.baseUrl` の末尾の `/` がなくなる | 使用箇所なし |
| 0.23.0 | `inputValue()` / `isChecked()` が値のない要素で例外 | 使用箇所なし |
| 0.24.0 | フィクスチャがオンデマンドになる。第1引数は分割代入が必須 | `hotel-e2e/tests/fixtures.ts` の3つのフィクスチャ。いずれも `async ({ screen }, use)` と分割代入で書かれ、テストから名前で使われるため、影響なし |
| 0.25.0 | `requires` の廃止、`request` フィクスチャの追加 | 使用箇所なし |
| 0.25.0 | レポーターの出力先（stdout → stderr） | テスト出力を stdout から読むスクリプトはない |
| 0.26.0 | 否定マッチャーが即時に通る | `.not` を使ったアサーションはない |

### 確かめた結果

Linux のクラウド環境で、更新の前と後に同じテストを実行しました。

| 確認 | 0.21.3 | 0.26.1 |
|---|---|---|
| `hotel-e2e`: `e2e run` | 成功 8、失敗 4、スキップ 8 | 成功 8、失敗 4、スキップ 8 |
| `hotel-e2e`: 画像比較（Linux 用の基準画像を作った後） | - | 成功 4 |
| `vite-e2e`: `e2e run` | 成功 3、スキップ 1 | 成功 3、スキップ 1 |
| `hotel-e2e`: `e2e list --config e2e.bugbash.config.ts` | - | 読み込み成功 |
| `e2e doctor`（0.23.0 で追加） | - | 実行可能（ブラウザ未インストールの警告のみ） |
| TypeScript の型チェック（両プロジェクト） | - | エラーなし |

- 失敗の4件は、どちらの版でも `visual.e2e.ts` の画像比較です。基準画像が macOS 用（`*-darwin.png`）しかなく、Linux では「基準画像がない」として失敗します。一度 Linux 用を作ると4件とも通ったので、0.26.1 でも画像比較とマスクは動いています。作った Linux 用の画像はコミットしていません（下の注意を参照）。
- スキップの件数は、`ANTHROPIC_API_KEY` がない環境でのエージェントのテストです（`hotel-e2e` が8件、`vite-e2e` が1件）。**エージェントのテストは 0.26.1 では実行していません。** キーのある環境で一度実行し、リプレイキャッシュも記録し直すのが安全です。

### 注意

- 検証環境のブラウザは、Playwright 1.65.1 が固定する Chromium（revision 1255）ではなく、環境に最初から入っていた revision 1243 です。ブラウザのダウンロード元（`cdn.playwright.dev`）に接続できなかったためです。画像比較の基準画像は描画の差が出うるので、正式な Chromium で作ってください。
- 0.19.0 より前に記録したリプレイキャッシュはキーが変わっています。0.21.3 の記録は対象外ですが、エージェントのテストを動かすときは、一度 `read-write` で記録し直してから `--strict-cache` で確かめるのが安全です。
