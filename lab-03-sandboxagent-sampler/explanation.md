# Lab 03 SandboxAgent Sampler 解説

この Lab は、OpenAI Agents SDK の `SandboxAgent` を使って、ファイルを持つ作業環境を Agent に渡し、調査、テスト実行、バグ修正、Skill 利用、Memory、再開可能な sandbox state を体験するサンプルです。

通常の `Agent` が会話、ツール、handoff、構造化出力などを中心に扱うのに対して、`SandboxAgent` は「作業ディレクトリを持つ Agent」です。この Lab では、壊れた小さな calculator repo を sandbox 内の `repo/` に配置し、Agent に `AGENTS.md` を読ませ、テストを走らせ、最小修正を行わせます。

## 全体構造

```text
lab-03-sandboxagent-sampler/
  lab-brief.md
  prompt-pack.md
  explanation.md
  reference-solution/
    README.md
    BUILD-LOG.md
    run_reference.py
    run_memory_smoke.py
    buggy-calculator/
      AGENTS.md
      calculator.py
      tests/test_calculator.py
    memories/
      MEMORY.md
      memory_summary.md
    skills/
      INDEX.md
      debug-failing-tests/SKILL.md
    src/sandbox_sampler/
      build_agent.py
      run_sandbox_demo.py
      run_memory_smoke.py
      workspace_export.py
    tests/
      test_sandbox_contract.py
      test_openai_integration.py
```

主要コードは `reference-solution/src/sandbox_sampler/` にあります。

- [run_reference.py](reference-solution/run_reference.py): reference solution 直下から実行できる講座用 entrypoint。実処理は `sandbox_sampler.run_sandbox_demo.main()` に委譲する。
- [build_agent.py](reference-solution/src/sandbox_sampler/build_agent.py): `SandboxAgent`、manifest、capability、`RunConfig` を作る。
- [run_sandbox_demo.py](reference-solution/src/sandbox_sampler/run_sandbox_demo.py): 実際に UnixLocal sandbox を作り、`Runner.run_streamed` または `Runner.run` で Agent を実行する。
- [run_memory_smoke.py](reference-solution/src/sandbox_sampler/run_memory_smoke.py): Memory と sandbox state の再開を短く確認する。
- [workspace_export.py](reference-solution/src/sandbox_sampler/workspace_export.py): sandbox の最終 workspace を `artifacts/` に書き出す。
- [tests/test_sandbox_contract.py](reference-solution/tests/test_sandbox_contract.py): API を呼ばずに SDK オブジェクトの構成を検証する。

## Entry point の関係

[run_reference.py](reference-solution/run_reference.py) は、この Lab の本体実装ではなく、reference solution 共通の実行口です。

```python
from sandbox_sampler.run_sandbox_demo import main

if __name__ == "__main__":
    try:
        main()
    except RuntimeError as exc:
        raise SystemExit(str(exc)) from exc
```

つまり、`run_reference.py` 自体は `SandboxAgent` や `RunConfig` を直接組み立てません。実際の処理は [run_sandbox_demo.py](reference-solution/src/sandbox_sampler/run_sandbox_demo.py) の `main()`、`run_demo_streamed()`、`run_demo()` にあります。

このファイルがある理由は、各 Lab の reference solution に「まず実行するファイル」として `run_reference.py` を置くためです。Lab 03 では次の 2 つはほぼ同じ入口です。

```bash
uv run python run_reference.py
uv run python -m sandbox_sampler.run_sandbox_demo
```

`run_reference.py` はテストからは直接呼ばれていません。そのため内部参照だけを見ると未使用に見えますが、受講者が reference solution 直下から demo を起動するための wrapper と考えるのが正確です。

## サンプル repo

Agent が作業する対象は [buggy-calculator](reference-solution/buggy-calculator/) です。

[AGENTS.md](reference-solution/buggy-calculator/AGENTS.md) には、テストコマンドと作業ルールが書かれています。

```text
python -m pytest -q
```

ルールは、失敗を再現してから編集すること、最小修正にすること、修正後に memory を更新することです。

