# Lab 01 Agents SDK Sampler 解説

このラボは、OpenAI Agents SDK の基本機能を小さなサンプルに分けて確認する教材です。対象の実装は `reference-solution/` 配下にあり、`run_reference.py` から 5 種類のデモを起動できます。

このサンプルの重要な方針は、SDK をコース独自のフレームワークで隠さないことです。`Agent`、`Runner.run`、`RunConfig`、`@function_tool`、guardrail、session などの SDK オブジェクトがそのまま見える形で実装されています。

## 全体構造

```text
lab-01-agents-sdk-sampler/
  lab-brief.md
  prompt-pack.md
  explanation.md
  reference-solution/
    pyproject.toml
    run_reference.py
    src/agents_sampler/
      first_agent.py
      structured_extractor.py
      function_tool_demo.py
      guardrail_demo.py
      session_demo.py
      models.py
      run_config.py
    tests/
      test_sampler_contract.py
      test_openai_integration.py
```

主に読むべき場所は `reference-solution/src/agents_sampler/` です。`run_reference.py` は CLI の入口で、実際の Agent 定義や SDK の使い方は各モジュールに分かれています。

## 実行入口: run_reference.py

`reference-solution/run_reference.py` は、どのデモを動かすかをコマンドライン引数で選ぶ入口です。

選べるデモは次の 5 つです。

```text
first-agent
structured
tool
guardrail
session
```

処理の流れは次の通りです。

1. `argparse` で `demo` と `--prompt` を受け取る。
2. `require_api_key()` で `OPENAI_API_KEY` があるか確認する。
3. 選択されたデモに対応する関数を `await` して結果を表示する。
4. `asyncio.run(main())` で非同期処理を起動する。

このファイルでは `OPENAI_API_KEY` を直接 `os.getenv` で確認しています。`python-dotenv` は依存関係に入っていますが、このコードでは `load_dotenv()` は呼ばれていないため、API キーはシェル環境変数としてプロセスから見える必要があります。

## Python プロジェクト設定

`reference-solution/pyproject.toml` では、Python 3.11 以上を前提にしています。

主な依存関係は次の通りです。

```toml
dependencies = ["openai-agents>=0.17.0", "pydantic>=2.0", "python-dotenv>=1.0"]
```

このラボで中心になる SDK は `openai-agents` です。Pydantic は structured output のスキーマ定義に使われます。

## 共通 RunConfig

`src/agents_sampler/run_config.py` は、すべての `Runner.run(...)` に渡す共通設定を作ります。

```python
def build_run_config() -> RunConfig:
    return RunConfig(
        workflow_name="lab-01-agents-sdk-sampler",
        trace_metadata={"lab": "01", "course": "mastering-openai-agents"},
    )
```

`RunConfig` は Agent 自体の性格ではなく、1 回の実行に関する設定を持つ SDK オブジェクトです。この実装では主に trace 用の情報を入れています。

- `workflow_name`: trace をまとめる名前
- `trace_metadata`: lab 番号やコース名など、あとで実行履歴を識別するためのメタデータ

各デモでは次のように使われます。

```python
result = await Runner.run(build_agent(), prompt, run_config=build_run_config())
```

この形により、Agent の定義と実行時設定が分離されています。

## Agent と Runner の基本形

このラボの基本パターンは、どのファイルでもほぼ同じです。

```python
def build_agent(model: str = "gpt-5.5") -> Agent:
    return Agent(
        name="...",
        instructions="...",
        model=model,
    )


async def run_demo(prompt: str) -> str:
    result = await Runner.run(build_agent(), prompt, run_config=build_run_config())
    return str(result.final_output)
```

役割は次のように分かれます。

- `Agent`: モデル名、指示、tools、guardrails、output_type などを持つ SDK の主体
- `Runner.run`: Agent を入力に対して実行する SDK の非同期 API
- `RunResult.final_output`: Agent の最終回答
- `RunResult.new_items`: tool call や message など、実行中に生成された item 群
- `RunConfig`: trace や実行単位の設定

## モデル指定

各 `build_agent()` は `model: str = "gpt-5.5"` をデフォルト引数にしています。

```python
def build_agent(model: str = "gpt-5.5") -> Agent:
    ...
```

つまり、コード上のデフォルトモデルは `gpt-5.5` です。一方で `build_agent(model="...")` のように呼べば、同じ Agent 構造のまま別モデルに差し替えられます。

このサンプルでは CLI からモデル名を直接変えるオプションは用意されていません。モデルを変えて試す場合は、各モジュールの `build_agent()` 呼び出しに引数を渡す小さな変更が必要です。

## first_agent.py: 最小の Agent

`src/agents_sampler/first_agent.py` は最もシンプルな例です。

```python
from agents import Agent, Runner
```

定義される Agent は次の通りです。

- `name`: `Concise tutor`
- `instructions`: 3 文以内で明確に答える
- `model`: デフォルトは `gpt-5.5`

`run_demo(prompt)` は `Runner.run(...)` を呼び、`result.final_output` を文字列として返します。

