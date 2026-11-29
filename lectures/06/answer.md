# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

実行環境はGoogle Colab（CPUセッション、`colab`）。モデルは `gemini-3.5-flash-lite`。fetchサーバーは `uvx` でColabのVMの中に取得して動かした。

- STEP 1 のツールの名前：`glossary_search_glossary`（`app.mcp_agent --list-tools`。`app.agent --list-tools` は `search_materials` と `make_quiz`）
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：
  - `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
  - `glossary_search_glossary({'query': 'MCP'})`
- STEP 4 の [tool call]：`aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})`
- 気づき・疑問：
  - 設定ファイルに `fetch` と `aws` を足すと、一覧は1個から7個になった（`glossary_search_glossary`、`fetch_fetch`、`aws_aws___read_documentation`、`aws_aws___search_documentation`、`aws_aws___list_regions`、`aws_aws___get_regional_availability`、`aws_aws___retrieve_skill`）。接続の表示は、`glossary` と `fetch` が「コマンドで起動」、`aws` が「URL に接続」だった
  - ツール名は「サーバー名」「`_`」「元のツール名」の順。AWSのツールは元の名前が `aws___search_documentation` で、先頭にサーバー名 `aws_` が付き、アンダースコアが3つ続く形になった
  - 外部のサーバーのツールの説明文は英語で長い（AWSの `read_documentation` では、許可されたURLの前置きや入出力の形式まで書かれていた）。説明文は毎回モデルに渡るので、ツールを足すほど、モデルが読む量が増える
  - STEP 3の質問は、fetchだけで答えられるが、モデルは続けて `glossary_search_glossary` も呼び、回答の末尾に「関連する回：第3回、第6回」を付けた。ツールを足すと、モデルが使うツールを自分で選ぶので、呼び出しが増えることがある
  - STEP 4の質問は、AWSのドキュメント検索の結果をそのまま使って答えた。この質問の内容は、AWSが動かすサーバーに送られている

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Claude Codeを選び、MCPサーバーの設定方法を、公式ドキュメントと `claude mcp` のヘルプで調べた。演習で使った `app/mcp_servers.json` と、課題文の4つの観点で比べた

- 結果：

| 調べること | Claude Code | 演習の `app/mcp_servers.json` |
|---|---|---|
| 設定を書く場所 | 3つのスコープがある。local：`~/.claude.json` の、そのプロジェクトの項目（既定）。project：プロジェクト直下の `.mcp.json`。user：`~/.claude.json` の最上位の `mcpServers`。ファイルを直接書くほか、`claude mcp add` で書き込める | `app/mcp_servers.json` の1か所。`app/mcp_agent.py` がこのファイルを読む |
| コマンドで起動する書き方 | `claude mcp add --transport stdio <名前> -- <コマンド> <引数>`。`.mcp.json` では `"type": "stdio"`、`"command"`、`"args"` を書く例が載っている | `"command"` と `"args"`。`type` は書かない |
| URLで接続する書き方 | `claude mcp add --transport http <名前> <URL>`。`.mcp.json` では `"type": "http"` と `"url"` を書く例が載っている。ヘルプには `sse` もある | `"url"` だけ。`type` は書かない |
| 有効になる範囲 | local：自分だけ・そのプロジェクトだけ（既定）。project：リポジトリを手に入れた全員。user：自分のすべてのプロジェクト | このアプリ（`app/mcp_agent.py`）を動かしたとき、ファイルに書いたすべてのサーバー。範囲を切り替える仕組みはない |

そのほかに見つかった違い：

- 環境変数の展開：`.mcp.json` の `command`、`args`、`env`、`url`、`headers` に `${VAR}` や `${VAR:-既定値}` を書ける。演習のファイルには、この仕組みはありません。
- 認証：HTTPのサーバー用に `--header` と、OAuthの `claude mcp login <名前>` がある。演習のAWSサーバーは、認証なしでつながりました。
- 承認：`claude mcp list` のヘルプに、「承認していない `.mcp.json` のサーバーは `Pending approval` と表示され、接続しない」とあります。演習のエージェントは、ファイルに書いたサーバーを、確認なしで起動します。

- 気づき・疑問：
  - 共通点：最上位のキーが `mcpServers` で、起動は `command` と `args`、接続は `url`、という形が同じでした。app/agent.py` のコメントにも、Claude DesktopやCursorと同じ `mcpServers` 形式とある。設定の形が共通なので、サーバーを書いた設定を、別のソフトウェアで使い回せる可能性があります。
  - 違いは、範囲と承認でした。Claude Codeは、設定を3つの範囲に分け、プロジェクトのファイル（`.mcp.json`）は承認するまで接続しません。
  リポジトリに入っている設定が、手に入れた人のPCでコマンドを起動できてしまうためと考えてます。
  - 疑問：演習の `app/mcp_servers.json` の中身を、`type` を足さずに `.mcp.json` へそのままコピーして、Claude Codeで使えるか。今回は試していないので、未確認です。