[calculator.py](reference-solution/buggy-calculator/calculator.py) のバグは `divide(1, 0)` が `ZeroDivisionError` を送出せず、`0.0` を返してしまう点です。

```python
def divide(a: float, b: float) -> float:
    if b == 0:
        return 0.0
    return a / b
```

[tests/test_calculator.py](reference-solution/buggy-calculator/tests/test_calculator.py) は `divide(1, 0)` が `ZeroDivisionError` を送出することを期待します。Agent は sandbox 内でテストを実行し、この失敗から最小修正を判断します。

## Agent の定義

`SandboxAgent` は [build_agent.py](reference-solution/src/sandbox_sampler/build_agent.py) の `build_sandbox_agent()` で作られます。

```python
def build_sandbox_agent(model: str = DEFAULT_SANDBOX_MODEL) -> SandboxAgent:
    return SandboxAgent(
        name="Sandbox calculator fixer",
        instructions=(...),
        model=model,
        default_manifest=build_manifest(),
        capabilities=[
            Filesystem(),
            Shell(),
            Skills(from_=_directory(ROOT / "skills")),
            build_memory_capability(model=model),
        ],
    )
```

この Lab の Agent は通常の `Agent` ではなく `SandboxAgent` です。理由は、モデルにテキストで回答させるだけではなく、sandbox workspace のファイルを読み書きし、shell でテストを実行し、Skill と Memory を利用させるためです。

`instructions` は次の流れを Agent に指示します。

1. workspace を調査する。
2. `repo/AGENTS.md` を読む。
3. `repo/` でテストを実行する。
4. `debug-failing-tests` Skill を使う。
5. durable memory を更新する。
6. テストが通ったら tool 使用を止めて最終要約を返す。

最後の「テストが通ったら止める」指示は重要です。SandboxAgent はファイル操作や shell 実行を続けられるため、完了条件を明示しないと余計な tool call で `max_turns` に達しやすくなります。

## モデル設定

デフォルトモデルは [build_agent.py](reference-solution/src/sandbox_sampler/build_agent.py) の `DEFAULT_SANDBOX_MODEL` で定義されています。

```python
DEFAULT_SANDBOX_MODEL = "gpt-5.4-mini"
```

実行時には [run_sandbox_demo.py](reference-solution/src/sandbox_sampler/run_sandbox_demo.py) の CLI 引数で変更できます。

```bash
OPENAI_API_KEY=... uv run python -m sandbox_sampler.run_sandbox_demo --model gpt-5.4-mini
```

また、`OPENAI_SANDBOX_MODEL` 環境変数でも上書きできます。

```bash
OPENAI_SANDBOX_MODEL=gpt-5.4-mini \
OPENAI_API_KEY=... \
uv run python -m sandbox_sampler.run_sandbox_demo
```

## Manifest

`build_manifest()` は sandbox に初期配置するファイル構造を作ります。

```python
def build_manifest() -> Manifest:
    return Manifest(
        entries={
            "repo": _directory(ROOT / "buggy-calculator"),
            "memories": _directory(ROOT / "memories"),
        },
    )
```

この Lab の重要ポイントは、manifest の destination path が `repo` と `memories` のような相対パスであることです。`/workspace` のような絶対パスには mount しません。

`_directory()` と `_file()` はローカルファイルを SDK の synthetic `Dir` / `File` entry に変換します。

```python
def _file(path: Path) -> File:
    return File(content=path.read_bytes())

def _directory(path: Path) -> Dir:
    children = {
        child.name: _directory(child) if child.is_dir() else _file(child)
        for child in sorted(path.iterdir())
        if child.name not in {"__pycache__", ".pytest_cache"}
    }
    return Dir(children=children)
```

`LocalDir` ではなく `Dir` / `File` を使うことで、macOS の権限が厳しいフォルダ配下でも、必要な小さな repo だけを sandbox に投入できます。

## Capability

`SandboxAgent` に渡している capability は 4 つです。

