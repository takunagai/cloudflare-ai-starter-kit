# Cloudflare Vitest pluginの更新と回避策の解除（1.12.1 → 1.13.1）

確認日: 2026-12-25。[Vitest 5への更新](vitest5-20261019.md#3-既知の不具合と回避策)で入れた`tests/setup.ts`の回避策を、修正版のpluginへ上げて外した。開発・テスト・build用の依存だけの更新で、アプリのコードは変えていない。

## 版の組

3つが同じminiflare 5.20261217.0（workerd 1.20261217.1）を使う組にそろえた。lockfileのminiflareとworkerdは1版ずつ。

| パッケージ | 旧版 → 新版 | 公開日（UTC） |
| --- | --- | --- |
| `@cloudflare/vitest-plugin` | 1.12.1 → 1.13.1 | 2026-12-21 |
| wrangler | 4.175.0 → 4.176.1 | 2026-12-21 |
| `@cloudflare/vite-plugin` | 1.72.3 → 1.72.4 | 2026-12-23 |

- 選び方: `@cloudflare/vite-plugin` 1.72.4は1.x系の最新で、miniflare 5.20261217.0を固定し、peerに`wrangler ^4.176.1`を求める。同じminiflareを使うwranglerは4.176.1、Vitest pluginは1.13.1だけなので、組は1つに決まる。
- 最新にしなかったもの: wrangler 4.176.2・4.177.0とVitest plugin 1.13.2はminiflare 5.20261217.1を使い、1.x系のVite pluginとそろわない。`@cloudflare/vite-plugin` 2.x系はメジャー更新なので対象外。
- 前日の[依存監査対応](dependency-audit-20261224.md#最新版にしなかった理由)で公開直後のため見送った1.72.4は、待機期間を過ぎた。`pnpm-workspace.yaml`への自動の書き足しはなく、overrideと`minimumReleaseAgeExclude`は増やしていない。

## 不具合の原因と修正

[PR #17562](https://github.com/cloudflare/workers-sdk/pull/17562)（2026-12-18にマージ、[issue #16331](https://github.com/cloudflare/workers-sdk/issues/16331)をclose）の説明による。

- 原因: Vitest 5のpoolは、テストファイルの依存モジュール全部のコードを1つのWebSocketメッセージで送る。setup fileが`cloudflare:test`をimportすると、Workerの`main`全体がこれに含まれる。workerdの上限（32 MiB）を超えると接続が閉じ、次のテストファイルの前にworkerdが終了していた。
- 修正: 1回に送るコードを16 MiBまでにし、残りはモジュールごとに取得する。
- このリポジトリの対応: `tests/setup.ts`の自前のmigration適用処理をやめ、`cloudflare:test`の`applyD1Migrations`を呼ぶ形へ戻した。`env`は`cloudflare:workers`から取る。

## 変更履歴の確認

workers-sdkの各版のタグにあるCHANGELOGを読んだ。major節と破壊的変更の記載はない。engines（wranglerとminiflareのNode 22.19.0以上）、Vitest pluginのpeer（`vitest ^4.1.0 || ^5.0.0`）、ライセンス（MIT、wranglerはMIT OR Apache-2.0）も変わっていない。

| 対象 | このリポジトリに関わる変更 |
| --- | --- |
| wrangler 4.176.0・4.176.1 | `compatibility_date`を省略したときの既定が2026-12-17になった。`wrangler.jsonc`で明示しているので影響しない。ほかはContainersの保存先と`wrangler dev`のログ表示 |
| `@cloudflare/vite-plugin` 1.72.4 | Workerが関数をexportしていると`vite dev`が起動時にMiniflareを再起動する不具合と、`?raw`・`?url`でimportしたファイルの変更でdev serverが再起動する動作の修正 |
| `@cloudflare/vitest-plugin` 1.13.0・1.13.1 | 上の不具合の修正。ほかはContainersの設定 |
| miniflare 5.20261216.0・5.20261217.0 | ローカルの外向き`fetch`が、Workerで復号できる圧縮形式だけを相手に求めるようになった。`dispatchFetch`は、復号できない応答や本文の無い応答の`Content-Encoding`を残すようになった |

`compatibility_date`と`@cloudflare/workers-types`（5.20261103.1）は変更していない。

## 検証（ローカル、2026-12-25）

| 段階 | 検証 | 結果 |
| --- | --- | --- |
| 版だけ更新（回避策あり） | `pnpm check` | 成功（49ファイル923件、build fixture 8件） |
| 回避策を解除 | `pnpm exec vitest run`（設定の並列数4） | 成功（49ファイル923件） |
| 回避策を解除 | `pnpm exec vitest run --maxWorkers=1` | 2回とも成功（49ファイル923件） |
| 最終 | `pnpm install --frozen-lockfile`、`pnpm audit`、`pnpm check` | 成功（audit 0件） |
| 最終 | build済みpreviewの`pnpm smoke`、`pnpm dev`を起動しての`pnpm smoke 3000` | 成功 |

`Worker exited unexpectedly`は一度も出なかった。新しい種類の警告もない。ローカルD1に未適用のmigrationはなく、migrationは実行していない。実クラウドへは配備していない。

## 検証（GitHub）

2026-12-25にPR #14のCI（49ファイル923件、HTTP smoke、`pnpm audit`）と、マージ後のmainのCIが成功した。Dependabotの未解決アラートは0件。
