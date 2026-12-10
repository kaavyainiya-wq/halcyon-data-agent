# Halcyon Air Data Agent code guide

## What this agent does

You can ask questions about a fictional airline in a chat window. The agent looks up flights, routes, and comments, and can work out numbers like the average share of seats filled on a route. The chat shows you the answer and the steps the agent took.

## Every file in the repo

| File | Layer | What it does | Built in stage |
|---|---|---|---|
| `.agents/skills/explain-code/SKILL.md` | Workshop | Defines the sections and code excerpts for this guide. | Starter, used in 6 |
| `.agents/skills/preflight-check/SKILL.md` | Workshop | Lists the checks to run before publishing. | Starter |
| `.agents/skills/tutor/SKILL.md` | Workshop | Tells Codex how to explain code to a beginner. | Starter |
| `.agents/skills/workshop-stage/SKILL.md` | Workshop | Tells Codex how to build and check one stage. | Starter |
| `.agents/skills/workshop-stage/references/stage-1.md` | Workshop | Specifies the three table-reading tools. | Starter, used in 1 |
| `.agents/skills/workshop-stage/references/stage-2.md` | Workshop | Specifies the loop for tool use and drafting. | Starter, used in 2 |
| `.agents/skills/workshop-stage/references/stage-3.md` | Workshop | Specifies planning and table calculations. | Starter, used in 3 |
| `.agents/skills/workshop-stage/references/stage-4.md` | Workshop | Specifies sentiment prediction and its offline fallback. | Starter, used in 4 |
| `.agents/skills/workshop-stage/references/stage-5.md` | Workshop | Specifies the optional answer review and retry. | Starter, used in 5 |
| `.agents/skills/workshop-stage/references/stage-6.md` | Workshop | Specifies this guide and how to check it. | Starter, used in 6 |
| `.codex/hooks.json` | Workshop safety | Configures when Codex invokes the guard script. | Starter |
| `.codex/hooks/guard.py` | Workshop safety | Checks selected commands and edits against workshop rules. | Starter |
| `.env.example` | Configuration | Shows sample environment settings and placeholder values. | Starter |
| `.gitattributes` | Git | Lets Git detect and normalise text line endings. | Starter |
| `.gitignore` | Git | Keeps local secrets, caches, and editor files out of normal Git additions. | Starter |
| `AGENTS.md` | Workshop | Sets the repository rules and teaching style for Codex. | Starter |
| `HANDBOOK.md` | Workshop | Walks through setup, concepts, stages, and submission. | Starter |
| `README.md` | Project docs | Introduces the project and gives a quick start and file map. | Starter |
| `SETUP.md` | Workshop | Walks through preparing your laptop. | Starter |
| `app/__init__.py` | Python package | Empty marker for the `app` package. | Starter |
| `app/graph.py` | Agent | Runs planning, tool use, and answer steps. The optional judge is still a placeholder. | Starter, 2 and 3 here |
| `app/llm.py` | Model | Sends tool-enabled and structured requests through the OpenAI client. | Starter |
| `app/main.py` | Web server | Serves the chat and accepts questions at `/api/chat`. | Starter |
| `app/predict.py` | Prediction | Labels comments with Hugging Face or the keyword fallback. | Starter and 4 |
| `app/schemas.py` | Data shapes | Defines input, output, plan, verdict, and state fields with Pydantic. | Starter |
| `app/static/index.html` | Browser | Shows the chat, sends questions, and displays answers and traces. | Starter |
| `app/tools.py` | Tools | Loads tables, validates tool arguments, reads rows, calculates results, and summarises sentiment. | Starter, 1, 3, and 4 |
| `data/feedback.csv` | Data | Contains passenger comments linked to flights. | Starter |
| `data/flights.csv` | Data | Contains flight dates, passenger and seat counts, fares, fuel use, and delays. | Starter |
| `data/routes.csv` | Data | Lists routes, cities, distances, launch years, and aircraft. | Starter |
| `pyproject.toml` | Configuration | Lists the Python version, package dependencies, and pytest settings. | Starter |
| `submission-qr.png` | Workshop asset | Shows the QR code for the submission form. | Starter |
| `tests/test_stages.py` | Tests | Checks each stage with scripted replies in place of live language-model calls. | Starter |
| `uv.lock` | Configuration | Records the resolved package versions for repeatable setup. | Starter |
| `CODE_GUIDE.md` | Project docs | Maps the files and explains how a question moves through the code. | 6 |

## The journey of one question

