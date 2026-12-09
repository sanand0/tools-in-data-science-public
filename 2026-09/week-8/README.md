# Week 8: AI and agent security, then agent engineering

> **Week 7's habits applied to systems that read untrusted text and take actions, followed by how to build agents that are portable, observable and testable.**

## Read in this order

| # | Page | You will be able to |
|---|---|---|
| 1 | [Prompt injection and the lethal trifecta](01-prompt-injection-and-lethal-trifecta.md) | Explain why an agent with private data, untrusted input and an outbound channel is exploitable, and remove a leg. |
| 2 | [MCP and tool security](02-mcp-and-tool-security.md) | Read a tool's description as an attack surface and audit an MCP server. |
| 3 | [Agent standards: Skills, MCP and A2A](03-agent-standards.md) | Explain the three layers, write a `SKILL.md` and run a tiny MCP server. |
| 4 | [Tracing and evals](04-tracing-and-evals.md) | Add OpenTelemetry spans to an agent and write deterministic, trajectory and judge evals. |
| 5 | [Long-horizon agents](05-long-horizon-agents.md) | Explain why agents lose the plot on long tasks and design a harness that keeps them on track. |
| 6 | [Watch list](06-watch-list.md) | Describe data agents, in-browser models and agent payments, and how mature each is. |

## Labs

- [Lab 1: Attack a vulnerable agent](../labs/week-8/01-attack-a-vulnerable-agent.md) (~2 h)
- [Lab 2: Break it, then trace it](../labs/week-8/02-break-it-then-trace-it.md) (~3 h)

## Builds on

[Week 7: Security](../week-7/README.md) · [Observability](../week-2/09-observability.md) · [Logging & Testing](../week-2/08-logging-testing.md)
