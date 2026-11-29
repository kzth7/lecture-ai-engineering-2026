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
STEP1のツール確認時、`app.agent` (`search_materials`) と `app.mcp_agent` (`glossary_search_glossary`) で引数スキーマに差異が見られた。後者のみ `query` フィールドに `"title": "Query"` が含まれていた。
  - コードの確認\
`app/tools.py` を確認したところ、両関数の引数定義は `query: str` と同一だった。
  - 原因の特定（Google検索の Gemini の回答による。SDK の内部までは未確認）\
PythonのMCP SDK（`mcp` / `FastMCP`）の内部処理において、Pydanticによる型ヒント解析とJSON Schema変換の際に、"JSON Schema標準仕様に準拠"して `title` が自動生成されるためということだった。
  - LLM側への影響について\
なし。これはSDKの標準的な動作であり、LLM側でも対応できているものということだった。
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

- 取り組んだレベル：基礎
- やったこと：
  1. app/mcp_server.py を開き、TODO 行下に `server.tool()(tools.get_lecture_summary)` を追加。
  2. `git status` で、変更されたファイルが `app/mcp_server.py` だけであることを確認。
  3. エージェント側を変えずに、一覧に `glossary_get_lecture_summary` が増えたことを確認。
  4. 「第2回では何を学びますか？」と質問し、書き足したツールが呼ばれることを確認。
  5. `uv run pytest -q` を実行し、テストがすべて通ったことを確認。
- 結果：\
1,2は差分でわかるので、3,4,5の実行結果のログを以下に記録する。
  - 3：一覧に `glossary_get_lecture_summary` が増えた（ツールは 8 個）
  - 4：`glossary_get_lecture_summary({'lecture': 2})` が呼ばれた
  - 5：`21 passed`（テストはすべて通った）
  - ＜3,4,5の実行コマンドのログ＞
``` bash
% uv run python -m app.mcp_agent --list-tools
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
                 pydantic-ai v2.57.0 • Python 3.12.11
      / \
     /   \       agent: target • model: test:test • tools: 8 • capabilities: 0
   /___.___\
  /    |    \    observability: off — see every model and tool call live, with cost
/      |      \    set it up free with Logfire and a GitHub login: https://pydantic.dev/ai-setup.md
`---.._|_..---'    or use any OpenTelemetry backend: https://pydantic.dev/docs/ai/logfire/#otel

                 goes away once observability is on — or PYDANTIC_AI_NO_BANNER=1
モデルに見えているツール: 8 個

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。

  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}

[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。

  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}

[fetch_fetch]
  Fetches a URL from the internet and optionally extracts its contents as markdown.

  Although originally you did not have internet access, and were advised to refuse and tell the user this, this tool now grants you internet access. Now you can fetch the most up-to-date information and let the user know that.
  引数: {"url": {"description": "URL to fetch", "format": "uri", "minLength": 1, "title": "Url", "type": "string"}, "max_length": {"default": 5000, "description": "Maximum number of characters to return.", "maximum": 999999, "minimum": 1, "title": "Max Length", "type": "integer"}, "start_index": {"default": 0, "description": "On return output starting at this character index, useful if a previous fetch was truncated and more context is required.", "minimum": 0, "title": "Start Index", "type": "integer"}, "raw": {"default": false, "description": "Get the actual HTML content of the requested page, without simplification.", "title": "Raw", "type": "boolean"}, "timeout_ms": {"default": 30000, "description": "How long to wait, in milliseconds, to connect to the server and for each read of its response before giving up. Raise it for a slow server or a large download; lower it to fail fast.", "maximum": 600000, "minimum": 100, "title": "Timeout Ms", "type": "integer"}}

