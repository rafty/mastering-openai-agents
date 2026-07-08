# Lab 02 解説: Handoffs Patterns

このラボは、OpenAI Agents SDK のマルチ Agent 構成でよく使う 2 つの orchestration パターンを比較するサンプルです。

- `handoffs`: ある専門 Agent に会話の所有権を渡す
- `agent.as_tool(...)`: Manager Agent が専門 Agent をツールとして呼び、最後の回答は Manager が作る

題材はカスタマーサポートです。`Support triage` または `Support manager` が、請求担当の `Billing specialist` と技術担当の `Technical specialist` を使い分けます。

## ディレクトリ構造

主要ファイルは `reference-solution/` 配下にあります。

```text
lab-02-handoffs-patterns/
  lab-brief.md
  prompt-pack.md
  explanation.md
  reference-solution/
    run_reference.py
    pyproject.toml
    src/handoffs_patterns/
      agents_handoff.py
      agents_as_tools.py
      run_config.py
      scenarios.py
    tests/
      test_orchestration_contract.py
      test_openai_integration.py
    trace-worksheet.md
```

各ファイルの役割は次の通りです。

| ファイル | 役割 |
| --- | --- |
| `run_reference.py` | サンプル実行用 CLI。`handoff` または `tools` モードを選び、Agent を起動する |
| `agents_handoff.py` | `handoffs=[...]` を使う実装 |
| `agents_as_tools.py` | `specialist.as_tool(...)` を使う実装 |
| `run_config.py` | `RunConfig` を作り、trace 用の workflow 名と metadata を設定する |
| `scenarios.py` | billing、technical、mixed の比較用プロンプトを定義する |
| `tests/` | SDK オブジェクトの構成と API-backed 実行の検証 |
| `trace-worksheet.md` | traces dashboard で 2 パターンを比較するためのワークシート |

## セットアップと実行方法

この reference solution は `uv` と Python 3.11 以上を前提にしています。依存関係は `pyproject.toml` に定義されています。

```toml
dependencies = ["openai-agents>=0.17.0", "pydantic>=2.0"]
```

API を呼び出すデモなので、実行時には `OPENAI_API_KEY` が必要です。

```bash
cd lab-02-handoffs-patterns/reference-solution
export OPENAI_API_KEY="sk-..."
uv run python run_reference.py handoff
uv run python run_reference.py tools
```

任意のプロンプトを渡す場合は `--prompt` を使います。

```bash
uv run python run_reference.py handoff --prompt "Why was invoice INV-1002 higher this month?"
uv run python run_reference.py tools --prompt "My invoice is wrong and the export is broken."
```

ローカルテストは次のコマンドで実行できます。

```bash
uv run --with pytest pytest -q
```

`tests/test_openai_integration.py` の API-backed テストは、`OPENAI_API_KEY` がない場合は skip されます。`REQUIRE_OPENAI_API=1` を設定すると、キーがない場合に fail します。

## CLI の流れ

入口は `reference-solution/run_reference.py` です。

```python
parser.add_argument("mode", choices=["handoff", "tools"], help="Orchestration pattern.")
```

`mode` によって実行するパターンが変わります。

- `handoff`: `run_handoff(args.prompt)` を呼ぶ
- `tools`: `run_manager_report(args.prompt)` を呼ぶ

`run_reference.py` は最初に `OPENAI_API_KEY` を確認します。キーがない場合は、API デモを実行せずに終了します。

```python
def require_api_key() -> None:
    if not os.getenv("OPENAI_API_KEY"):
        raise SystemExit("OPENAI_API_KEY is required to run this reference demo.")
```

`handoff` モードでは、最終回答と `last_agent` を表示します。

```text
Final output:
...

Last agent: Billing specialist
```

`tools` モードでは、最終回答、`last_agent`、専門 Agent から返された tool output を表示します。

```text
Final output:
...

Last agent: Support manager

Tool outputs:
...
```

## 共通 SDK オブジェクト

このラボでは OpenAI Agents SDK を直接使っています。独自 Runner や独自 Agent フレームワークではなく、SDK の中心オブジェクトがそのまま見える構成です。

主に使う SDK オブジェクトは次の 3 つです。

| SDK オブジェクト | このラボでの用途 |
| --- | --- |
| `Agent` | Manager、Triage、Billing specialist、Technical specialist を定義する |
| `Runner.run(...)` | Agent を実行し、`final_output`、`last_agent`、`new_items` を含む結果を受け取る |
| `RunConfig` | workflow 名と trace metadata を指定し、実行を traces dashboard で見つけやすくする |

各 Agent 作成関数は `model: str = "gpt-5.5"` をデフォルト引数にしています。つまり、コード上は全 Agent が同じモデル名を使う設計です。

