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

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py`のTODOの下に`server.tool()(tools.get_lecture_summary)`を1行書き足し、用語集サーバーから`get_lecture_summary`も公開した。エージェント側（`app/mcp_servers.json`・`app/mcp_agent.py`）は変えていない（[hw_git_status.txt](logs/hw_git_status.txt)）。
  - 「第2回では何を学びますか？」を、変更前と変更後に3回ずつ`--trace`付きで実行した。期待する答えは、`get_lecture_summary(2)`が返す[data/lectures/02.md](../../data/lectures/02.md)の内容（テーマ「ファインチューニングとLoRA」と、事前学習との違い・向く場面と向かない場面・SFT・PEFTとLoRA・QLoRA・過学習の6点）とした。
  - 使用モデルは6回とも`gemini-3.5-flash-lite`だった（ログの`[model]`の行で確認）。
- 結果：
  - ツールの一覧は7個から8個に増え、`glossary_get_lecture_summary`（引数は整数の`lecture`）が加わった（[hw_tools.txt](logs/hw_tools.txt)）。

  | 条件 | 呼ばれたツール（3回とも同じ） | 回答の内容 | 入力／出力トークン数 | モデル応答回数 |
  |---|---|---|---|---|
  | 変更前 | `glossary_search_glossary({'query': '第2回'})` | 用語集から返ったLoRAとQLoRAの定義をもとに、LoRA・QLoRAの説明だけ。事前学習との違い、SFT、過学習などは出なかった | 5,487／134〜147 | 2 |
  | 変更後 | `glossary_get_lecture_summary({'lecture': 2})` | テーマ「ファインチューニングとLoRA」と、要点の6点をすべて含んだ | 5,942／207〜297 | 2 |

  入力トークン数とモデル応答回数は各条件で3回とも同じだった。出力トークン数は3回の最小値〜最大値を示した。

  - ログは変更前が[hw_before_1.txt](logs/hw_before_1.txt)〜[hw_before_3.txt](logs/hw_before_3.txt)、変更後が[hw_after_1.txt](logs/hw_after_1.txt)〜[hw_after_3.txt](logs/hw_after_3.txt)。`uv run pytest -q`は21件すべて通った（[hw_pytest.txt](logs/hw_pytest.txt)）。
- 気づき・疑問：
  - エージェントの指示文には、変更前から「回の内容を聞かれたら get_lecture_summary を使う」と書かれていた。ツールが公開されていないあいだ、モデルは用語集を「第2回」で検索して代わりにし、返った2項目（LoRA・QLoRA）の範囲で答えていた。指示文に書いてあっても、ツールがなければ使えない。
  - サーバー側に1行足すだけで、エージェントを変えずに新しいツールが使われた。指示文の「get_lecture_summary」と実際のツール名「glossary_get_lecture_summary」は違うが、3回とも正しく呼ばれた。
  - 変更後は入力トークン数が455増えた（5,487→5,942）。ツール定義の追加や、呼び出すツール・返される内容の変化が影響したと考えられるが、要因ごとの内訳は確認していない。
  - 限界：質問1つ・各3回・モデル1つでの比較である。演習の設定のまま、fetchとawsのツールも一覧にある状態で実行した。
