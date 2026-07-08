
# 01

`lab-01-agents-sdk-sampler/`は
Udemyの`Build AI agents with the OpenAI Agents SDK and OpenAI Codex`
のサンプルプログラムです。

uv、Pythonを使って、`lab-01-agents-sdk-sampler/reference-solution/run_reference.py`
でAgentを起動するようです。

プログラム構造、Agent、モデル、SDK、関数などを意識したコードの解説や使い方を、`lab-01-agents-sdk-sampler/`から解析して、
`lab-01-agents-sdk-sampler/explanation.md`
に記載してください。

# 02

OPENAI_API_KEYを持っています。今は、プロジェクトルートに`.env`にあります。
`lab-01-agents-sdk-sampler`を動かすには、`.env`をどこに配置すればよいですか？

---
今の実装のままだと、`.env` をどこに置いても自動では読まれません。
lab-01-agents-sdk-sampler/reference-solution/run_reference.py は os.getenv("OPENAI_API_KEY") だけを見ていて、python-dotenv の load_dotenv() を呼んでいないためです。
一番安全な実行方法は、プロジェクトルートの .env をシェルに読み込んでから実行することです。
```
cd /Users/aa003103/PycharmProjects/mastering-openai-agents
set -a
source .env
set +a

cd lab-01-agents-sdk-sampler/reference-solution
uv run python run_reference.py first-agent
```
つまり、.env は今のままプロジェクトルートに置いて問題ありません。ただし、実行前に source .env で環境変数として読み込む必要があります。
もし source .env なしで動かしたいなら、run_reference.py に次を追加する形になります。
from dotenv import load_dotenv

load_dotenv()
その場合は reference-solution/.env に置くか、load_dotenv("../../.env") のようにプロジェクトルートの .env を明示的に読む必要があります。

# 03
`lab-01-agents-sdk-sampler/reference-solution/src/agents_sampler/first_agent.py`の
```
from agents import Agent, Runner
```
のagentはなんですか？

---
agents は、このリポジトリ内のフォルダではなく、OpenAI Agents SDK の Python モジュール名です。
pyproject.toml にあるこの依存関係で入ります。
dependencies = ["openai-agents>=0.17.0", ...]
Python では、配布パッケージ名は openai-agents ですが、import するときの名前は agents です。
```
from agents import Agent, Runner
```
意味はこうです。
```
Agent   # OpenAI Agents SDK の Agent クラス
Runner  # Agent を実行するための SDK クラス
```
このファイルでは、
```
Agent(
    name="Concise tutor",
    instructions="Answer clearly in three sentences or fewer.",
    model="gpt-5.5",
)
```
で Agent を定義し、
```
await Runner.run(...)
```
でその Agent を実行しています。
確認するなら以下です。
```
cd lab-01-agents-sdk-sampler/reference-solution
uv run python -c "import agents; print(agents.__file__)"
```
つまり agents は agents_sampler とは別物で、OpenAI Agents SDK が提供している外部ライブラリです。

# 04

`lab-01-agents-sdk-sampler/reference-solution/run_reference.py`の
```
asyncio.run(main())
```
でmain()をXXXして、 main()の中で
```
await run_demo(prompt)
```
を呼び出して、 run_demoの中で、
```
await Runner.run()
```
してるということは、非同期呼び出しの中で、更に非同期呼び出ししてるということですか？
なぜこのようなやり方をしてるのですか？

---

はい。正確には「非同期関数の中で、別の非同期関数を await している」です。
流れはこうです。
```
通常の Python 実行
  ↓
asyncio.run(main())
  ↓
main() の中で await run_demo(prompt)
  ↓
run_demo() の中で await Runner.run(...)
  ↓
OpenAI API 呼び出しなどが完了するまで待つ
  ↓
final_output を返す
```
重要なのは、asyncio.run() は一番外側に 1 回だけです。内側では新しいイベントループを作っているわけではなく、同じ非同期実行の流れの中で await をつないでいます。
Runner.run(...) が非同期なのは、Agent 実行では OpenAI API へのネットワーク通信が発生するからです。ネットワーク待ちの間、Python プログラム全体をブロックせずに済むように SDK は async API になっています。
このサンプルは CLI なので同時に他の処理はあまりしていませんが、同じ SDK は Web サーバー、複数 Agent の並行実行、async tool、streaming などでも使われます。そのため最初から、
result = await Runner.run(...)
という形になっています。
短く言うと、このコードは「非同期呼び出しを入れ子にしている」というより、main -> run_demo -> Runner.run まで await のチェーンでつないでいる、という理解が正確です。

---

Runner.run(...)では、通信が発生するから非同期にするのは理解できますが、
run_demo()で非同期にする意味がわかりません。

---

はい、その疑問は正しいです。
run_demo() が非同期である一番の理由は、中で await Runner.run(...) を呼んでいるからです。
Python では await は async def の中でしか使えません。

```
async def run_demo(prompt: str) -> str:
    result = await Runner.run(...)
    return str(result.final_output)
```
なので、もし run_demo() を普通の関数にすると、これは書けません。
```
def run_demo(prompt: str) -> str:
    result = await Runner.run(...)  # これは構文エラー
```
run_demo() 自体が通信しているというより、通信する Runner.run() を待つために、
run_demo も async にする必要があるということです。

別の書き方もできます。例えば run_demo() を消して、main() に直接書いても動きます。
```
async def main() -> None:
    prompt = "Explain what an OpenAI Agent is in two sentences."
    result = await Runner.run(build_agent(), prompt, run_config=build_run_config())
    print(result.final_output)
```
ただ、このラボでは run_demo() を分けることで、
```
print(await run_demo(prompt))
```
のように、CLI 側は「デモを実行して文字列をもらう」だけにしています。
つまり役割分担はこうです。

```
main()
  CLI引数を読む、どのデモを動かすか決める

run_demo()
  Agentを作る、Runner.runを呼ぶ、final_outputだけ返す

Runner.run()
  SDKとしてAgentを実行し、OpenAI API通信などを行う
```

同期関数として包むことも可能ですが、ライブラリ的にはあまり使い勝手がよくありません。
```
def run_demo_sync(prompt: str) -> str:
    return asyncio.run(run_demo(prompt))
```
これは CLI では使えますが、すでにイベントループが動いている環境、
たとえば Jupyter、FastAPI、async なアプリ内では asyncio.run() を入れ子にできず問題になります。
なので、このサンプルでは自然に、
```
一番外側だけ asyncio.run(main())
中では await でつなぐ
```
という構造にしています。