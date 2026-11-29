# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング とは'})
aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets'})

- 気づき・疑問：STEP 4 では、1つの質問に対して AWS のドキュメント検索ツールが2回呼ばれた。日本語では S3 バージョニングの概要を、英語では S3 バケットでの使い方を検索していた。エージェントがどのように検索語を選び、何回検索するかを決めているのか気になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：CodexでのMCPサーバーの設定について調査した
- 結果：

| 調べたこと | 演習 | Codex |
|---|---|---|
| 設定を書く場所 | `app/mcp_servers.json` の `mcpServers` | `config.toml` の `[mcp_servers.サーバー名]` |
| コマンドで起動 | `fetch` に `"command": "uvx"` と `"args"` を指定 | `[mcp_servers.fetch]` に `command = "uvx"` と `args` を指定 |
| URL で接続 | `aws` の `"url"` に AWS の MCP サーバーの URL を指定 | `[mcp_servers.aws]` に同じ URL を `url = "..."` で指定 |
| 有効になる範囲 | このファイルを読む演習エージェント | `~/.codex/config.toml` はユーザー共通。プロジェクト内の `.codex/config.toml` は信頼済みのそのプロジェクトに適用 |

- 気づき・疑問：
演習と Codex では設定ファイルの形式や適用範囲が異なるが、コマンドで起動する方法と URL で接続する方法は共通していた。
調査日：2026年11月30日
公式URL：https://learn.chatgpt.com/ja-JP/docs/extend/mcp