```python
def build_specialists(model: str = "gpt-5.5") -> tuple[Agent, Agent]:
    ...

def build_triage_agent(model: str = "gpt-5.5") -> Agent:
    ...

def build_manager(model: str = "gpt-5.5") -> Agent:
    ...
```

別のモデルを使いたい場合は、これらの builder 関数に `model="..."` を渡すか、デフォルト値を変更します。

## RunConfig と tracing

`src/handoffs_patterns/run_config.py` は共通の `RunConfig` を作ります。

```python
def build_run_config() -> RunConfig:
    return RunConfig(
        workflow_name="lab-02-handoffs-patterns",
        trace_metadata={"lab": "02", "course": "mastering-openai-agents"},
    )
```

この `RunConfig` は、`handoff` パターンでも `tools` パターンでも `Runner.run(...)` に渡されます。

```python
result = await Runner.run(build_triage_agent(), prompt, run_config=build_run_config())
```

```python
result = await Runner.run(build_manager(), prompt, run_config=build_run_config())
```

`workflow_name` と `trace_metadata` を設定しておくと、OpenAI の traces dashboard でラボの実行を探しやすくなります。このラボでは `trace-worksheet.md` を使って、同じプロンプトを 2 つの設計で実行し、trace の形を比較する想定です。

## パターン 1: handoffs

実装は `src/handoffs_patterns/agents_handoff.py` です。

### 専門 Agent

`build_specialists()` は 2 つの専門 Agent を作ります。

```python
billing = Agent(
    name="Billing specialist",
    handoff_description="Owns invoice, charge, refund, and plan-price questions.",
    instructions="Resolve billing questions. Ask for invoice IDs when needed.",
    model=model,
)
```

```python
technical = Agent(
    name="Technical specialist",
    handoff_description="Owns bugs, errors, exports, integrations, and troubleshooting.",
    instructions="Resolve technical support questions with clear troubleshooting steps.",
    model=model,
)
```

重要なのは `handoff_description` です。これは Triage Agent が「どの Agent に引き継ぐべきか」を判断するための説明になります。

### Triage Agent

`build_triage_agent()` は、専門 Agent を `handoffs` に登録します。

```python
return Agent(
    name="Support triage",
    instructions=(
        "Route each support request to the specialist who should own the reply. "
        "If the request spans billing and technical work, explain what information "
        "is needed and keep ownership."
    ),
    model=model,
    handoffs=[billing, technical],
)
```

この構成では、`Support triage` はルーターです。請求だけの質問なら `Billing specialist`、技術トラブルなら `Technical specialist` に会話を渡します。

`handoff` のポイントは、専門 Agent に所有権が移ることです。引き継ぎ後の最終回答は、基本的に引き継ぎ先の Agent が作ります。そのため `result.last_agent.name` を見ると、どの Agent が最後に回答したか分かります。

### 実行関数

```python
async def run_handoff(prompt: str) -> tuple[str, str]:
    result = await Runner.run(build_triage_agent(), prompt, run_config=build_run_config())
    return str(result.final_output), result.last_agent.name
```

返り値は次の 2 つです。

| 値 | 意味 |
| --- | --- |
| `result.final_output` | ユーザーに返す最終回答 |
| `result.last_agent.name` | 最終回答を担当した Agent 名 |

このパターンは「担当者を決めたら、その担当者が会話を引き受ける」ケースに向いています。

## パターン 2: agents-as-tools

実装は `src/handoffs_patterns/agents_as_tools.py` です。

### Manager Agent

`build_manager()` は、Billing と Technical の Agent を作ったあと、それらを tool 化して `Support manager` に登録します。

```python
tools=[
    billing.as_tool(
        tool_name="ask_billing_specialist",
        tool_description="Get billing analysis for invoices, charges, refunds, or plans.",
    ),
    technical.as_tool(
        tool_name="ask_technical_specialist",
        tool_description="Get technical analysis for bugs, errors, exports, or integrations.",
    ),
]
```

この構成では、専門 Agent は会話の所有者になりません。`Support manager` が必要に応じて `ask_billing_specialist` や `ask_technical_specialist` を呼び、返ってきた分析を材料にして最終回答を作ります。

Manager の instructions も、その設計を明確にしています。

```python
"You own the final reply. Call specialists as tools for their analysis, "
"then synthesize one customer-ready answer."
```

`agents-as-tools` のポイントは、Manager が最後まで所有権を持つことです。複数領域にまたがる問い合わせ、例えば「請求もおかしいし、エクスポートも壊れている」のような mixed request では、Manager が複数の専門 Agent の分析を統合できます。

### tool output の収集

`run_manager_report()` は、最終回答だけでなく、専門 Agent の tool output も見えるようにしています。

