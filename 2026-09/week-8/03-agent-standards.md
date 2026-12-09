# Agent standards: Skills, MCP and A2A

> **Three open standards are turning "an agent" from a custom script into parts you can swap: what the agent knows how to do, what it can reach, and who it can talk to.**

⏱ ~12 min read · ~30 min hands-on
🔗 needs: [MCP servers and agent tools](/2026-09/week-8/02-mcp-and-tool-security/) · [Supply chain](/2026-09/week-7/08-dependency-security-sbom/)

## The three layers

```mermaid
flowchart TB
    subgraph Agent
      S["Agent Skills<br/>HOW to do a task<br/>(SKILL.md + scripts)"]
      M["MCP<br/>WHAT it can reach<br/>(tools and data)"]
      A["A2A<br/>WHO it can talk to<br/>(other agents)"]
    end
    S --- M --- A
```

| Standard | What it carries | Think of it as |
|---|---|---|
| **Agent Skills** | Procedural know-how: instructions, scripts and reference files for one kind of task | A recipe card |
| **MCP** (Model Context Protocol) | Tool and data connections: a server exposes functions the agent can call | A set of plug-in tools |
| **A2A** (Agent2Agent) | Discovery and task hand-off between agents from different vendors | A phone book and a work order |

They are complementary. A skill can tell an agent *when and how* to use an MCP tool. A2A lets one agent delegate to another. See the [AAIF post on skills](https://aaif.io/blog/agent-skills-sharing-team-expertise-across-ai-agents) for how the pieces fit.

## Who owns them

According to the [Claude changelog](https://claude.com/changelog/agent-skills-agentic-ai-foundation), the Agent Skills standard moved to the **Agentic AI Foundation (AAIF), part of the Linux Foundation, on 22 October 2026**, and the AAIF also hosts MCP and A2A. One analysis reports more than 70 agent platforms have adopted the skill format. These are reported claims, so check the [AAIF site](https://aaif.io) for the current state.

The point for you: these are **open formats**, so what you build is portable across tools.

## Agent Skills in 5 minutes

A skill is a **folder with a `SKILL.md` file**. The top of the file (the frontmatter) gives a `name` and a `description`. The agent reads only the descriptions first and loads the full skill when the task matches. Here is a skill that uses the Week 7 ideas:

```markdown
---
name: secret-check
description: Scan a repository for leaked secrets before committing or pushing. Use whenever the user asks to commit, push or publish code.
---

# Secret check

1. Run `gitleaks git -v`. For uncommitted files, run `gitleaks dir -v` (newer gitleaks versions).
2. If anything is found, **stop**. Do not commit or push. Tell the user the file and line.
3. Never print a secret's full value. Show at most the first 4 characters.
4. If the user insists, remind them to rotate the key first.
```

Save it as `secret-check/SKILL.md` inside the skills folder your agent tool uses (check its docs for the path). Then ask the agent to "commit my changes" and see whether it runs the check first.

> ⚠️ **A skill can include scripts, so it is code you run with your permissions.** Treat third-party skills like dependencies: read them, pin them, and be careful what they can reach. See [Supply chain](/2026-09/week-7/08-dependency-security-sbom/).

## MCP in 10 minutes: a tiny server

The Python SDK has a helper that turns a function into a tool. Install and run a server with `uv`:

```python
# notes_server.py
from mcp.server.mcpserver import MCPServer

mcp = MCPServer("notes")


@mcp.tool()
def word_count(text: str) -> int:
    """Count the words in a piece of text."""
    return len(text.split())


if __name__ == "__main__":
    mcp.run()  # talks to the agent over stdio
```

```bash
npx @modelcontextprotocol/inspector uv run --with "mcp[cli]" notes_server.py
```

This code was tested with version 2.3 of the `mcp` package. **Version 1 used a different name** (`from mcp.server.fastmcp import FastMCP`), which many older tutorials still show. If you copy an older example and get `No module named 'mcp.server.fastmcp'`, that is why.

In the inspector, open **Tools**, run `word_count` and read the description. **The docstring is the tool description the model sees.** Write it as carefully as you would write a prompt, and keep it free of anything surprising (see [MCP servers and agent tools](/2026-09/week-8/02-mcp-and-tool-security/)).

## A2A: agents calling agents

A2A is a protocol for agents built by different teams to find each other and hand off work. In outline, an agent publishes a description of itself (what it can do, how to reach it, how to authenticate), and other agents send it tasks and receive results. You do not need to implement it this week. Know three things:

1. It solves a different problem from MCP: **agent to agent**, not agent to tool.
2. It raises the same trust questions: who is the other agent, what is it allowed to do, and what happens if it is compromised?
3. Every hand-off is another place for the [lethal trifecta](/2026-09/week-8/01-prompt-injection-and-lethal-trifecta/) to appear.

## Check your own project

```text
Which of my agent's abilities should be a SKILL instead of a long prompt?
Which tools should be MCP servers I can swap, and who wrote each?
Does any hand-off between agents pass private data AND untrusted text?
```

## Go deeper

- [Agent Skills at the Agentic AI Foundation](https://aaif.io/blog/agent-skills-sharing-team-expertise-across-ai-agents)
- [Top AI agent standards to know in 2026](https://dev.to/ialijr/top-ai-agent-standards-to-know-in-2026-31gm) (community overview)
