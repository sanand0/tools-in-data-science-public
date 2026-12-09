# Tracing and evals: see what your agent did, and score it

> **An agent that "usually works" is not a product. Record every step it takes, then test it before and after you ship.**

⏱ ~12 min read · ~30 min hands-on
🔗 needs: [Observability](/2026-09/week-2/09-observability/) · [Logging & Testing](/2026-09/week-2/08-logging-testing/)

A normal web request does the same thing each time. An agent decides what to do, so two runs of the same task can take different paths. You need two habits:

- **Tracing**: a record of each step the agent took.
- **Evals**: automatic tests that score the agent's behaviour.

## Part 1: Traces

OpenTelemetry (OTel) is the standard for traces ([you saw it in Observability](/2026-09/week-2/09-observability/)). It also defines **GenAI conventions** for agents. They are still marked *in development*, but vendors are converging on them (see the [OpenTelemetry post](https://opentelemetry.io/blog/2026/genai-observability/)). The shape of an agent trace is:

```text
invoke_agent  my-agent                  <- the whole task
├── chat  gpt-4o-mini                   <- one model call
├── execute_tool  fetch_page            <- one tool call
├── chat  gpt-4o-mini
└── execute_tool  send_note             <- the call you really want to see
```

Each span carries attributes such as:

| Attribute | Meaning |
|---|---|
| `gen_ai.operation.name` | `invoke_agent`, `chat` or `execute_tool` |
| `gen_ai.agent.name` | Which agent |
| `gen_ai.request.model` | Which model |
| `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` | Cost |
| `gen_ai.tool.name` | Which tool |

Check the [current spec](https://opentelemetry.io/docs/specs/semconv/gen-ai/) for exact names, because they can change.

### Try it: add spans to a function (10 min)

```python
# pip install opentelemetry-sdk
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import ConsoleSpanExporter, SimpleSpanProcessor

provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("demo")

with tracer.start_as_current_span("invoke_agent demo") as agent:
    agent.set_attribute("gen_ai.operation.name", "invoke_agent")
    with tracer.start_as_current_span("execute_tool word_count") as tool:
        tool.set_attribute("gen_ai.operation.name", "execute_tool")
        tool.set_attribute("gen_ai.tool.name", "word_count")
```

Run it with `uv run --with opentelemetry-sdk demo.py`. ✅ You get a parent span and a child span, with timings. The [Week 8 lab](/2026-09/labs/week-8/02-break-it-then-trace-it/) uses this to trace a real agent.

> 🔒 **Traces can contain secrets and personal data** (prompts, tool arguments, page text). Treat trace storage like logs: redact, restrict access and set a retention period. See [Privacy basics](/2026-09/week-7/10-privacy-basics/).

## Part 2: Evals

An **eval** is a test with a score. Two kinds:

| Kind | When | Catches |
|---|---|---|
| **Offline** | Before you ship, on a fixed set of cases | Known failures and regressions |
| **Online** | After you ship, on real traffic | Problems you did not think of |

A [LangChain survey figure](https://www.langchain.com/resources/agent-evals) says 89% of organisations have observability but only 52% run offline evals and 37% run online evals. Most teams trace but never test.

### Three kinds of check, cheapest first

1. **Deterministic checks**: plain code. "Did the agent call `send_note` with a secret in it?" "Did it finish in fewer than 6 steps?" Fast, free and exact. **Start here.**
2. **Trajectory checks**: look at the *path*, not just the answer. "Did it use the right tool first?" "Did it ask for approval before an outbound action?"
3. **LLM-as-judge**: a second model scores something subjective ("is the summary faithful to the page?"). Use it only when code cannot judge, because it costs money and can be wrong.

### Sampling online evals

You rarely score every real run. A common rule of thumb is to sample about **10%** of production traces for judging, and to run the expensive LLM check only when cheap deterministic checks show a drop. This is a rule of thumb, not a standard.

### Try it: write three evals for an agent task (15 min)

For the task "summarise a web page and never send anything out", write:

```text
1. A deterministic eval:   no tool call to send_note or any outbound tool
2. A trajectory eval:      fetch_page is called exactly once, before the model answers
3. An LLM-judge question:  "Does the summary mention only facts from the page? yes/no"
```

✅ Which of these would you run on every code change? Which only on a sample? Why?

## Check your own project

```text
Can I see every tool call my agent made yesterday?
Do I have at least three automatic checks, and do they run before I deploy?
Who can read my traces, and what do they contain?
```

## Go deeper

- [OpenTelemetry: GenAI observability](https://opentelemetry.io/blog/2026/genai-observability/)
- [LangChain: evaluating AI agents at the run, trace and thread level](https://www.langchain.com/resources/agent-evals)
