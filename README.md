<!-- jr-brand:start -->
<p align="center">
  <a href="https://jannikreinhard.com/">
    <img src="https://raw.githubusercontent.com/JayRHa/.github/main/assets/readme/brand-header.png" alt="Jannik Reinhard — I help enterprises ship secure AI agents" width="100%">
  </a>
</p>
<p align="center">
  <a href="https://jannikreinhard.com/">Website</a> ·
  <a href="https://www.linkedin.com/in/jannik-r/">LinkedIn</a> ·
  <a href="https://x.com/jannik_reinhard">X</a> ·
  <a href="https://www.youtube.com/@jannikreinhard">YouTube</a>
</p>
<!-- jr-brand:end -->

# Microsoft Foundry agent patterns

**Type:** Examples and labs · **Status:** Community project

## Overview

Runnable Microsoft Agent Framework orchestration patterns (sequential, concurrent, group chat, handoff, magentic) wired to Microsoft Foundry.

Runnable examples for the five Microsoft Agent Framework orchestration patterns,
wired to **Microsoft Foundry** — sequential, concurrent, group chat, handoff and
magentic. One file per pattern, no framework ceremony, ready to adapt.

> Microsoft retired connected agents (classic) and is retiring the Foundry portal
> workflow designer on December 1, 2026. The durable way to build multi-agent
> solutions is the [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/)
> — that is what these samples use.

<a id="prerequisites"></a>

## Requirements

- Python 3.10+
- A Microsoft Foundry project with a deployed chat model (e.g. `gpt-5-mini`)
- Azure CLI login (`az login`) or any other `DefaultAzureCredential` source
- Your user needs the **Foundry User** role on the project

## Quickstart

### One prompt for five patterns

Try *Review a proposal to move the Teams deployment from a 12-device pilot to all staff. List missing evidence.* These are expected review shapes, with illustrative step counts.

| Pattern | Steps | Who decides | Expected result |
| --- | --- | --- | --- |
| Sequential | 3 | Fixed order | Draft, critique, final review |
| Concurrent | 2 branches + merge | Caller | Risk and readiness notes side by side |
| Group chat | Variable | Moderator | Agreed gaps and remaining objections |
| Handoff | 2 or more | Triage agent | A deployment specialist owns the review |
| Magentic | Variable | Manager | A plan and an evidence checklist |

No pattern should infer that the pilot succeeded from the size of the pilot alone.

For a repeatable dependency set, use Python 3.12 on Linux x86-64 in a fresh virtual environment. From the repository root run `python -m pip install -r requirements.txt -c constraints-py312.txt`. The [December 2026 snapshot](constraints-py312.txt) includes transitive dependencies. It was checked with the package resolver. Cloud resources, model availability and permissions still need separate verification.

```bash
git clone https://github.com/JayRHa/foundry-agent-patterns.git
cd foundry-agent-patterns
pip install -r requirements.txt

cp .env.example .env   # fill in your project endpoint + model deployment

python patterns/sequential.py "Write a short summary of our Intune rollout plan."
```

Every sample prints the intermediate agent outputs, so you can watch the
orchestration happen instead of only seeing the final answer.

## What Is in Here

| File | Pattern | Use it when |
|------|---------|-------------|
| `patterns/sequential.py` | Pipeline | The task has a fixed order (draft → review → finalize) |
| `patterns/concurrent.py` | Fan-out | You want independent perspectives in parallel |
| `patterns/group_chat.py` | Moderated discussion | Agents must react to each other |
| `patterns/handoff.py` | Full control transfer | Triage to a specialist that owns the task |
| `patterns/magentic.py` | Manager + specialists | Open-ended, complex problems |
| `patterns/shared.py` | — | Foundry client + agent factory used by all samples |

## Pattern cheat sheet

- **Sequential** — latency adds up per step; keep chains short.
- **Concurrent** — tokens multiply by agent count; aggregate deliberately.
- **Group chat** — every response is broadcast to all participants; context
  grows fast, keep the group at 3–4 agents.
- **Handoff** — routing quality depends entirely on the one-sentence agent
  descriptions; write them like tool descriptions.
- **Magentic** — the manager replans on stalls. Always set `max_round_count`
  and `max_stall_count`, or the token bill will surprise you.

## Human in the loop

All patterns support pausing for approval. The samples keep it simple, but for
anything that changes production systems, mark the tool accordingly:

```python
@tool(approval_mode="always_require")
def create_ticket(...): ...
```

## Related

- Blog: [jannikreinhard.com](https://jannikreinhard.com) — deep dive on
  multi-agent orchestration in Microsoft Foundry
- [Agent Framework orchestration docs](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/)

## Disclaimer

Community samples, not an official Microsoft project. The Agent Framework and
Foundry APIs move fast — pin your versions and test before production use.

## License

MIT — see [LICENSE](LICENSE).

<!-- jr-brand-footer:start -->
---

[Articles and guides](https://jannikreinhard.com/) · [Repository index](https://github.com/JayRHa/.github/blob/main/REPOSITORIES.md)
<!-- jr-brand-footer:end -->
