# Claude Code Agent Example

An AI agent workspace for research, learning, and productivity workflow creation — built for **AI QE engineers** who want practical, no-nonsense step-by-step tutorials.

---

## What This Is

This repo is a hands-on workspace where Claude Code acts as an AI agent. It follows plain English workflow recipes to complete tasks like research, analysis, and report generation. Everything is designed to be transparent, repeatable, and easy to follow.

**Audience:** AI QE engineers learning how to build and use AI agents in their workflow.

---

## Project Structure

```
├── workflows/        # Plain English recipes the agent follows step by step
├── output/           # Finished reports and deliverables (named by topic + date)
├── resources/        # Reference docs, links, and templates
├── CLAUDE.md         # Agent instructions — rules, workflow triggers, project context
└── README.md         # This file
```

---

## Available Workflows

### Research Workflow
**File:** [workflows/research-workflow.md](workflows/research-workflow.md)

**Trigger:** Say "research X", "look into X", or "find out about X"

**What it does:**
- Asks 5 clarifying questions before starting (scope, audience, focus, depth, sources)
- Researches using web search + built-in knowledge + any URLs you provide
- Organizes findings into logical themes
- Produces a structured Markdown report saved to `output/`

**Report structure every time:**
- Key Takeaway (1 sentence — the most important thing)
- Executive Summary (3–5 bullets)
- Key Findings (organized by sub-topic)
- Optional sections (comparisons, how-to, risk analysis — based on your request)
- Sources & References (every source cited)

**Output naming:** `output/{topic-slug}-{YYYY-MM-DD}.md`

---

## Sample Outputs

| Report | Description |
|---|---|
| [ai-agents-quality-engineering-research-2026-05-30.md](output/ai-agents-quality-engineering-research-2026-05-30.md) | Research on AI agents in quality engineering — trends, tools, ROI |
| [qa-wolf-vs-mabl-2026-05-30.md](output/qa-wolf-vs-mabl-2026-05-30.md) | QA Wolf vs. mabl comparison — how they work, pricing, scalability, pros/cons |

---

## How to Use This Workspace

1. Open this repo in Claude Code
2. Give a prompt — the agent reads `CLAUDE.md` to know which workflow to follow
3. Answer the clarifying questions the agent asks
4. Review the plan the agent states before executing
5. Find your finished report in the `output/` folder

**Example prompts:**
- `Research the top AI testing tools in 2026`
- `Look into Playwright vs Cypress for a QA Architect audience`
- `Find out about shift-left testing trends`

---

## Agent Rules

The agent follows these rules on every task:

- Always asks clarifying questions before starting complex work
- Shows plan and steps before executing
- Keeps summaries concise — bullet points over paragraphs
- Saves all outputs to the `output/` folder with date-stamped names
- Cites all sources used in research

---

## Tech Stack

- **Agent:** Claude Code (claude-sonnet-4-6)
- **Test framework referenced in outputs:** Playwright
- **Research sources:** Web search + Claude built-in knowledge + user-provided links
