# 2026-12-24の依存監査対応（vite・better-auth・pnpm・ws・semver）

確認日: 2026-12-24。`pnpm audit`が6件（critical 2、high 2、moderate 2）を検出し、Dependabotの更新PR 2件はどちらもCIの`pnpm audit`で失敗していた。原因は新しく公開された勧告で、アプリのコード変更ではない。1件ずつの更新では残りの勧告でauditが落ちるため、1本のブランチでまとめて解消した。

## 検出と対応

| パッケージ | 旧版 → 新版 | 勧告 | 経路 | 解決方法 |
| --- | --- | --- | --- | --- |
| vite | 8.3.4 → 8.3.7 | [GHSA-p4f5-76q4-ffq7](https://github.com/advisories/GHSA-p4f5-76q4-ffq7)（critical） | 直接依存（dev） | 修正版の最小の版へ更新 |
| pnpm | 12.6.0 → 12.10.0 | [GHSA-jg5c-8mvg-5wph](https://github.com/advisories/GHSA-jg5c-8mvg-5wph)（critical） | `packageManager`と`engines.pnpm`の固定。lockfileにも記録される | 修正版の最小の版へ更新 |
| better-auth | 1.7.10 → 1.7.16 | [GHSA-q747-mqgr-4gh7](https://github.com/advisories/GHSA-q747-mqgr-4gh7)（high） | 直接依存（本番） | 修正版の最小の版へ更新 |
| ws | 8.21.0・8.22.0 → 8.23.1 | [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)（high） | miniflare（wrangler・Cloudflare Vite/Vitest plugin経由）と`@cloudflare/vite-plugin` | どちらもwsを固定版で指定するため、範囲内の再解決では届かない。親パッケージを更新した（下の表） |
| semver | 6.3.1 → 6.3.2、7.8.5 → 7.8.6 | [GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6)（moderate 2件） | `@babel/core`（TanStack Startのbuild）とsharp | 宣言範囲の中でlockfileを再解決した（`pnpm update semver --depth 99`） |

wsのために更新した親パッケージ。3つとも同じminiflare 5.20261210.1（ws 8.23.1を固定）を使う版にそろえた。

| パッケージ | 旧版 → 新版 |
| --- | --- |
| wrangler | 4.157.0 → 4.175.0 |
| `@cloudflare/vite-plugin` | 1.67.0 → 1.72.3 |
| `@cloudflare/vitest-plugin` | 1.5.1 → 1.12.1 |

overridesは増やしていない。wsだけをoverrideで固定する方法もあったが、2026-11-04と同じく親パッケージの更新を選んだ（2026-12-24本人決定）。

### 最新版にしなかった理由

確認時点の最新は wrangler 4.177.0、`@cloudflare/vite-plugin` 1.72.4（1.x系）、`@cloudflare/vitest-plugin` 1.13.2。1.72.4は公開から1日未満で、pnpmの公開直後の版を避ける検査に当たり、installが`pnpm-workspace.yaml`へ`minimumReleaseAgeExclude`を自動で書き足した。例外を置かない方針（[pnpmのoverrides](../docs/operations.md#pnpmのoverrides)）に合わせ、書き足された行を戻し、公開から6日以上たった1つ手前の組にした。`@cloudflare/vite-plugin` 2.x系はメジャー更新なので今回の対象外。

## 勧告が成立する条件と、このリポジトリの該当

| 勧告 | 成立する条件 | 該当 |
| --- | --- | --- |
| vite | 開発サーバーを`--host`・`server.host`でネットワークへ公開している | 該当しない。`dev`・`preview`・`dev:extensions`は`127.0.0.1`固定 |
| pnpm | `enable-global-virtual-store`を有効にし（既定は無効）、攻撃者のtarball・git依存を含む解決つきinstallを行う | リポジトリの設定では無効のまま。利用者の個人設定は確認していない |
| better-auth | phone number pluginを使っている | 該当しない。`src`に電話番号認証の記述はない |
| ws | 受信側がping floodを受ける | wsは開発・テスト・preview用の実行環境だけに入る |
| semver | 信頼できないrange文字列を解析する | build時の道具だけに入る |

該当しない勧告も、auditを無視せず修正版へ更新した。

## 本番で読み込まれる経路

- better-auth 1.7.16: 本番Workerに入る。更新で変わる挙動は下の「変更履歴の確認」。
- vite・rolldown・wrangler・miniflare・workerd・ws・semver・pnpm: 開発・テスト・build・previewの道具で、本番Workerには入らない。
- 今回は依存経路（`pnpm why`）で判定した。2026-11-04に使ったserver source mapは、下の変更で既定では出力されなくなった。

## 変更履歴の確認

| 対象 | 確認先 | 結論 |
| --- | --- | --- |
| vite 8.3.5〜8.3.7 | [CHANGELOG](https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md) | 破壊的変更の記載なし。8.3.6でSSR buildの入力と`build.sourcemap`の扱いに修正が入った。buildとsmokeで確認した。enginesは不変 |
| better-auth 1.7.11〜1.7.16 | [Releases](https://github.com/better-auth/better-auth/releases) | schema変更の指示なし。1.7.11でDB保存のレート制限の`X-Retry-After`が過大になる不具合を修正。1.7.16で、メール確認・メール変更のリンクが発行先と別のアカウントで通る不具合を修正。peerは不変 |
| pnpm 12.7.0〜12.10.0 | [Releases](https://github.com/pnpm/pnpm/releases) | lockfileの形式は`9.0`のまま。`strictPeerDependencies`・`allowBuilds`・`overrides`の改名や廃止はない。12.8.0から、snapshotの無い依存参照があるlockfileでinstall・auditが失敗する。12.10.0でmetadata cacheの場所が変わり、初回だけ再取得する |
| wrangler 4.158.0〜4.175.0 | [CHANGELOG](https://github.com/cloudflare/workers-sdk/blob/main/packages/wrangler/CHANGELOG.md) | 4.171.0で、Workerのsource mapは`observability`が有効なときだけ既定で出力・uploadするようになった。4.173.0でNodeの下限が22.19.0になった（26.10.0で満たす）。4.172.0で`@cloudflare/workers-types`のpeerが外れ、wranglerが自前の版を持つ |
| `@cloudflare/vite-plugin` 1.68.0〜1.72.3 | workers-sdkの`@cloudflare/vite-plugin@1.72.3`タグのCHANGELOG | 1.71.0で上と同じsource mapの変更。1.72.3で`optimizeDeps.exclude`の`require()`を`import`へ変換するようになった。`pnpm dev`の起動とsmokeで確認した。peerは`wrangler ^4.175.0` |
| `@cloudflare/vitest-plugin` 1.5.2〜1.12.1 | workers-sdkの`packages/vitest-plugin/CHANGELOG.md` | `tests/setup.ts`の回避策を壊す変更の記載なし。1.9.1からmigrationsディレクトリが無いと例外を投げる（実在するので該当しない）。peerは`vitest ^4.1.0 \|\| ^5.0.0`のまま |
| miniflare 5.20261210.1 | workers-sdkの`packages/miniflare/CHANGELOG.md` | major節なし。betaでない版になった。同梱workerdは1.20261210.1。undiciは8.13.1（miniflareの中だけ） |
| semver 6.3.2・7.8.6、ws 8.23.0・8.23.1 | 各リポジトリのReleases | 破壊的変更の記載なし |

ライセンスは変わっていない（MIT、wranglerはMIT OR Apache-2.0、semverはISC）。`compatibility_date`と`@cloudflare/workers-types`（5.20261103.1）は変更していない。

### 更新で変わった挙動

- `pnpm build`の成果物（`dist/`）に、Workerのsource mapが出なくなった。`wrangler.jsonc`の`observability.enabled`が`false`のため。source mapに依存するscript・テストはない。必要になったら`build.sourcemap`か`upload_source_maps`で明示する。
- wranglerの実行時に、Cloudflareの新しいCLI（`cf`）を案内する警告が出る。失敗ではない（[既知の警告](../docs/diagnostics.md#既知の非致命的な警告)）。
- wrangler 4.175.0は`cloudflare` SDK 5.2.0を依存に持つ。その下位依存として`node-fetch`・`form-data`・`node-domexception`（deprecated表示）などがlockfileに加わった。開発時だけで、本番Workerには入らない。
- vite 8.3.7の依存として、rolldownが1.2.19、postcssが8.5.35になった。

## workers-sdk#16331（Vitest pluginの不具合）

[cloudflare/workers-sdk#16331](https://github.com/cloudflare/workers-sdk/issues/16331)は2026-12-18にCLOSEDになった。閉じたのは[PR #17562](https://github.com/cloudflare/workers-sdk/pull/17562)で、CHANGELOGでは`@cloudflare/vitest-plugin` 1.13.1に入っている。今回の1.12.1には入っていないため、`tests/setup.ts`の回避策は残した。回避策を外すのは、1.13.1以上へ上げる別の作業で行う。

## 検証（ローカル）

`pnpm install`（pnpm 12.10.0、lockfile更新）、`pnpm audit`（検出なし）、`pnpm check`（lint・typecheck・test 49ファイル923件＋build fixture 8件・build）、build済みpreviewの`pnpm smoke`、`pnpm dev`を起動しての`pnpm smoke 3000`がすべて成功した。ローカルD1に未適用のmigrationはなく、migrationは実行していない。実クラウドへは配備していない。

## 検証（GitHub）

2026-12-24にPR #12のCIと、マージ後のmainのCI（どちらも`pnpm audit`を含む）が成功した。Dependabotの未解決アラートは5件から0件になった。個別更新のPR #10・#11は不要になったため閉じた。