```python
@dataclass(frozen=True)
class ManagerRunReport:
    final_output: str
    last_agent: str
    tool_outputs: list[str]
```

tool output は `result.new_items` から取り出します。

```python
def collect_tool_outputs(result: Any) -> list[str]:
    outputs: list[str] = []
    for item in getattr(result, "new_items", []):
        if getattr(item, "type", None) != "tool_call_output_item":
            continue
        output = getattr(item, "output", None)
        if output is not None:
            outputs.append(str(output))
    return outputs
```

`Runner.run(...)` の結果には、実行中に生成された item が `new_items` として入ります。このラボでは、その中から `type == "tool_call_output_item"` の item を拾い、専門 Agent が tool として返した内容を表示します。

### 実行関数

```python
async def run_manager_report(prompt: str) -> ManagerRunReport:
    result = await Runner.run(build_manager(), prompt, run_config=build_run_config())
    return ManagerRunReport(
        final_output=str(result.final_output),
        last_agent=result.last_agent.name,
        tool_outputs=collect_tool_outputs(result),
    )
```

このパターンでは、通常 `last_agent` は `Support manager` になります。専門 Agent は tool として呼ばれるだけで、最終回答の所有者は Manager のままです。

## 2 つのパターンの使い分け

| 観点 | handoffs | agents-as-tools |
| --- | --- | --- |
| 会話の所有権 | 専門 Agent に移る | Manager が持ち続ける |
| 最終回答 | 引き継ぎ先 Agent が作る | Manager が統合して作る |
| 向いている質問 | 明確に 1 つの担当領域に分類できる質問 | 複数領域にまたがる質問、統合判断が必要な質問 |
| trace の見え方 | どの Agent に引き継がれたかを見る | どの tool が呼ばれ、何を返したかを見る |
| このラボの確認ポイント | `result.last_agent.name` | `result.last_agent.name` と `tool_outputs` |

例として、請求だけの質問なら `handoff` が自然です。

```text
Why was invoice INV-1002 higher this month?
```

技術トラブルだけの質問も `handoff` で専門 Agent に任せやすいです。

```text
The dashboard export button fails with a 500 error.
```

一方、請求と技術が混ざった質問では `agents-as-tools` が比較しやすい設計です。

```text
My invoice is wrong and the export is broken.
```

この場合、Manager が Billing と Technical の両方を tool として呼び、1 つの顧客向け回答にまとめられます。

## scenarios.py の意味

`scenarios.py` は、比較用の代表プロンプトを定義しています。

```python
SCENARIOS = [
    Scenario("billing", "Why was invoice INV-1002 higher this month?", "Billing specialist"),
    Scenario("technical", "The dashboard export button fails with a 500 error.", "Technical specialist"),
    Scenario("mixed", "My invoice is wrong and the export is broken.", "Support manager"),
]
```

ここで定義している `expected_specialist` は、ラボとして期待する routing の目安です。

- `billing`: Billing specialist が担当する
- `technical`: Technical specialist が担当する
- `mixed`: Manager/Triage が所有権を保ち、統合判断する

## テストの読み方

`tests/test_orchestration_contract.py` は、モデルを呼ばずに SDK オブジェクトの構造を検証します。

主な検証内容は次の通りです。

- `build_triage_agent()` が SDK の `Agent` を返す
- handoff 用 Triage Agent に 2 つの `handoffs` がある
- specialist Agent に `handoff_description` がある
- agents-as-tools 用 Manager Agent に 2 つの tool がある
- tool 名が `ask_billing_specialist` と `ask_technical_specialist` になっている
- `RunConfig.workflow_name` が `lab-02-handoffs-patterns` になっている
- `collect_tool_outputs()` が SDK run item から tool output を取り出せる

`tests/test_openai_integration.py` は実際に OpenAI API を呼ぶ integration test です。`OPENAI_API_KEY` がない場合は skip されるため、ローカルの deterministic test だけでも実行できます。

## 学習時の確認ポイント

このラボを見るときは、次の順番で読むと構造を追いやすいです。

1. `run_reference.py` で CLI からどちらの実装が呼ばれるか確認する
2. `agents_handoff.py` で `handoffs=[billing, technical]` を確認する
3. `agents_as_tools.py` で `billing.as_tool(...)` と `technical.as_tool(...)` を確認する
4. `run_config.py` で両方の実行に同じ `RunConfig` が渡されることを確認する
5. `tests/test_orchestration_contract.py` で、このラボが何を SDK contract として守っているか確認する
6. 実行後に traces dashboard と `trace-worksheet.md` を使い、所有権と trace の違いを比較する

最も重要な違いは、`handoffs` は「専門 Agent に任せる」設計で、`agents-as-tools` は「Manager が専門 Agent の分析を使って自分で答える」設計だという点です。