```python
capabilities=[
    Filesystem(),
    Shell(),
    Skills(from_=_directory(ROOT / "skills")),
    build_memory_capability(model=model),
]
```

`Filesystem()` は sandbox 内のファイル読み書きを可能にします。Agent は `repo/AGENTS.md`、`repo/calculator.py`、`repo/tests/test_calculator.py` を読んだり、修正を書き込んだりできます。

`Shell()` は sandbox 内でコマンドを実行するための capability です。この Lab では `python -m pytest -q` を実行して失敗を再現し、修正後に再実行します。

`Skills(...)` は [skills](reference-solution/skills/) を sandbox に渡します。この Lab の Skill は [debug-failing-tests/SKILL.md](reference-solution/skills/debug-failing-tests/SKILL.md) で、失敗するテストの再現、関連する最小ファイルの確認、最小修正、再テスト、要約の順番を Agent に教えます。

`Memory()` は sandbox workspace 内の durable memory を読み書きする capability です。設定は `build_memory_capability()` で作られます。

```python
Memory(
    layout=MemoryLayoutConfig(memories_dir="memories", sessions_dir="sessions"),
    read=MemoryReadConfig(live_update=True),
    generate=MemoryGenerateConfig(
        phase_one_model=model,
        phase_two_model=model,
        extra_prompt=MEMORY_EXTRA_PROMPT,
    ),
)
```

`memories/` には [MEMORY.md](reference-solution/memories/MEMORY.md) と [memory_summary.md](reference-solution/memories/memory_summary.md) が seed されています。Agent が学習するのはモデルの重みではなく、sandbox workspace に残る durable note です。

## RunConfig と SandboxRunConfig

この Lab では sandbox runtime を `RunConfig(sandbox=SandboxRunConfig(...))` で指定します。

`build_unix_local_sandbox_run_config()` は、SDK に UnixLocal sandbox の作成まで任せる構成です。

```python
return RunConfig(
    workflow_name="lab-03-sandboxagent-unix-local",
    sandbox=SandboxRunConfig(
        client=UnixLocalSandboxClient(),
        options=UnixLocalSandboxClientOptions(),
        manifest=build_manifest(),
    ),
)
```

一方、demo runner では `UnixLocalSandboxClient.create(...)` で明示的に sandbox session を作成し、その session を `build_run_config_for_session()` に渡します。

```python
return RunConfig(
    workflow_name="lab-03-sandboxagent-unix-local-live-session",
    trace_metadata={
        "course": "mastering-openai-agents",
        "lab": "lab-03",
        "workspace_entry": "repo",
        "memory_dir": "memories",
    },
    sandbox=SandboxRunConfig(session=session),
)
```

<font color="Red">**demo runner が live session を使う理由は、実行後に sandbox を閉じて Memory 生成を flush し、最終 workspace を export し、その後で一時 workspace を削除するためです。**</font>

## 実行フロー

通常の streamed demo は [run_sandbox_demo.py](reference-solution/src/sandbox_sampler/run_sandbox_demo.py) の `run_demo_streamed()` です。

大まかな流れは次の通りです。

1. `OPENAI_API_KEY` がなければ実行せず、skip メッセージを出す。
2. `UnixLocalSandboxClient()` を作る。
3. `client.create(...)` で UnixLocal sandbox session を作る。
4. `Runner.run_streamed(...)` に `SandboxAgent`、prompt、`RunConfig`、`max_turns` を渡す。
5. stream event から model text、tool call、tool arguments、tool output を表示する。
6. 成功しても失敗しても `finally` で `close_export_delete()` を呼ぶ。
7. sandbox を close して memory を flush し、workspace を `artifacts/latest-workspace` に export し、一時 sandbox を削除する。

非 streamed 実行では `run_demo()` が `Runner.run(...)` を使います。

```python
result = await Runner.run(
    build_sandbox_agent(model=model),
    DEMO_PROMPT,
    run_config=build_run_config_for_session(sandbox),
    max_turns=max_turns,
)
```

streamed 実行では `Runner.run_streamed(...)` を使います。

