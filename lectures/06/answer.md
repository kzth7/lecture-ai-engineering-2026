# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：\
  - uv run python -m app.agent --list-tools :search_materials
  - uv run python -m app.mcp_agent --list-tools :glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：以下の2つのcallがあった。
  - [tool call]:glossary_search_glossary({'query': 'MCP'})
  - [tool call]:fetch_fetch({'url': 'https://modelcontextprotocol.io/', 'max_length': 3000})
- STEP 4 の [tool call]：以下の3つのcallがあった。
  - [tool call]:glossary_search_glossary({'query': 'バージョニング'})
  - [tool call]:aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning'})
  - [tool call]:glossary_search_glossary({'query': 'S3'})
- 気づき・疑問：\
1. STEP1で気づいた点とその点を少し調査したので以下にまとめる。
  - 現象の確認\
STEP1のツール確認時、`app.agent` (`search_materials`) と `app.mcp_agent` (`glossary_search_glossary`) で引数スキーマに差異が見られ。後者のみ `query` フィールドに `"title": "Query"` が含まれていた。
  - コードの確認\
`tool.py` を確認したところ、両関数の引数定義は `query: str` と同一だった。
  - 原因の特定\
PythonのMCP SDK（`mcp` / `FastMCP`）の内部処理において、Pydanticによる型ヒント解析とJSON Schema変換の際に、"JSON Schema標準仕様に準拠"して `title` が自動生成されるためだった。
  - LLM側への影響について\
なし。これはSDKの標準的な動作であり、LLM側でも対応できているものだった。
  - ＜出力の比較＞
```bash
[search_materials]
  引数: {"query": {"type": "string"}}

[glossary_search_glossary]
  引数: {"query": {"title": "Query", "type": "string"}}
```
2. STEP4で気づいた点:\
"AWSのドキュメントを検索して、Amazon S3 のバージョニングを2行で説明して"という質問なので、awsのmcpだけ利用するものと思っていたが、`glossary_search_glossary`も利用していた。`mcp_agent.py`を確認して、INSTRUCTIONSで"用語や講座に固有のことを答える前に、必ず search_glossary で用語集を確認する。"、"用語集で扱わない質問（Web ページの内容、AWS のドキュメントなど）には、その内容に合うツールがあれば使う。"を記述しているためだとわかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：