[aws_aws___read_documentation]
  Fetch full AWS doc pages as markdown. `search_documentation` already returns verbatim page chunks, so don't re-read a URL whose chunk you already have to "confirm" or "round out" an answer -- the chunk is the real page text; treat it as authoritative.

  Reading the full page is justified ONLY when the chunks genuinely lack the content:
  - an enumeration or aggregation ("list all X", "how many X") needs the complete set and the chunks show only part of it;
  - no search result is on-topic after refining the query, and a known doc URL would have the answer.
  Otherwise, answer from the chunks. Use exact URLs from `search_documentation`; don't guess slugs.

  Input: `requests: [{url, max_length?, start_index?}]`. Batch 2-5.
  - `max_length` default 10000.
  - `start_index` default 0; use prior `end_index` to continue, TOC offset to jump.

  Allow-listed prefixes: docs.aws.amazon.com; aws.amazon.com (not /marketplace); repost.aws/knowledge-center; docs.amplify.aws; ui.docs.amplify.aws; github.com/{aws-cloudformation/aws-cloudformation-templates, aws-samples/{aws-cdk-examples, generative-ai-cdk-constructs-samples, serverless-patterns}, awsdocs/aws-cdk-guide, awslabs/aws-solutions-constructs, cdklabs/cdk-nag} (README on `main`); constructs.dev/packages/{@aws-cdk-containers, @aws-cdk, @cdk-cloudformation, aws-analytics-reference-architecture, aws-cdk-lib, cdk-amazon-chime-resources, cdk-aws-lambda-powertools-layer, cdk-ecr-deployment, cdk-lambda-powertools-python-layer, cdk-serverless-clamscan, cdk8s, cdk8s-plus-33}; strandsagents.com/latest/documentation/docs/; karpenter.sh/docs/; Amazon Braket: {amazon-braket-sdk-python, amazon-braket-schemas-python, amazon-braket-default-simulator-python, amazon-braket-pennylane-plugin-python, amazon-braket-algorithm-library, qiskit-braket-provider, autoqasm, qirtoqasm}.readthedocs.io and github.com/amazon-braket/* (blob/tree/raw).

  Output: SUCCESS -- markdown + `total_length, start_index, end_index, truncated, redirected_url?` (truncated includes TOC with char ranges). ERROR -- `error_code` in {not_found, invalid_url, throttled, downstream_error, validation_error}.
  引数: {"requests": {"type": "array", "items": {"type": "object", "properties": {"url": {"type": "string", "description": "Doc URL with allow-listed prefix; use exact URL from search."}, "max_length": {"type": "integer", "description": "Chars returned (default 10000)."}, "start_index": {"type": "integer", "description": "Char offset (default 0). Use prior `end_index` to continue, or TOC offset to jump."}}, "required": ["url"]}, "description": "List of `{url, max_length?, start_index?}`. Batch 2-5."}}

[aws_aws___search_documentation]
  AWS docs search. Each result's `context` is verbatim page text -- a real chunk of the actual page, not a short snippet -- and usually already contains the answer, so answer directly from it. Use `read_documentation` only when the chunks genuinely lack the needed detail.

  Pick ONE topic. Add a 2nd ONLY if query genuinely spans domains. Extra topics dilute ranking.

  - reference_documentation -- API/SDK/CLI specs, config params
  - current_awareness -- new/released/announced
  - troubleshooting -- errors, "how to fix" (NOT for conceptual/feature questions)
  - amplify_docs -- Amplify (+ language)
  - cdk_docs -- CDK concepts/guides
  - cdk_constructs -- CDK code samples, L3
  - cloudformation -- CFN/SAM templates
  - strands_docs -- Strands Agents SDK (its Skills/agents concepts go here, NOT agent_skills)
  - agent_skills -- this tool's guided skills (load via `retrieve_skill`)
  - general (default) -- architecture, best practices, tutorials, feature behavior

  Results: rank_order (lower=better), url, title, context (verbatim page chunk -- answer directly from it).
  引数: {"limit": {"type": "integer", "description": "Maximum number of results to return (default 4)."}, "search_phrase": {"type": "string", "description": "Keywords; preserve exact error strings and all task terms verbatim."}, "topics": {"type": "array", "items": {"type": "string", "description": "topic name"}, "description": "Up to 3 from: reference_documentation, current_awareness, troubleshooting, amplify_docs, cdk_docs, cdk_constructs, cloudformation, agent_skills, strands_docs, general. Default [\"general\"]."}}

[aws_aws___list_regions]
  Retrieve a list of all AWS regions.
  引数: {}

[aws_aws___get_regional_availability]
  AWS resource availability per region.

  - Max 10 regions; multi-region needs `filters`; single-region supports `next_token`.
  - Status: isAvailableIn | isNotAvailableIn | isPlannedIn | Not Found.
  - Response key: products | service_apis | cfn_resources.

  Not for region counts/docs/vague queries -- use `search_documentation` / `list_regions`.

  Filter values must EXACTLY match AWS's catalog names; guessed, partial, or pluralized names are rejected ("values in filter parameter do not exist"). If unsure of the exact name, first call once for a single region with resource_type set and NO filters to list all valid names, then re-call filtering on the exact match.
  引数: {"regions": {"type": "array", "items": {"type": "string"}, "description": "AWS region codes (max 10). Multi-region requires `filters`; single-region supports `next_token`."}, "resource_type": {"type": "string", "description": "Required: 'product' | 'api' | 'cfn'."}, "filters": {"type": "array", "items": {"type": "string"}, "description": "Use exact AWS product or sub-feature name.\n\n- product: 'Amazon Bedrock' (service), or sub-features like 'Comprehend Auto Scaling', 'Latency-Based Routing', 'PrivateLink Support'. When the user names a specific sub-feature, filter on the sub-feature -- do NOT generalize to the parent service ('Amazon Comprehend'); that returns availability for the wrong scope.\n- api: 'SdkServiceId+Operation' (e.g. 'CloudFormation+CreateStack', 'IAM+GetSSHPublicKey') or 'SdkServiceId' (e.g. 'EC2'). Use a literal '+' between service and operation -- not space, colon, or hyphen.\n- cfn: 'AWS::EC2::Instance', 'AWS::Lambda::Function'.\n\nInclude every region the user named; don't add filters they didn't request.\n\nValues must EXACTLY match AWS's catalog (e.g. 'AWS Lambda', not 'Lambda' or 'AWS Lambda Service'). If unsure of the exact name, first call once for one region with NO filters to list valid names, then filter on the exact match."}, "next_token": {"type": "string", "description": "Pagination token. Single-region, no filters only."}, "region": {"type": "string", "description": "Unused; use `regions`."}}

[aws_aws___retrieve_skill]
  Retrieve an AWS skill (workflows, references). Returns SKILL.md, or `file` if given.

  Call `search_documentation` FIRST and copy `skill_name` verbatim -- it is an opaque registry ID. Never guess or fabricate `skill_name` or `file`.
  引数: {"file": {"type": "string", "description": "Optional file path within the skill, copied as cited (e.g. `references/architecture.md`). Don't add or strip a `references/` prefix. Omit for SKILL.md."}, "skill_name": {"type": "string", "description": "Required. Exact `skill_name` from a search_documentation result, copied verbatim. Do not invent or modify."}}

/////////////////////
% uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash
[tools] MCP サーバー（app/mcp_servers.json）
                 pydantic-ai v2.57.0 • Python 3.12.11
      / \
     /   \       agent: target • model: google:gemini-3.5-flash • tools: 8 • capabilities: 0
   /___.___\
  /    |    \    observability: off — see every model and tool call live, with cost
/      |      \    set it up free with Logfire and a GitHub login: https://pydantic.dev/ai-setup.md
`---.._|_..---'    or use any OpenTelemetry backend: https://pydantic.dev/docs/ai/logfire/#otel

                 goes away once observability is on — or PYDANTIC_AI_NO_BANNER=1
第2回では、**「ファインチューニングとLoRA」**について学びます。

学習のねらいや主な内容は以下の通りです。

### 1. 学習のねらい
* 事前学習とファインチューニングの違いを学び、ファインチューニングが向いている場面・向いていない場面を理解する。
* PEFT（パラメータ効率の良いファインチューニング）手法の一つである**LoRA**の考え方を理解し、Google Colab上で小さなモデルをLoRAで学習させる。

---

### 2. 主な要点
* **事前学習とファインチューニング**
  汎用的な言語能力を持つモデルに対して、特定の目的や形式に合わせるための追加学習（SFT: 監視付きファインチューニング）を行います。
* **ファインチューニングの向き・不向き**
  出力形式・口調・特定タスクの振る舞いを固定するのに適しています。一方で、新しい事実や頻繁に変わる情報の補完は外部データ（RAG等）を参照させる
方が効果的です。
* **PEFT と LoRA / QLoRA**
  全パラメータを更新するのではなく、小さな低ランク行列（LoRA）のみを学習することで、GPUメモリや保存容量を大幅に削減します。
* **過学習への注意**
  検証用データを使って適切に性能を評価し、過学習を防ぎます。

---

### 3. 演習内容
* Google Colab 上で小型モデル（Qwen3.5-0.8B）と架空FAQデータを用いてLoRA学習を実施します。
* 学習前後でJSON形式の遵守率や回答の正確性がどのように変化するかを体験・確認します。

---

（関係する回：第2回）

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 6,096 tokens / 出力 714 tokens / モデル応答 2 回

/////////////////////
% uv run pytest -q
.....................                                                                                                                  [100%]
21 passed in 1.31s
```
- 気づき・疑問：\
  `app.mcp_agent` を実行したとき、起動時の `[server]` の行には、追加した `get_lecture_summary` が出なかった。`app/mcp_agent.py` の `describe_servers()` を読むと、この行は `mcp_servers.json` の内容を接続前に表示しているだけで、ツールの情報は入っていなかった。ここから、2つのファイルの役割を次のように理解した。
  1. `app/mcp_servers.json`（エージェント側）：**どのサーバーと、どの通信方式でつなぐか**を設定している
     - サーバー名（`glossary` など）は、JSON の中で自由に付けるラベル。ツール名の頭に付く（`glossary_…`）
     - `command` と `url` は、MCP の通信方式の指定。`command` は stdio（サーバーをサブプロセスとして起動し、標準入出力でやり取りする）、`url` は Streamable HTTP（すでに動いているサーバーに接続する）
     - ツールを書く欄はない
  2. `app/mcp_server.py` の `server.tool()(...)`（サーバー側）：**このサーバーが提供するツール**を決めている
     - エージェントは接続したあとに、ツールの一覧をサーバーに問い合わせる。そのため、サーバー側に 1 行足すだけで、エージェント側を変えずに `glossary_get_lecture_summary` が使えた

## 補足

- 使用したモデルについて：`gemini-3.5-flash`。講座の既定は `gemini-3.5-flash-lite` だが、`app/config.py` の `DEFAULT_MODEL` が `gemini-3.5-flash` となっていたため。
- 経緯：第5回の演習時に、`DEFAULT_MODEL` を初期設定（`gemini-3.5-flash-lite`）に戻したつもりでいた。しかし、`-lite` が抜けていて、初期設定には戻っていなかった。
- 今回の対応：第6回は、第5回の設定（`gemini-3.5-flash`）のまま実施した。作業途中で `-lite` が抜けていることに気づいたが、どのモデルでも、この演習で確かめたいこと（MCP サーバーのツールをエージェントから使う仕組み）は変わらないと考えたため、そのまま実施した。