```python
result = Runner.run_streamed(
    build_sandbox_agent(model=model),
    DEMO_PROMPT,
    run_config=build_run_config_for_session(sandbox),
    max_turns=max_turns,
)
```

`Runner.run_streamed(...)` の戻り値から `stream_events()` を読み、次のような情報を CLI に出します。

- `agent_updated_stream_event`: 現在の Agent 名。
- `raw_response_event` の `ResponseTextDeltaEvent`: モデルのテキスト差分。
- `raw_response_event` の `ResponseFunctionCallArgumentsDeltaEvent`: tool call 引数の差分。
- `run_item_stream_event` の `tool_call_item`: tool call の開始。
- `run_item_stream_event` の `tool_call_output_item`: tool 実行結果。
- `run_item_stream_event` の `message_output_item`: メッセージ生成完了。

この表示により、Agent がどの順番でファイルを読み、shell を実行し、修正しているかを講座中に観察できます。

## 関数別の役割

`build_agent.py` の関数:

- `_file(path)`: ローカルファイルを SDK の `File(content=...)` に変換する。
- `_directory(path)`: ローカルディレクトリを再帰的に SDK の `Dir(children=...)` に変換する。
- `build_manifest()`: `repo/` と `memories/` を sandbox に配置する manifest を作る。
- `build_memory_capability(model)`: Memory layout、read、generate 設定を作る。
- `build_sandbox_agent(model)`: `SandboxAgent` 本体を作る。
- `build_unix_local_sandbox_run_config()`: UnixLocal client と manifest を持つ `RunConfig` を作る。
- `build_run_config_for_session(session)`: 既存 session を使う `RunConfig` を作る。

`run_sandbox_demo.py` の関数:

- `close_export_delete(client, sandbox, export_dir)`: sandbox を close、workspace を export、一時 sandbox を削除する。
- `run_demo(...)`: `Runner.run(...)` による非 streamed 実行。
- `run_demo_streamed(...)`: `Runner.run_streamed(...)` による streamed 実行。
- `_tool_call_name(item)`: stream event から tool 名を取り出す。
- `_format_tool_call_arguments(item)`: tool call 引数 JSON を読みやすく整形する。
- `_shorten(value)`: 長い tool output を CLI 表示用に短縮する。
- `main(argv)`: CLI 引数を解釈し、API key の有無を確認して実行モードを選ぶ。

`workspace_export.py` の関数:

- `export_workspace(session, output_dir)`: `session.persist_workspace()` で取得した archive を展開し、最終 workspace を `artifacts/` に保存する。

`run_memory_smoke.py` の関数:

- `main_async()`: Memory note を書く 1 回目の run、session state の serialize/resume、Memory note を読む 2 回目の run を実行する。
- `main()`: `asyncio.run(main_async())` で async 処理を起動する。

## Function tool との違い

この Lab には、講座でよく使う `@function_tool` で定義した独自 Python 関数ツールはありません。

代わりに、`SandboxAgent` の capability が SDK 側の tool surface を提供します。

- ファイル操作は `Filesystem()`。
- コマンド実行は `Shell()`。
- Skill 読み込みは `Skills(...)`。
- durable memory は `Memory()`。

<font color="Red">**つまり、Agent が呼び出す tool は「自作関数」ではなく、sandbox workspace を操作するための SDK 組み込み capability から生まれます。**</font>

## Memory と再開

この Lab では、会話履歴としての session memory と、sandbox workspace に残る durable memory を分けて考えます。

`Memory()` capability が扱う durable memory は `memories/` にあります。これは sandbox workspace に存在するファイルで、Agent が repo convention や修正結果を次回以降に参照できるようにするためのものです。

[run_memory_smoke.py](reference-solution/src/sandbox_sampler/run_memory_smoke.py) は Memory の最小確認用です。

1 回目の run では `memories/MEMORY.md` と `memories/memory_summary.md` に note を書かせます。

2 回目の run では、`client.serialize_session_state(...)` と `client.resume(...)` で sandbox state を再開し、note が読めることを確認します。