このファイルで確認すべきことは、SDK の最小構成です。

- `Agent(...)` でエージェントを作る
- `Runner.run(agent, prompt, run_config=...)` で実行する
- `result.final_output` を取り出す

## structured_extractor.py: Pydantic structured output

`src/agents_sampler/structured_extractor.py` は、自然文から予定情報を抽出して Pydantic モデルにする例です。

Agent 定義では `output_type=CalendarEvent` を指定しています。

```python
Agent(
    name="Calendar extractor",
    instructions="Extract one calendar event from the user's message.",
    model=model,
    output_type=CalendarEvent,
)
```

`CalendarEvent` は `models.py` にあります。

```python
class CalendarEvent(BaseModel):
    title: str
    date: str
    attendees: list[str] = Field(default_factory=list)
    location: str | None = None
```

この構成により、Agent の最終出力は通常の自由文ではなく、`CalendarEvent` のスキーマに沿った構造化データになります。

`extract_event(text)` では次のように検証しています。

```python
return CalendarEvent.model_validate(result.final_output)
```

SDK が返した `final_output` を Pydantic 側でも検証し直しているため、呼び出し側は `CalendarEvent` として扱えます。

## function_tool_demo.py: @function_tool

`src/agents_sampler/function_tool_demo.py` は、Agent から Python 関数を tool として呼ばせる例です。

まず、決定的に返せるローカルデータがあります。

```python
LOOKUP = {
    "starter": "Best for teams trying their first internal copilot.",
    "pro": "Best for teams automating recurring workflows.",
    "enterprise": "Best for governed multi-agent deployments.",
}
```

次に `@function_tool` で通常の Python 関数を SDK tool として公開しています。

```python
@function_tool
def get_plan_note(plan: str) -> str:
    """Return a short note for a named product plan: starter, pro, or enterprise."""
    return LOOKUP.get(plan.lower(), "Unknown plan.")
```

Agent には `tools=[get_plan_note]` を渡します。

```python
Agent(
    name="Plan helper",
    instructions="Use get_plan_note when the user asks about a product plan.",
    model=model,
    tools=[get_plan_note],
)
```

ここで重要なのは、実際に product plan の説明を返す deterministic な処理は Python 側にあることです。モデルは「どの tool をいつ呼ぶか」を判断し、tool の実行結果を使って最終回答を作ります。

この実装の `answer_plan_question(question)` は `final_output` だけを返します。SDK の tool call や tool result を詳しく見たい場合は、`Runner.run(...)` の戻り値である `result.new_items` を追加で表示すると確認できます。

## guardrail_demo.py: 入力 guardrail

`src/agents_sampler/guardrail_demo.py` は、質問がラボの対象領域に入っているかを実行前に判定する例です。

判定ロジックは通常の Python 関数として分離されています。

```python
def classify_domain(text: str) -> DomainCheck:
    allowed_terms = {"agent", "agents", "tool", "tools", "handoff", "guardrail", "session"}
    lowered = text.lower()
    allowed = any(term in lowered for term in allowed_terms)
    return DomainCheck(
        allowed=allowed,
        reason="OpenAI Agents domain question." if allowed else "Outside the lab domain.",
    )
```

`DomainCheck` は `models.py` の Pydantic モデルです。

```python
class DomainCheck(BaseModel):
    allowed: bool
    reason: str
```

SDK の guardrail として公開する部分は `@input_guardrail` です。

```python
@input_guardrail
async def agents_domain_guardrail(
    ctx: RunContextWrapper[None],
    agent: Agent,
    input: str | list,
) -> GuardrailFunctionOutput:
    text = input if isinstance(input, str) else " ".join(str(item) for item in input)
    check = classify_domain(text)
    return GuardrailFunctionOutput(output_info=check, tripwire_triggered=not check.allowed)
```

`tripwire_triggered=True` になると、Agent の通常実行は止められます。このサンプルでは「OpenAI Agents SDK の範囲外の質問」を止める作りです。

Agent には次のように guardrail を渡します。

```python
Agent(
    name="Agents domain tutor",
    instructions="Answer only questions about the OpenAI Agents SDK.",
    model=model,
    input_guardrails=[agents_domain_guardrail],
)
```

この例で大事なのは、ドメイン判定そのものはモデル任せではなく、テスト可能な Python 関数 `classify_domain()` として実装されている点です。

## session_demo.py: SQLiteSession による会話履歴

`src/agents_sampler/session_demo.py` は、SDK の `SQLiteSession` を使って会話の文脈を保持する例です。

```python
from agents import Agent, Runner, SQLiteSession
```

Agent 自体は通常の Agent です。

```python
Agent(
    name="Preference assistant",
    instructions="Remember the user's preferences across turns when a session is provided.",
    model=model,
)
```

session は次の関数で作ります。

```python
def build_session(session_id: str, db_path: Path | str = ":memory:") -> SQLiteSession:
    return SQLiteSession(session_id, db_path=db_path)
```

