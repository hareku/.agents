---
name: playwright
description: Operate Windows Chrome from WSL2 via Playwright MCP only when the user requests a live browser or the task requires its rendered UI, interactions, or existing session. Use search, HTTP, APIs, or local tools when sufficient, and project tooling for Playwright tests.
---

# Playwright

実ブラウザーでの作業を指定されたとき、または実際の描画結果、クリック後の挙動、ログイン済みのタブでしか読めない内容などが依頼の達成に必要なときだけ使う。
通常の調査や URL の内容確認は、Web 検索、HTTP、API、CLI、手元のファイルで足りればそこで完了する。
プロジェクトの Playwright テストの作成・実行には、そのプロジェクトのテスト環境を使う。

WSL2 から Windows 側の Google Chrome を操作する。設定済みの `playwright` MCP を優先し、
ネイティブツールが利用できないセッションでは同梱ランチャーの gateway モードを使う。

## 接続するブラウザー

- Windows Chrome の既存プロファイルと、インストール済みの Playwright Extension を使う。
  Linux Chrome / Chromium、隔離プロファイル、Chrome DevTools MCP、`--autoConnect` には切り替えない。
- 既定のプロファイルは `Default`。別のプロファイルを指定する依頼では、対応する拡張と
  トークンを確認し、`--profile-dir-name` と `--token-file` を合わせて指定する。
- ログインや MFA が必要な場合は、Windows Chrome での操作をユーザーに依頼する。
  既存トークンで接続できる場合、接続許可の確認を繰り返さない。
- 接続できない場合は Windows Chrome の起動状態、拡張、MCP 設定、次のファイルの存在を確認する。
  未導入の構成要素を報告し、別ブラウザーへの切り替えや再インストールは行わない。

| 用途 | Windows 側の既定パス |
| --- | --- |
| MCP 本体 | `%LOCALAPPDATA%\PlaywrightMCP\node_modules\@playwright\mcp\cli.js` |
| 接続トークン | `%LOCALAPPDATA%\PlaywrightMCP\extension-token.txt` |

トークンは Windows プロセス内だけで読み取り、MCP 子プロセスの環境変数
`PLAYWRIGHT_MCP_EXTENSION_TOKEN` に渡す。値を表示したり、WSL 側で読み取ったり、引数・チャット・
Git に保存したりしない。認証情報や Cookie はブラウザー内に保持する。
ランチャーは子プロセスの stderr を抑制し、プロトコル出力中のトークンを伏せる。

## ブラウザーの操作

使用前にツールのスキーマを確認する。作業開始時に `browser_tabs` の `list` でこの接続のタブを確認し、対象タブを選択する。
トークン接続時に拡張が開いた `about:blank` は、新しいページを開くときの作業用タブとして使う。
接続ごとにタブのグループが異なるため、対象の既存タブが見えない場合は同じプロファイルの作業用タブで開く。
タブ番号はこの接続の最新のタブ一覧から、ページ内の操作対象は最新の snapshot から取得する。

ダウンロードは Chrome の通常の保存先に届くことがある。MCP がダウンロードエラーを返した場合も、
実ファイルの到着と完了を確認する。ツールのエラーだけを理由に、同じダウンロードを再度クリックしない。

## 作業後の片付け

作業を終えるときは、中断やエラーで終える場合も、完了報告や切断の前に今回の作業で開いたタブをすべて閉じる。
接続時に拡張が開いた `about:blank` や、操作で開いたポップアップも対象にする。
ユーザーが開いていたタブと、開いたままにするよう指定されたタブは残す。

`browser_tabs` の `close` に対象の `index` を指定する。閉じるたびに番号が変わり得るため、次の対象はその応答の一覧から選ぶ。
最後のタブも閉じられる。タブがゼロの状態で `list` や `browser_snapshot` を呼ぶと新しい空タブが開くため、最後の `close` の応答で片付けを終える。

## gateway モード

ネイティブの `playwright` MCP ツールが利用できない場合だけ、次のコマンドを対話型の exec セッションで起動する。

```bash
node "$HOME/.agents/skills/playwright/scripts/windows-playwright-mcp.mjs" --gateway
```

stdin を開いたまま `{"ready":true}` を待つ。これは MCP 初期化の完了であり、Chrome との接続は
`browser_tabs` で確認する。JSON を1行ずつ送り、各応答を待ってから次の操作を送る。

```json
{"method":"tools/list"}
{"name":"browser_tabs","arguments":{"action":"list"}}
{"name":"browser_snapshot","arguments":{}}
```

作業用タブを片付けてから `exit` を送る。EOF や割り込みでも MCP を切断し、Chrome 自体は開いたままにする。

## 出力先とオプション

snapshot やログの既定出力先は `${XDG_CACHE_HOME:-~/.cache}/playwright-mcp/run-*`。
起動ごとに別ディレクトリを作り、終了後も確認用に保持する。作業中のリポジトリには出力しない。
保存先を指定する場合は `--output-dir=<Windows 絶対パス>` を使う。

`--windows-node` は WSL 上の実行ファイルパス、`--mcp-entry` と `--token-file` は Windows パスを受け取る。
詳細は同梱ランチャーの `--help` と、必要に応じて
[公式拡張の手順](https://github.com/microsoft/playwright/blob/main/packages/extension/README.md)を参照する。

ランチャー変更時は、次の既存テストと実接続・再接続・正常終了を確認する。

```bash
node --test "$HOME/.agents/skills/playwright/scripts/windows-playwright-mcp.test.mjs"
```