```python
frozen_state = client.deserialize_session_state(
    client.serialize_session_state(sandbox.state)
)
resumed = await client.resume(frozen_state)
```

Memory 生成は sandbox session の close 時に flush されるため、demo runner は実行終了時に明示的に `sandbox.aclose()` を呼びます。

## テストの見方

[test_sandbox_contract.py](reference-solution/tests/test_sandbox_contract.py) は API を呼ばずに次を検証します。

- manifest に `repo` が mount される。
- manifest に `memories` が seed される。
- `SandboxAgent` が `filesystem`、`shell`、`skills`、`memory` capability を持つ。
- `RunConfig` に `SandboxRunConfig`、`UnixLocalSandboxClient`、`UnixLocalSandboxClientOptions`、manifest が設定される。
- Memory layout が `memories` / `sessions` になっている。
- demo が `OPENAI_API_KEY` なしで skip する。
- `MaxTurnsExceeded` 時にも close/export/delete の cleanup path がある。

[test_openai_integration.py](reference-solution/tests/test_openai_integration.py) は実際に OpenAI API を呼ぶ統合テストです。`OPENAI_API_KEY` がない場合は skip されます。`REQUIRE_OPENAI_API=1` を設定すると、API key がない場合に fail させられます。

## 実行方法

作業ディレクトリを reference solution に移動します。

```bash
cd lab-03-sandboxagent-sampler/reference-solution
```

ローカルテストを実行します。これは通常、API key なしで実行できます。

```bash
uv run --extra dev pytest
```

SandboxAgent demo を実行します。`OPENAI_API_KEY` がない場合は skip されます。

```bash
uv run python run_reference.py
```

同じ demo は module entrypoint からも実行できます。

```bash
uv run python -m sandbox_sampler.run_sandbox_demo
```

API-backed demo として実際に Agent を動かす場合は、API key を設定します。

```bash
OPENAI_API_KEY=... uv run python -m sandbox_sampler.run_sandbox_demo --max-turns 30
```

stream 表示を使わず、最終結果だけを見たい場合は `--no-stream` を使います。

```bash
OPENAI_API_KEY=... uv run python -m sandbox_sampler.run_sandbox_demo --no-stream --max-turns 30
```

Memory smoke runner は、calculator の修正タスクを省略して Memory と resume だけを確認します。

```bash
OPENAI_API_KEY=... uv run python run_memory_smoke.py
cat artifacts/memory-smoke-workspace/memories/MEMORY.md
cat artifacts/memory-smoke-workspace/memories/memory_summary.md
```

## 学習ポイント

この Lab で見るべき SDK surface は次の通りです。

- `SandboxAgent`: workspace-native な Agent。
- `Runner.run(...)`: 非 streamed 実行。
- `Runner.run_streamed(...)`: streamed 実行。
- `RunConfig`: run 単位の設定。
- `SandboxRunConfig`: sandbox runtime の設定。
- `UnixLocalSandboxClient`: ローカル Unix sandbox 実行。
- `UnixLocalSandboxClientOptions`: UnixLocal sandbox の option。
- `Manifest`: sandbox に配置する初期ファイル構造。
- `Dir` / `File`: synthetic manifest entry。
- `Filesystem` / `Shell` / `Skills` / `Memory`: SandboxAgent capability。
- `LocalSnapshotSpec`: sandbox snapshot の保存先。
- `MaxTurnsExceeded`: turn 数上限に達したときの例外。

実装上の注意点は次の通りです。

- manifest の mount 先は `repo` や `memories` のような相対パスにする。
- 小さな lab repo では `LocalDir` より synthetic `Dir` / `File` が安定する。
- `SandboxAgent` の default manifest と capability は Agent 側に置く。
- UnixLocal runtime や live session は `RunConfig(sandbox=SandboxRunConfig(...))` に置く。
- API-backed demo は `OPENAI_API_KEY` を必要とする。
- ローカルテストは API call なしで SDK object contract を検証する。
- sandbox close 後に Memory が flush されるため、cleanup と export の順序が重要。
