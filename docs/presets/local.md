# ローカルで試す

外部アカウントや実Secretを用意せず、架空登録、固定応答、D1の履歴を確認する入口です。この文書の手順は導入者がローカルで行うもので、実設定の変更や実接続は含みません。

## 選択した用途・環境・認証・AI・拡張

| 項目 | この入口の選択 |
| --- | --- |
| 用途・環境 | ローカル試作、`APP_ENV=local`。実リクエストもloopbackに限定 |
| 認証 | `AUTH_MODE=better-auth`。架空アカウントとローカル専用ダミーを使用。確認メールは送らない |
| origin | devは`http://127.0.0.1:3000`、previewは既存の4173許可を使用 |
| チャット | `LOCAL_DEMO="true"`、`AI_MODE=local-demo`、`AI_ALLOWED_MODELS`は省略。`local/demo`の固定応答だけ |
| Jev | 標準コードは搭載済み、`JEV_MODE=off`。`JEV_MODEL`と`TYPESAFE_API_KEY`は不要 |
| 任意拡張 | RAG、agent、Workflows、画像、メディア、決済の6種ともOFF。未使用binding・アカウントを要求しない |
| D1 | 公開設定の`DB`をローカルで使用。対象SQLは現行の全migration（0001〜0012・0014〜0016。0013は管理外の欠番）。実DBや旧検証台帳を持ち込まない |

設定例は[local.jsonc](../../examples/presets/local.jsonc)、設定の正本は[公開プリセットとbuild境界](../公開プリセットとbuild境界.md)です。local例はtop-levelへ適用するJSONC断片で、単独deploy用ではありません。既存の公開`wrangler.jsonc`でも同じローカル開始が可能なので、起動のために断片をコピー・上書きする必要はありません。公開wranglerは従来のAI_MODE省略→local-demo互換を保持し、local例では明示しています。

## 未設定項目

実AI、Jev remote、Google、実メール、Access、クラウドDB、公開経路は未設定です。この確認には追加しません。`.env`・`.dev.vars`の作成やCloudflareログインも不要です。環境一覧や秘密ファイルの本文を取得せず、実Secretをチャットへ貼りません。

`JEV_MODE=off`では判断POSTは未接続の404で、合成結果へ自動代替しません。Jevの画面・利用例は[Jevの標準利用例](../Jev標準利用例.md)にあります。AI設定が不適合でも、認証と所有者の履歴閲覧・削除・logout、本人のJev要求metadata回復は既存の認可を維持します。metadata GETは要求台帳を更新せず、結果を再表示しません。

## 次の操作

以下は導入者がローカル確認を行うときの順序です。このセッションでの実行許可や、実設定を持つ作業端末での起動指示にはしません。別プロジェクトへのコピー・名称変更・空DB検証は[別プロジェクトとして使う手順](../../README.md#別プロジェクトとして使う)を参照します。

1. `.node-version`と`package.json`に合わせてNode.js 26.10.0 / pnpm 12.10.0を用意します。グローバル環境は自動変更しません。

   ```sh
   node --version
   pnpm --version
   ```

2. 固定依存をインストールします。lockfileやoverrideを更新しません。

   ```sh
   pnpm install --frozen-lockfile
   ```

3. このプロジェクト自身のdev/previewを停止した状態で、ローカルD1へ未適用SQLを適用します。`--remote`は使用せず、適用済みSQL・旧台帳は変更しません。

   ```sh
   pnpm db:migrate:local
   ```

4. 環境選択を省略したローカル作業端末で起動します。`CLOUDFLARE_ENV`を空文字や`local`にして代用するとbuild境界で拒否されます。別環境が解決される場合は停止し、[mode対応](../公開プリセットとbuild境界.md#buildの選択と拒否)を確認します。環境dumpで診断しません。

   ```sh
   pnpm dev
   ```

5. [ローカルアプリ](http://127.0.0.1:3000/app)で、架空の`tester@example.invalid`と他用途に使わないテスト用パスワード（12〜128文字）を使って登録します。「動作確認用の固定応答（AI未使用）」を選び、送信、再読み込み、会話選択による復元、会話削除、logoutを確認します。固定応答を実AIの結果として扱いません。
6. HTTP確認が必要なら、別ターミナルで`pnpm smoke 3000`を実行します。HTTP smokeは画面のhydrationやクリックを保証しません。終了は起動ターミナルのCtrl+C。ポート競合時は既存の別作業プロセスを停止しません。

build済み成果物の確認が必要なら、同じlocal対象で`pnpm check`→`pnpm preview`、別ターミナルで`pnpm smoke`の順です。previewはflatten済みのbuild成果物を使い、preview時の環境指定で別環境へ切り替わりません。Viteの`production` mode名だけでは`APP_ENV=production`になりません。

ローカルDBには架空アカウント・利用台帳が残ります。smokeの会話削除を全データ削除と扱わず、既存DBを無断で消しません。通常テストの一時DBとは区別します。

## ローカル・fake・実接続の確認範囲

| 範囲 | 証拠と限界 |
| --- | --- |
| ローカルアプリ | `pnpm check`とdev/preview HTTP smokeで固定応答・履歴・logoutを確認できる |
| workerd/D1・fake | `pnpm test`は認証・SQL・所有権を実workerd/D1で、外部メール/JWKS/モデル境界をfakeで確認する。Jevの判断品質を示さない |
| 合成build | `pnpm test:build`は公開5例のbuild/flatten/キーなしHTTP起動と拒否を確認する。実アプリの別名複製とは異なる |
| 画面・複製 | 別名・空DBへの複製検証は版ごとに行う（直近の記録は[M-5](../M5-メディア統合と隔離複製検証.md)）。過去の版の成功を現在の版へ流用しない |
| 実接続 | この入口の固定応答は外部推論・実メールを呼ばない。LM Studioの実プロセスや新しいprovider/Jevの実疎通も未検証 |

過去のCIや旧版の複製成功を、未commitの最新差分へ流用しません。

## 次の用途へ進む前に

[個人・社内向け](internal.md)または[公開サービス向け](public.md)を選び、準備項目を読むところで止まれます。LM Studioを選ぶ場合も[明示選択の手順](../providers.md#lm-studio)を別に確認し、現在のdemo設定から自動接続しません。

実接続前は[実接続前の停止条件](../operations.md#実接続前の停止条件)を確定し、対象と費用・終了操作の別承認が必要です。回数枠は硬い請求額上限ではなく、abortは上流停止や未課金の証拠ではありません。メディアの保持・容量の採用条件は[M-0差分設計](../fal-メディア-M0差分設計.md#b-2時点の採用確認と検証待ち)にあります。実装とローカル/fakeの検証は[M-5](../M5-メディア統合と隔離複製検証.md)までで、falの保存/ACL/保持・権限・費用の確認ではありません。

[READMEの3入口へ戻る](../../README.md#用途を選んで始める)