1. You type “What is the average load factor for each route?” The browser’s `ask` function in `app/static/index.html` posts your message to `/api/chat`.
2. `chat` in `app/main.py` receives a validated `ChatRequest` and awaits `run_graph(request.message)`.
3. `run_graph` in `app/graph.py` creates an `AgentState` and calls `plan_node`. That function asks `llm.parse` for a `Plan` and adds it to the conversation with your question.
4. `act_node` sends the conversation and `tool_schemas()` to `llm.respond`. A suitable tool request is `compute` on `flights`, deriving `load_factor` as `passengers / seats` and taking its mean by `route`.
5. `run_tool` validates the request as `ComputeArgs` and calls `compute`. The tool averages the per-flight ratios separately for each route and returns them as numbers, such as `0.8853` for SIN–BKK.
6. `act_node` adds the tool result to the conversation. When the model replies in plain text, it saves that draft and moves to `judge_node`. In this checkout the optional judge logs that it was skipped, and `answer_node` copies the draft to the final answer.
7. `chat` returns a `ChatResponse` with the answer and execution details. The browser’s `ask` displays the answer, and `renderTrace` builds **How I got this answer**.

## Key workflows with code

### Tools and their schemas

`app/tools.py` · `TOOLS`

```python
TOOLS: dict[str, Tool] = {
    t.name: t
    for t in [
        Tool(name="list_tables", description="List every table in the Halcyon Air catalogue.", args_model=ListTablesArgs, fn=list_tables),
        Tool(name="describe_table", description="Get column names, types and example values for one table.", args_model=DescribeTableArgs, fn=describe_table),
        Tool(name="read_rows", description="Read rows from a table, with optional filters.", args_model=ReadRowsArgs, fn=read_rows),
        Tool(name="compute", description="Do arithmetic feature engineering on rows in memory, then aggregate (mean, sum, min, max, count), optionally grouped.", args_model=ComputeArgs, fn=compute),
        Tool(name="predict_sentiment", description="Predict POSITIVE or NEGATIVE sentiment for passenger feedback comments with a Hugging Face model, and count the labels.", args_model=PredictSentimentArgs, fn=predict_sentiment),
    ]
}
```

`app/tools.py` · `tool_schemas`

```python
def tool_schemas() -> list[dict]:
    """The tool list in the format the OpenAI Responses API expects."""
    return [
        {
            "type": "function",
            "name": t.name,
            "description": t.description,
            "parameters": _inline_refs(t.args_model.model_json_schema()),
        }
        for t in TOOLS.values()
    ]
```

`app/tools.py` · `run_tool`

```python
def run_tool(name: str, raw_arguments: str) -> dict:
    """Validate the LLM's arguments with Pydantic, run the tool, and never crash the agent."""
    if name not in TOOLS:
        return {"error": f"Unknown tool '{name}'"}
    tool = TOOLS[name]
    try:
        args = tool.args_model.model_validate(json.loads(raw_arguments or "{}"))
        return tool.fn(args)
    except NotImplementedError:
        return {"error": f"Tool '{name}' has not been built yet. Finish its workshop stage."}
    except (ValidationError, ValueError, KeyError, json.JSONDecodeError) as exc:
        return {"error": f"{type(exc).__name__}: {exc}"}
```

`TOOLS` pairs each tool name with its Python function and its argument model. `tool_schemas` gives the language model a description of the arguments each tool accepts. `run_tool` checks those arguments before calling the registered function and turns recognised failures into error results.

### The ReAct loop

`app/graph.py` · `act_node (model turn and tool results)`

```python
async def act_node(state: AgentState) -> str:
    """ReAct: the model Reasons, picks a tool (Act), we run it, it reads the result (Observe). Repeat."""
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        state.messages.extend(response.output)
        calls = [item for item in response.output if item.type == "function_call"]
        if not calls:
            state.draft_answer = response.output_text
            state.log("act", f"answered after {round_number - 1} tool round(s)")
            return "judge"

        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
            state.messages.append({
                "type": "function_call_output",
                "call_id": call.call_id,
                "output": result_text,
            })
```

ReAct alternates between a model turn and actions such as reading a table. A tool result goes back into the conversation with the matching call ID so the next model turn can use it. A text reply ends the loop and becomes the draft answer.

### Planning with structured output

`app/graph.py` · `plan_node`

```python
async def plan_node(state: AgentState) -> str:
    """Write a structured plan before acting."""
    state.plan = await llm.parse(PLANNER_INSTRUCTIONS, state.question, Plan)
    state.log("plan", "; ".join(f"{s.step}. {s.tool}: {s.purpose}" for s in state.plan.steps))
    state.messages = [{
        "role": "user",
        "content": f"Question: {state.question}\n\nPlan:\n{state.plan.model_dump_json(indent=2)}",
    }]
    return "act"
```

`app/llm.py` · `parse`