デフォルトの `db_path=":memory:"` は、プロセス内だけで使うインメモリ SQLite です。永続化したい場合は `tmp/sessions.db` のようなファイルパスを渡します。

Agent 実行時には `session=session` を渡します。

```python
result = await Runner.run(
    build_agent(),
    question,
    session=session,
    run_config=build_run_config(),
)
```

`run_reference.py` の `session` デモでは、同じ session を 2 回の質問で使います。

1. `Remember that I prefer short answers.`
2. `What answer style do I prefer?`

同じ session を渡すため、2 回目の実行では 1 回目の会話履歴を参照できます。

## models.py: ローカルで検証できる型

`src/agents_sampler/models.py` には、SDK と組み合わせて使う Pydantic モデルがあります。

- `CalendarEvent`: structured output の最終出力型
- `DomainCheck`: guardrail の判定結果

これらはモデル API を呼ばなくてもローカルテストできます。教材としては「LLM が関わる部分」と「Python だけで検証できる契約」を分けるために重要です。

## tests: API なしで確認する範囲

`reference-solution/tests/test_sampler_contract.py` は、OpenAI API を呼ばずに動くテストです。

確認している内容は次の通りです。

- `CalendarEvent` の Pydantic schema が使えること
- `LOOKUP` が deterministic な tool 用データであること
- structured extractor と tool demo の `build_agent()` が本物の SDK `Agent` を返すこと
- tool Agent に tool が 1 つ登録されていること
- `classify_domain()` が許可/拒否を判定できること
- `SQLiteSession` を構築できること
- `build_run_config()` が期待する trace 情報を持つこと

`test_openai_integration.py` は API-backed smoke test です。`OPENAI_API_KEY` がない場合は skip されます。`REQUIRE_OPENAI_API=1` を設定すると、API キーがない場合に skip ではなく fail します。

## 実行方法

作業ディレクトリを reference solution に移動します。

```bash
cd lab-01-agents-sdk-sampler/reference-solution
```

API-backed デモを動かすには `OPENAI_API_KEY` が必要です。

```bash
export OPENAI_API_KEY="sk-..."
```

最小 Agent を実行します。

```bash
uv run python run_reference.py first-agent
```

structured output を実行します。

```bash
uv run python run_reference.py structured
```

function tool を実行します。

```bash
uv run python run_reference.py tool
```

guardrail を実行します。

```bash
uv run python run_reference.py guardrail
```

session memory を実行します。

```bash
uv run python run_reference.py session
```

任意の prompt を渡す場合は `--prompt` を使います。

```bash
uv run python run_reference.py first-agent --prompt "Explain Runner.run in one sentence."
```

guardrail の拒否動作を確認する例です。

```bash
uv run python run_reference.py guardrail --prompt "What is the best pizza dough?"
```

この質問は `agent`、`tool`、`handoff`、`guardrail`、`session` などの許可語を含まないため、`classify_domain()` では拒否されます。

## テスト方法

ローカルテストは API キーなしで実行できます。すでにシェルに `OPENAI_API_KEY` が設定されている場合は、API-backed smoke test も実行されるため、ローカル契約だけを確認したい場合は `OPENAI_API_KEY` を外して実行します。

```bash
cd lab-01-agents-sdk-sampler/reference-solution
env -u OPENAI_API_KEY uv run --with pytest pytest -q
```

API キーがない場合、API-backed smoke test は skip されます。API 呼び出しも必須で検証したい場合は、次のようにします。

```bash
export OPENAI_API_KEY="sk-..."
export REQUIRE_OPENAI_API=1
uv run --with pytest pytest -q
```

## コードを読む順番

初学者が読む場合は、次の順番が分かりやすいです。

1. `pyproject.toml` で依存関係を見る。
2. `run_config.py` で共通の `RunConfig` を見る。
3. `first_agent.py` で `Agent` と `Runner.run` の最小形を見る。
4. `structured_extractor.py` と `models.py` で `output_type` を見る。
5. `function_tool_demo.py` で `@function_tool` と `tools=[...]` を見る。
6. `guardrail_demo.py` で `@input_guardrail` と `GuardrailFunctionOutput` を見る。
7. `session_demo.py` で `SQLiteSession` と会話履歴を見る。
8. `run_reference.py` で CLI から各デモがどう呼ばれるかを見る。
9. `tests/` で API なしに検証している契約を見る。

## このラボで押さえる SDK の見方

このラボでは、Agent を「モデルに渡す指示と能力の定義」、Runner を「Agent を実行する入口」、tools や guardrails を「モデル実行の周辺に置く deterministic な Python 境界」として見ると理解しやすくなります。

特に重要な分離は次の通りです。

- モデルが生成する部分: 自然文回答、tool を呼ぶ判断、structured output の値
- Python が決定的に処理する部分: tool の lookup、domain 判定、Pydantic validation、session 作成、RunConfig 作成
- SDK が管理する部分: `Runner.run` の実行、`final_output`、`new_items`、tool call、guardrail tripwire、session-backed history、tracing

この分離を意識すると、どこをローカルテストでき、どこが API-backed demo になるかが明確になります。
