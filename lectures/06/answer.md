# 第6回 解答

## 演習

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - [tool call]   aws_aws___search_documentation({'search_phrase': 'What is versioning in Amazon S3', 'topics': ['general']})
- 気づき・疑問：エージェント本体のコードを変更しなくても、設定ファイルに書き足すだけで使えるツールが増えることを確認できました。また、AWSの検索では検索語を変えて2回検索していたことが印象に残りました。

## 宿題

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を1行追加しました。
- 結果：ツールの数が7個から8個に増えました。「第2回では何を学びますか？」と質問したところ、glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、第2回の講義内容が回答されました。テストも21件すべて通りました。
- 気づき・疑問：サーバー側に1行追加するだけで、エージェント側のコードや設定を変更せずに新しいツールが使えることが分かりました。
