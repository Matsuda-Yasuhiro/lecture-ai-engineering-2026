# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`（`app.agent`のツールは`search_materials`の1個、`app.mcp_agent`は用語集サーバーから受け取ったこの1個。[s1_agent_tools.txt](logs/s1_agent_tools.txt)・[s1_mcp_tools.txt](logs/s1_mcp_tools.txt)）
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`（モデル応答2回。[s2_glossary.txt](logs/s2_glossary.txt)）
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`（[s3_tools.txt](logs/s3_tools.txt)・[s3_fetch.txt](logs/s3_fetch.txt)）
- STEP 4 の [tool call]：`aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})`（[s4_tools.txt](logs/s4_tools.txt)・[s4_aws.txt](logs/s4_aws.txt)）
- 気づき・疑問：
  - `fetch_fetch`の説明文は英語で、「もともとインターネットに接続できず断るよう指示されていたが、このツールで接続できるようになった」という趣旨の、モデルへの指示も含まれていた。サーバーの作者が書いた文がそのままモデルに渡るので、足す前に提供元を確かめる理由が分かった。
  - fetchサーバーは、ページを取得する前に`robots.txt`を確認していた（既定の動作のとおり）。
  - AWSのツール名は`aws_aws___search_documentation`のように、設定ファイルのサーバー名`aws`、区切りの`_`、元のツール名`aws___search_documentation`をつないだ名前になっていた。
  - ツールは1個から7個に増え、入力トークン数はSTEP 2の715からSTEP 4では6,359になった。ただし、質問内容や取得した情報も異なるため、ツール数の増加だけの影響とは切り分けられない。ツールの説明文や取得内容が入力トークン数に影響したと考えられるが、内訳は確認していない。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
