# 失敗時の診断と次の確認

既存の実装・合成試験を参照した運用設計。新しい実接続や再試行を許可するものではない。

## 最初にすること

担当エージェントが、失敗した工程、確認済みの状態、未確認の状態を分ける。本人への案内は「何が起きたか」「いま何をするか」「その結果で次に何を進めるか」の順にする。

1. 受付、上流実行、結果回収、保存、表示、課金/削除のどこまで確認できたかを、既存の台帳/固定分類で確認する。本人が見た画面だけで上流処理や未課金を断定しない。
2. 下表から原因候補を区別できるローカル確認を選ぶ。既にある分類を先に使い、同じ検査や同期・送信を理由なく繰り返さない。
3. 必要な証拠が残っていなければ原因未確定とする。次回用の診断を合成データで検証してから実行案を作る。新しい実送信は別の許可が必要。

## 画像の回収拒否

[image-driver.ts](../src/server/media/image-driver.ts)は回収結果を受け入れないとき、下表の固定分類を返す（型`MediaInvalidReason`は[service.ts](../src/server/media/service.ts)で定義）。対応する試験は[回収試験](../tests/media-image-driver.test.ts)。分類を利用者へ返していたのは工程Eの専用経路`/api/media-probe`だけで、2026-10-19にその経路を撤去した。通常の`/api/media`はジョブを`invalid`で終端させるだけで、分類をどこにも保存せず返さない。分類を通常経路で使う場合は、所有者だけに返す形で別途設計する。

| 固定分類 | 分かること | 次に担当エージェントが確認すること |
| --- | --- | --- |
| `result_shape` | 結果の構造が受入schemaに合わない | 固定endpointのschemaとnullable/任意項目の差。ダミーの応答で再現する |
| `result_count` | 画像数が要求と合わない | 要求枚数と応答配列の契約。再生成で埋め合わせない |
| `url_policy` | 取得先が許可条件に合わない | 公開仕様の配信元とURL検証条件。実URLを記録せず、ダミーURLで境界を検証する |
| `duplicate_url` | 同じ取得先が複数含まれる | 配列の重複をダミーで再現し、上流仕様との対応を確認する |
| `image_bytes` | 実画像が受入条件に合わない | 形式・実寸法・透過・容量の判定を合成画像で確認する。特定の条件が原因だったとは断定しない |

## 短期token・自然期限の観測（工程E、撤去済み）

工程Eの専用経路は、観測の失敗を固定分類（所有者取得不能、期限後も取得可、通信・DB等の観測失敗など8種）で保存していた。2026-10-19に専用経路と診断コードを撤去し、新しい観測は行われない。撤去前の実装はコミット`a719d99`の`src/server/media/probe-diagnostics.ts`、保存制約は[0014](../migrations/0014_media_probe_observation_reason.sql)にあり、tableは[0016](../migrations/0016_drop_media_probe.sql)で外した。工程EのWorker・D1も同日に削除済みで、過去runの個別HTTP状態は残っていないため、過去の原因は復元できない。分類の一覧と当時の判断は[工程Eの記録](archive/工程E-制御実装と隔離検証.md)を参照する。

## 既知の非致命的な警告

install・build・テストの出力に次の警告が出ても、失敗の原因とは限らない。出たときは、失敗したassertionやエラーと分けて扱う。警告を一律に抑制しない。

- TanStack route生成（`tsr generate`）で、依存内の循環参照に関する`replaceRouteChunk`警告が出る。生成・型検査・build・ブラウザ動作は成功する。依存更新時に再確認する。
- 環境別buildのprerender時に、展開済み設定に`staging`/`production`の節がない旨の警告が出る。Worker名が意図した環境のものか、dry-runが成功するかで確認する。生成設定を手編集して警告を隠さない。
- 一部のSDK配布物でsourcemapの元ファイルが同梱されていない旨の警告が出る（OpenRouterなど）。テストの失敗ではない。
- `pnpm install`で`deprecated workers-ai-provider@4.0.0`と、下位依存`@esbuild-kit/core-utils`・`@esbuild-kit/esm-loader`のdeprecated警告が出る。前者は配布元がパッケージ全体を非推奨にしたもので、動作とauditには影響しない。移行は[現在地](current-state.md#次に進めること)の残件。後者はBetter Authの任意peerとして解決されるDrizzle CLIの下位依存で、アプリは使わない（[pnpmのoverrides](operations.md#pnpmのoverrides)）。wrangler 4.175.0からは、wranglerが使う`cloudflare` SDKの下位依存`node-domexception`のdeprecated警告も出る。開発時だけの依存で、本番Workerには入らない。
- wranglerの実行時（`pnpm typecheck`・`pnpm db:migrate:local`など）に、Cloudflareの新しいCLI（`cf`）を案内する警告`USE cf, THE CLOUDFLARE CLI`が出る。案内だけで、コマンドの成否には関係しない。`cf`は導入していない。
- Workflowsの失敗系テストでは、ローカルruntimeが`WorkflowTimeoutError`、固定のtest failure、`SUMMARY_WORKFLOW_FAILED`のstackを出す。期待どおりの失敗経路で、実入力や秘密は使わない。

## 次に診断を実装するときの条件

- 固定された工程名、理由、状態、回数など、問題を区別する最小項目だけを使う。本文、token、Cookie、鍵、実URL/ID、丸ごとのエラーをログへ残さない。
- 最初に記録項目と判定の対応を決める。同じ事象を何度見ても原因候補が減らない分類では、診断完了としない。
- 利用者向けの「次にすること」と内部の固定分類を分ける。再送の可否は受付/消費/冪等性の証拠で決め、表示だけで新しい要求を送らせない。
- 正常系に加え、結果は返ったが不適合、上流受付後の切断、保存失敗、診断自体の失敗、所有者外の参照拒否を検証する。新しい分類が秘密を返さないことも確認する。
- 原因を調べるための枠復活、受入条件の緩和、無条件再試行は追加しない。

この設計は共通スターターが対象。派生した資料検索チャットの検索品質・初回失敗や配備helperの修正は、複製先自身の未解決事項として扱い、本書の整備で解決済みにしない。