```python
async def parse(instructions: str, user_text: str, schema: type[T]) -> T:
    """Ask for a reply that must match a Pydantic class (structured output)."""
    response = await get_client().responses.parse(
        instructions=instructions,
        input=[{"role": "user", "content": user_text}],
        text_format=schema,
        **_common_params(),
    )
    return response.output_parsed
```

`app/schemas.py` · `PlanStep and Plan`

```python
class PlanStep(BaseModel):
    step: int
    tool: ToolName
    purpose: str


class Plan(BaseModel):
    """The plan the agent writes before it touches any data."""

    goal: str
    steps: list[PlanStep]
```

`llm.parse` requests output shaped like a Pydantic model. For planning, that shape is a goal and a list of steps with tool names and purposes. `plan_node` saves the plan and gives it to the acting step alongside the question.

### Feature engineering

`app/tools.py` · `compute (new columns)`

```python
    rows = [dict(row) for row in apply_filters(load_table(args.table), args.filters)]
    for derived in args.derive:
        for row in rows:
            left = _operand(row, derived.left)
            right = _operand(row, derived.right)
            if derived.op == "add":
                row[derived.name] = left + right
            elif derived.op == "subtract":
                row[derived.name] = left - right
            elif derived.op == "multiply":
                row[derived.name] = left * right
            else:
                row[derived.name] = left / right if right != 0 else 0.0
```

`app/tools.py` · `compute (summaries and return value)`

```python
    values = [1.0 if args.aggregate == "count" else float(row[args.column]) for row in rows]
    if args.group_by is None:
        result = _aggregate(values, args.aggregate)
    else:
        groups: dict[str, list[float]] = {}
        for row, value in zip(rows, values):
            group = str(row[args.group_by])
            groups.setdefault(group, []).append(value)
        result = {group: _aggregate(items, args.aggregate) for group, items in sorted(groups.items())}

    return {
        "rows_used": len(rows),
        "derived_columns": [derived.name for derived in args.derive],
        "aggregate": f"{args.aggregate}({args.column})",
        "group_by": args.group_by,
        "result": result,
    }
```

Feature engineering means making a new column from information you already have, such as `passengers / seats`. `compute` works on copies of the filtered rows, then calculates a summary for the whole set or one summary per group.

### The predictive model

`app/tools.py` · `predict_sentiment`

```python
def predict_sentiment(args: PredictSentimentArgs) -> dict:
    """Run the sentiment model over feedback comments and summarise the labels."""
    rows = apply_filters(load_table("feedback"), args.filters)[: args.limit]
    predictions, source = classify_comments([row["comment"] for row in rows])
    per_row = []
    counts: dict[str, int] = {}
    for row, prediction in zip(rows, predictions):
        label = prediction["label"]
        per_row.append({
            "feedback_id": row["feedback_id"],
            "route": row["route"],
            "label": label,
            "score": prediction["score"],
        })
        counts[label] = counts.get(label, 0) + 1

    total = len(per_row)
    return {
        "model_source": source,
        "rows_scored": total,
        "counts": counts,
        "share_negative": round(counts.get("NEGATIVE", 0) / total, 3) if total else 0.0,
        "predictions": per_row,
    }
```

`app/predict.py` · `classify_comments`

```python
def classify_comments(comments: list[str]) -> tuple[list[dict], str]:
    """Return one {label, score} per comment, plus which model produced them."""
    token = os.getenv("HF_TOKEN", "").strip()
    if token:
        try:
            from huggingface_hub import InferenceClient

            client = InferenceClient(token=token, timeout=20)
            results = []
            for text in comments:
                top = client.text_classification(text, model=HF_MODEL)[0]
                results.append({"label": top.label.upper(), "score": round(float(top.score), 3)})
            return results, f"huggingface:{HF_MODEL}"
        except Exception as exc:
            print(f"[predict] Hugging Face call failed, using fallback: {exc}")

    return [_fallback(comment) for comment in comments], "fallback"
```

`predict_sentiment` filters the feedback, labels each selected comment, and calculates the share labelled negative. `classify_comments` tries Hugging Face when a token is set and uses the keyword fallback when there is no token or a call fails. `model_source` tells you which method supplied the results.

### LLM-as-a-judge

`app/graph.py` · `judge_node`

```python
async def judge_node(state: AgentState) -> str:
    """LLM-as-a-judge: a second model call checks the draft against the evidence."""
    # TODO (Stage 5, stretch): replace this placeholder with an LLM-as-a-judge check.
    state.log("judge", "skipped (Stage 5 not built yet)")
    return "answer"
```

`app/schemas.py` · `Verdict`

```python
class Verdict(BaseModel):
    """LLM-as-a-judge result: is the draft answer supported by the tool results?"""

    grounded: bool
    score: int = Field(ge=1, le=5)
    feedback: str
```

