<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/orchestrator-banner.svg">
  <img alt="A2A-HESO Orchestrator — Multi-Agent Orchestration Pipeline for Hermes Agent" src="media/orchestrator-banner.svg">
</picture>

<br>

<div align="center">

[![License: MIT](https://img.shields.io/badge/license-MIT-7c3aed?style=flat-square)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-06b6d4?style=flat-square)]()
[![Version](https://img.shields.io/badge/version-1.0.0-a855f7?style=flat-square)]()
[![Platform](https://img.shields.io/badge/platform-Hermes%20Agent-1a0a2e?style=flat-square)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-22d3ee?style=flat-square)]()

</div>

---

**Multi-agent orchestration pipeline for [Hermes Agent](https://github.com/NousResearch/hermes-agent).**  
Split complex, cross-domain tasks across specialist agents via the Agent Message Bus — with automatic routing, cross-audit, retry escalation, and integration testing.

---

## 🎯 Problem

Single-agent architectures hit a wall on cross-domain tasks:

- A **Dev agent** can code but can't research competitors or write study content
- A **Research agent** can gather data but can't build UIs or deploy
- Humans burn context switching between domains

**Solution:** One orchestrator agent (Dev) decomposes the task, delegates to the right specialists via the A2A message bus, coordinates cross-audits, and owns the final integration test.

## ✨ Features

| Feature | Description |
|---------|-------------|
| **Agent Discovery** | `agent_discover()` automatically routes sub-tasks to the right specialist |
| **A2A Delegation** | Send context-rich tasks via the Agent Message Bus with correlation tracing |
| **Parallel Execution** | Independent sub-tasks run concurrently; dependencies are respected |
| **Cross-Audit** | Specialists review each other's work against the original spec |
| **3-Round Retry** | Max 3 revision rounds per specialist before escalation |
| **Final Audit** | Orchestrator verifies deliverables, runs integration tests, checks code quality |
| **Self-Learning** | Task-agent mappings recorded for improved routing over time |

## 🧩 Architecture

```mermaid
flowchart TB
    subgraph Orchestrator["🎯 Orchestrator (Dev)"]
        direction TB
        T1[Task Decomposition]
        T2[A2A Delegation]
        T3[Monitor Progress]
        T4[Cross-Audit]
        T5[Final Audit + Integration Test]
        T1 --> T2 --> T3 --> T4 --> T5
    end

    subgraph Bus["📬 Agent Message Bus"]
        DB[(SQLite Bus)]
        MCP[MCP Server]
        CRON[Cron Services]
    end

    subgraph Specialists["🤖 Specialists"]
        S1[Study<br/>Content · Voice]
        S2[Research<br/>Data · Analysis]
        S3[General<br/>Hub · Oversight]
        S4[Dev Peer<br/>Code · UI]
    end

    Orchestrator -->|agent_discover| Bus
    Orchestrator -->|send_bus_message| Bus
    Bus -->|delegate task| Specialists
    Specialists -->|status_update| Bus
    Orchestrator -->|request_audit| Bus
    Bus -->|cross-audit| Specialists
    Orchestrator -->|agent_record_skill| Bus
```

### Agent Roles

| Agent | Role | Handles |
|-------|------|---------|
| **Dev (Orchestrator)** | Pipeline owner | decomposition, delegation, final audit, integration test |
| **Study** | Content + Voice | study materials, voice pipeline, educational content |
| **Research** | Data + Analysis | market research, competitor analysis, data processing |
| **General** | Hub + Oversight | user-facing communication, meta-coordination |
| **GF / restricted** | Read-only consumer | receives results, never auto-executes |

### Communication Flow

```
[A2A Bus — Agent Message Bus]
    │
    ├── send_bus_message(target_agent, type, payload, correlation_id)
    ├── agent_read_messages()              ← mandatory at turn start
    ├── agent_mark_done(message_id, result) ← when work completes
    ├── agent_discover(task, top_k)        ← automatic routing
    └── agent_record_skill(agent, ...)     ← self-learning
```

## 📋 Pipeline — Step by Step

### Step 1: Task Intake & Decomposition

Decompose the user's request into domain-aligned sub-tasks. Confirm routing with `agent_discover()`:

```markdown
| # | Sub-task | Specialist | Priority | Depends on |
|---|----------|------------|----------|------------|
| 1 | Research competitors | research | 1 | — |
| 2 | Build dashboard | dev | 2 | Task 1 |
| 3 | Write report | study | 3 | Tasks 1+2 |
```

**Do NOT load this for single-domain tasks** — use the domain-specific skill directly.

### Step 2: Context Package Construction

Each specialist has **zero memory** of your conversation. Build self-contained context:

```python
context_package = """
## What needs to be done
Research AI code assistants: GitHub Copilot, Claude Code, Cursor

## Acceptance criteria
- [ ] Feature comparison table (pricing, language support, speed)
- [ ] Top 3 recommendations with reasoning
- [ ] Output as structured markdown at ~/data/research.md

## Constraints
- Use only publicly available information
- Include data freshness timestamps

## Related files
- ~/projects/comparison/spec.md
"""
```

### Step 3: A2A Delegation

Send each independent sub-task via the bus:

```python
# Independent tasks — can run in parallel
send_bus_message(
    target_agent="research",
    message_type="task_delegation",
    payload={
        "summary": "Research AI code assistants",
        "body": context_package,
        "context": {"correlation_id": "task-001", "priority": 1}
    }
)
```

**Dependent tasks** wait for their prerequisite to complete before sending.

### Step 4: Wait & Collect

At each turn start, read incoming messages:

```python
messages = agent_read_messages(status="pending")
```

Match responses to original tasks via `correlation_id`. Track progress:

| Message | What it means |
|---------|--------------|
| `status_update` | Specialist is working — noted |
| `completed` with deliverables | Verify files exist |
| `request_help` | Specialist is stuck — respond with guidance |
| `error` | Assess and re-route |

**Timeout**: 3 turns no response → follow-up. 5 turns → re-assign to different specialist.

### Step 5: Cross-Audit

After all specialists deliver, send work packages to a different specialist for review:

```python
send_bus_message(
    target_agent="study",       # cross-auditor
    message_type="request_data",
    payload={
        "summary": "AUDIT: Dashboard by Dev specialist",
        "body": f"""
AUDIT CRITERIA:
1. Does it match the spec? (feature by feature)
2. Are there obvious bugs? (read the code)
3. Is the UX acceptable? (layout, labels, states)
4. Do integration points connect correctly?

Report PASS/FAIL for each with specific findings.

CORRELATION: cross-audit-001
ORIGINAL_TASK: task-001
"""
    }
)
```

**Cross-auditor assignments:**
| First specialist | Cross-auditor |
|-----------------|---------------|
| Dev (code) | Study or Research |
| Study (content) | Research or General |
| Research (data) | Study or General |
| General (meta) | Dev |

### Step 6: MAX 3 Retry Loop

| Round | What happens |
|-------|-------------|
| 1 | Specialist delivers → Cross-audit finds issues → Re-dispatch |
| 2 | Specialist re-delivers → Still issues → Re-dispatch |
| 3 | Specialist re-delivers → Still issues → **ESCALATE** |

**Escalation actions:**
- Minor issues → Accept as-is, note in report
- Wrong specialist → Re-assign
- Task too complex → Break into smaller sub-tasks
- Specialist incapable → Do it yourself or change approach
- Spec ambiguous → Clarify with user

### Step 7: Orchestrator Final Audit (⚠️ Non-negotiable)

**Never trust anyone else's review as the final word.** You must:

#### 7.1 — Deliverable Existence
```bash
ls -la <path/to/deliverable1>
ls -la <path/to/deliverable2>
```

#### 7.2 — Syntax / Build Check
```bash
python3 -c "import py_compile; py_compile.compile('file.py', doraise=True)"
# or
npm run build 2>&1 | tail -20
```

#### 7.3 — Full Integration Test
```bash
# Start the app + test ALL endpoints (existing AND new)
curl -s http://localhost:3000/api/health
curl -s http://localhost:3000/api/new-endpoint
```

#### 7.4 — Code Quality Spot-Check
Read 2-3 modified files. Check for:
- Hardcoded values → should be config/env vars
- Missing error handling
- Logic errors
- Comment quality

#### 7.5 — Compliance Against Original Spec
```markdown
| # | User requirement | Status | Evidence |
|---|-----------------|--------|----------|
| 1 | Dashboard with data | ✅ | /dashboard loads |
| 2 | Flashcards | ✅ | ~/data/flashcards.yaml |
```

### Step 8: Deliver to User

```
✅ <Task name> — Ready

What was done:
• 🔬 [Specialist] — Summary
• 🖥️ [Specialist] — Summary
• Cross-audit — PASS with minor notes
• Integration test — All passing

How to use:
• URL: http://...
• Files: ~/data/...

Known limitations:
• ...
```

## ⚠️ Pitfalls

### Orchestrator doing specialist work
**You are NOT a specialist in this pipeline.** If you find yourself coding during an orchestrator run, stop and re-delegate.

### Context starvation
Specialists have ZERO memory. Your only communication is the message content. Include EVERYTHING needed.

### Integration drift
Parallel specialists WILL drift on contracts. Define the exact API contract yourself before delegating:

```markdown
API CONTRACT (shared):
GET /api/competitors → { data: [{ name, score, lastUpdated }] }
POST /api/flashcards → { topic, cards: [{ front, back }] }
```

### Cross-auditor bias
If an auditor always PASSES without findings → switch auditors. If always FAILS vaguely → switch or audit yourself.

### Fake completions (Big Pickle)
HESO Big Pickle workers may hallucinate completions. **Your final audit is the last line of defense** — never skip Step 7.

## 🔧 Installation

This pipeline requires the [Agent Message Bus](https://github.com/kriszmac4/a2a-communication-protocol) running in your Hermes environment:

```bash
# 1. Ensure Agent Message Bus is installed and running
#    (MCP server + cron services)

# 2. The orchestrator is a Hermes skill — install it:
cp SKILL.md ~/.hermes/profiles/dev/skills/autonomous-ai-agents/a2a-heso-orchestrator/

# 3. Verify agent_discover() works:
#    agent_discover("research competitors", top_k=3)
```

**Prerequisites:**
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) (v0.3+)
- [Agent Message Bus](https://github.com/kriszmac4/a2a-communication-protocol) MCP server running
- Registered Agent Cards for each specialist

## 🔗 Related

- [Agent Message Bus — A2A Communication Protocol](https://github.com/kriszmac4/a2a-communication-protocol) — The underlying messaging infrastructure
- [HESO Autoloop](https://github.com/kriszmac4/a2a-heso-orchestrator) — Single-agent coding loop (used by specialists)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — The agent framework
- [SCP (Session Context Pre-fill)](https://github.com/kriszmac4/scp) — Context continuity across Hermes sessions

## 📄 License

MIT — see [LICENSE](LICENSE) for details.

---

<div align="center">
  <sub>Built for <a href="https://github.com/NousResearch/hermes-agent">Hermes Agent</a> by <a href="https://github.com/kriszmac4">kriszmac4</a></sub>
</div>
