# Quesen — CrewAI Tool

> Deterministic **AI agent authorization & governance** (a portable decision + authority + evidence layer) as CrewAI `BaseTool`s — PASS/REVIEW/BLOCK/SKIP with reason codes + replayable receipts. Drop it on any Agent, any Crew.

**Status:** v0.5.1 · requires `quesen-sdk>=0.6.0` · the hosted engine is 1.11.0 (TSC v2 firewall, execution grants).

> This wrapper returns a decision for the agent to follow. To make an executor enforce it, use
> the grant helpers in `quesen_sdk.grants` (`request_grant`, `run_with_grant`); the wrapper does
> not consume grants itself yet.
**Developer portal:** https://senueren.co.za/quesen · **Source:** https://github.com/Shxnque/quesen

---

## Agent Firewall (no signup)

```python
from quesen_crewai import QuesenFirewallTool

firewall = QuesenFirewallTool(
    base_url="https://api.senueren.co.za", sandbox=True,
)
# Attach to any CrewAI Agent's tools=[...]; deterministic PASS/REVIEW/BLOCK/SKIP.
```


---

## Verifying the package

Releases are built by [`.github/workflows/release.yml`](.github/workflows/release.yml) on GitHub
Actions. The workflow records Sigstore-signed build provenance for the wheel and the sdist, and
publishes through PyPI Trusted Publishing, so no upload token exists to steal. Provenance binds
each file's SHA-256 to this repository, the workflow file and the commit it was built from.

Check a file you downloaded (needs the [GitHub CLI](https://cli.github.com)):

```bash
pip download quesen-crewai --no-deps -d ./dl
gh attestation verify ./dl/quesen_crewai-*.whl --repo Shxnque/quesen-crewai
```

A file with no attestation fails that command. Version 0.5.1 and earlier were uploaded by hand
and carry none; the release notes of each later version say whether it was built by the workflow.

## Install

```bash
pip install quesen-crewai
# or:
pip install git+https://github.com/Shxnque/quesen-crewai.git
```

## 30-second usage

```python
from crewai import Agent, Task, Crew
from quesen_crewai import QuesenValidateTool, QuesenReportTool

defender = Agent(
    role="Risk Officer",
    goal="Prevent the trading agent from touching rugpulls.",
    backstory="You block any action that Quesen labels SKIP.",
    tools=[QuesenValidateTool(base_url="https://<your-quesen>", api_key="sk_live_abc")],
)

check = Task(
    description="Validate this opportunity: domain_age_days=1, engagement_ratio=0.95, scam_keyword_count=4",
    agent=defender,
    expected_output="A PROCEED / REVIEW / SKIP decision with risk_score and conflict_triggers.",
)

crew = Crew(agents=[defender], tasks=[check])
print(crew.kickoff())
```

## Receipt provenance (v1.10)

Calling `QuesenValidateTool._run(...)` returns the raw response dict from the
underlying `quesen-sdk` client. Against a v1.10.0+ engine that dict includes:

- `input_snapshot_hash` — SHA-256 over canonical request JSON.
- `commit_sha` — git SHA of the ruleset live at decision time (or `"unknown"`).

Both flow through untouched for CrewAI callers to log or verify. See the
[public API reference](https://github.com/Shxnque/quesen/blob/main/docs/api-reference.md#receipt-provenance-v110)
for the contract.

## Tools shipped

- `QuesenValidateTool` — wraps `/validate`
- `QuesenSimulateTool` — wraps `/simulate`
- `QuesenReportTool`   — wraps `/report` (v1.1 schema)

MIT license. See [`senueren.co.za/quesen`](https://senueren.co.za/quesen) for canonical documentation.
