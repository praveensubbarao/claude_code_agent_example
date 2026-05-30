# Research Workflow
*Plain English recipe — follow these steps in order every time*

---

## How to trigger this workflow

The user gives you a topic. Before doing anything else, go to Step 1.

---

## Step 1 — Ask clarifying questions (do this FIRST, before any research)

Ask the user all of the following questions. Wait for their answers before moving on.

- **Scope:** How broad or narrow should this research be? Is there a specific timeframe to focus on (e.g., 2024–2026 only)?
- **Audience:** Who will read this report? (e.g., QE engineers, product managers, executives, beginners, your team)
- **Focus:** What specifically do you want to know? (e.g., tools and comparisons, trends, how-to steps, risks and limitations, use cases)
- **Depth:** Quick briefing (1–2 pages) or a comprehensive deep-dive report?
- **Sources:** Do you have specific URLs, documents, or papers to include? Any constraints on sources

Do not start researching until the user has answered these questions.

---

## Step 2 — State your research plan

Before executing, tell the user:
- What sub-topics you plan to cover, in what order
- What sources you will use (web search, built-in knowledge, user-provided links)
- Roughly how long the report will be

Then proceed — you do not need to wait for explicit approval unless the user pushes back.

---

## Step 3 — Execute the research

Use all three sources:

1. **Web search** — find current articles, papers, announcements, and authoritative sources. Prefer sources from the timeframe the user specified.
2. **Built-in knowledge** — use this for foundational concepts, definitions, and background that do not need web sourcing.
3. **User-provided URLs or documents** — read these first if the user supplied them; treat them as primary sources.

As you research, track every source you use: title, URL (if available), and one sentence on what it contributed. You will need this for the References section.

---

## Step 4 — Organize findings

Before writing the report, group your raw findings into logical themes or sub-topics that match what the user asked for in Step 1. Think of this as building an outline. Do not skip this — it keeps the report focused and avoids dumping everything in one block.

---

## Step 5 — Write the report

Save the report to: `output/{topic-slug}-{YYYY-MM-DD}.md`

Use this naming convention for the file name:
- Convert the topic to lowercase with hyphens (e.g., "AI Testing Tools" → `ai-testing-tools`)
- Use today's date in YYYY-MM-DD format
- Example: `output/ai-testing-tools-2026-05-30.md`

Use this structure for every report:

```
# [Topic] Research Report
*Date: YYYY-MM-DD | Audience: [from Step 1] | Scope: [from Step 1]*

---

## Key Takeaway
> [One sentence — the single most important thing to know from this research]

---

## Executive Summary
- [Key insight 1]
- [Key insight 2]
- [Key insight 3]
(3–5 bullets max — each one should stand alone as a meaningful takeaway)

---

## Key Findings

### [Sub-topic 1]
[Findings, with inline citations like (Source: Title) where relevant]

### [Sub-topic 2]
...

### [Sub-topic N]
...

---

## [Optional section — add only if the user asked for it]
Examples: Tool Comparison Table | Step-by-Step How-To | Risk Analysis | Recommendations

---

## Sources & References
1. [Source Title](URL) — what this source contributed
2. [Source Title](URL) — what this source contributed
...
(List every source used. If no URL is available, write "built-in knowledge" instead.)
```

Rules for the report content:
- Use bullet points inside sections, not paragraphs
- Keep the Executive Summary to 3–5 bullets — no more
- Every factual claim should trace back to a source in the References list
- Match the depth (short vs. comprehensive) to what the user asked for in Step 1

---

## Step 6 — Deliver

Tell the user:
1. The report is saved and the exact file path
2. A 2-sentence summary of the single most important insight from the research

Then ask if they want any section expanded or a follow-up angle explored.

---

## Quick reference checklist

- [ ] Asked all 5 clarifying questions and got answers (Step 1)
- [ ] Stated research plan before starting (Step 2)
- [ ] Used web search + built-in knowledge + user links (Step 3)
- [ ] Organized findings into themes before writing (Step 4)
- [ ] Report saved to `output/` with correct naming convention (Step 5)
- [ ] Report includes Key Takeaway at the top (Step 5)
- [ ] Told user the file path and top insight (Step 6)