The optional Stage 5 judge would ask a second language-model call whether the evidence supports the draft and store a `Verdict` with a score and feedback. The current `judge_node` records that the review was skipped and sends the draft to `answer_node`.

### Graph orchestration and state

`app/graph.py` · `NODES and run_graph`

```python
NODES: dict[str, Callable[[AgentState], Awaitable[str]]] = {
    "plan": plan_node,
    "act": act_node,
    "judge": judge_node,
    "answer": answer_node,
}


async def run_graph(question: str, start: str = "plan") -> AgentState:
    state = AgentState(question=question)
    node, steps = start, 0
    while node != "END":
        steps += 1
        if steps > MAX_GRAPH_STEPS:
            state.final_answer = state.draft_answer or "Stopped: the graph took too many steps."
            state.log("graph", "stopped: step limit reached")
            break
        node = await NODES[node](state)
    return state
```

`app/schemas.py` · `AgentState and AgentState.log`

```python
class AgentState(BaseModel):
    """Everything the agent knows during one question.

    Each node in graph.py reads this object, updates a few fields, and
    returns the name of the next node. Nothing is hidden in global variables.
    """

    question: str
    plan: Plan | None = None
    messages: list[Any] = Field(default_factory=list)  # conversation sent to the LLM
    tool_calls: list[ToolCallRecord] = Field(default_factory=list)
    draft_answer: str | None = None
    verdict: Verdict | None = None
    revisions: int = 0
    trace: list[TraceStep] = Field(default_factory=list)
    final_answer: str | None = None

    def log(self, node: str, detail: str) -> None:
        self.trace.append(TraceStep(node=node, detail=detail))
```

A graph node is a function for one step of the job. `run_graph` looks up each function in `NODES` and uses its return value to pick the next step. All the nodes for one question share the same `AgentState`, which holds the conversation, draft, and trace.

### Async Python

`app/llm.py` · `respond`

```python
async def respond(instructions: str, input_items: list[Any], tools: list[dict]) -> Any:
    """One turn of the ReAct loop: the model either calls tools or answers."""
    return await get_client().responses.create(
        instructions=instructions,
        input=input_items,
        tools=tools,
        tool_choice="auto",
        **_common_params(),
    )
```

`app/graph.py` · `act_node (tool execution)`

```python
        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
```

`async def` defines a function that can pause at an `await` while waiting for work such as a model response. `asyncio.to_thread` runs a regular tool function in a worker thread so it can finish without blocking the loop that handles other waiting tasks.

### Safety

`.gitignore` · `secret-file patterns`

```gitignore
# Secrets: never commit these
.env
.env.*
!.env.example
```

`.codex/hooks/guard.py` · `top-level rule check`

```python
rules = SHELL_RULES if tool == "Bash" else PATCH_RULES if tool == "apply_patch" else []
for pattern, reason in rules:
    if re.search(pattern, command):
        print(reason, file=sys.stderr)
        sys.exit(2)
```

`app/graph.py` · `execution limits`

```python
MAX_TOOL_ROUNDS = 6   # ReAct loop limit inside the act node
MAX_REVISIONS = 1     # how many times the judge may send the agent back
MAX_GRAPH_STEPS = 8   # safety net for the whole graph
```

The ignore rules keep local secret files out of normal Git additions while including the example configuration. The configured Codex hook checks commands and edits and uses exit code 2 to block a matching action, such as a request to edit the workshop tests. The graph caps tool rounds at six and graph steps at eight so a question cannot keep running indefinitely.

## Glossary

- **Agent** — A program that lets a model choose and use tools to answer a question.
- **Tool** — A Python function that the model can request by name.
- **Argument** — An input passed to a function.
- **Schema** — A description of which fields and types a value should have.
- **Pydantic** — The library that checks data against Python classes such as `ComputeArgs`.
- **Structured output** — A model reply that matches a specified schema.
- **ReAct loop** — A repeated cycle of model replies, tool calls, and tool results.
- **Graph node** — One function that updates the shared state and names the next step.
- **State** — The data the agent keeps while answering one question.
- **Trace** — A record of the steps the agent took.
- **Load factor** — The fraction of a flight’s seats filled by passengers.
- **Aggregate** — A calculation that summarises several values, such as a mean.
- **Sentiment** — Here, the predicted positive or negative label for a comment.
- **Fallback** — A backup method used when the usual one is unavailable.

## Three things to try next

1. Add a median operation to the allowed choices in `ComputeArgs` and implement it in `_aggregate`. Compare median and mean delays by route.
2. Add a column of estimated fare revenue in a `compute` request by multiplying `passengers` by `avg_fare_sgd`. Then divide the new column by `distance_km` in the same request.
3. Add a small line to `renderTrace` in `app/static/index.html` to show each tool’s `result_preview`. Pass it through `escapeHtml` just like the tool arguments.
