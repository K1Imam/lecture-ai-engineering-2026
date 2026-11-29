# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：1.ローカルツール : search_materials
  2.MCPサーバツール : glossary_search_glossary

- STEP 2 の [tool call]：
  [tool call] glossary_search_glossary({'query': '3レベル'})
  [tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
  [usage] 入力 715 tokens / 出力 147 tokens / モデル応答 2 回

- STEP 3 の [tool call]：
  [tool call] fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  [tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:

  > ## Documentation Index
  >
  > Fetch the complete documentation index at: http…
  > [usage] 入力 2,230 tokens / 出力 118 tokens / モデル応答 2 回

- STEP 4 の [tool call]：
  [tool call] aws_aws***search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  [tool return] aws_aws***search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
  [tool call] aws_aws***search_documentation({'search_phrase': 'Using versioning S3 bucket Amazon Simple Storage Service', 'topics': ['general']})
  [tool return] aws_aws***search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Amazon S3 FAQs', 'context': '#### What is Versioning?\n\nVersioning …
  [tool call] glossary_search_glossary({'query': 'S3'})
  [tool return] glossary_search_glossary -> 用語集に「S3」は見つかりませんでした。…
  [usage] 入力 15,247 tokens / 出力 182 tokens / モデル応答 4 回

- 気づき・疑問：
  mcp_agent.pyのようにmcp_servers.jsonで汎用的に使用するMCPサーバを設定するようにできれば、
  容易に使用するMCPサーバを増やすことができる点は大変有用だと理解した。
  また、今回のようにmcpサーバをhttp経由で待ち受けるだけではなく、サブプロセスのような形で
  起動して応答させることが可能であることは、ローカルで実行する上では有益だと思料した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
  基礎/実装/発展
- やったこと：
  ・基礎　toolsのget_lecture_summaryをmcp_serverで公開しました。
  ・実装　第３回で作成していたmake_quizを改めてmcp_serverのサービスとして追加しました。
  （一旦tools.pyを元の形に戻していたので、今回改めてmake_quizを実装しました）
  ・発展　Google CLIのMCP設定方法を確認しました。　

- 結果：
  ・基礎　get_lecture_summaryを公開・実行されることを確認しました
  ・実装　make_quizを公開・実行されることを確認しました
  ・発展　以下の点で確認しました
  （１）設定ファイルを置く場所
  　設定ファイルを置く場所としては、プロジェクト単位の場合は
  (project root)/.gemini/settings.json
  　そのユーザ単位の場合は、Windowsの場合は
  %userprofile%/.gemini/settings.json
  に置くことを確認しました。
  （２）コマンドの書き方
  　基本的に今回のmcp_servers.jsonと同じような記載でした。
  "mcpServers"の中にサーバ名を記載しその中にコマンド等を記載する形でした
  例）
  {
  "mcpServers": {
  "python-mcp-server": {
  "command": "uv",
  "args": [
  "run",
  "python",
  "-m",
  "app.mcp_agent"
  ],
  "cwd": "C:\\Users\\xxx\\AI\\AIE2026\\lecture-ai-engineering-2026"
  },
  }
  }
  主な通信方法もstdioである"command",SSE通信方式である"url",StreamableHTTP通信方式である"httpUrl"がありました。
  設定内容もargs,headers,env,cwd,timeout,trust,includeTools,excludeTools,targetAudience,targetServiceAccountなどがありましたが、基本的に使用するものは今回の例と同じでした。

- 気づき・疑問：
  MCPサーバを使用するのは比較的容易にできることが良くわかりました。
  また、実際にMCPサーバをサービスとして提供するのもライブラリを使用することで
  きわめて容易にできることが良くわかりました。
  MCPでは、現在SSEとStreamableHTTPの通信方式がありますが、StreamableHTTPが推奨であることが
  今回調べている中でわかりましたが、SSEはわざわざ２つの通信経路を使用しているため、StreamableHTTPを
  使用するほうが適していると当方も考えました。
