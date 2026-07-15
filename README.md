# Northbridge Assist

A prototype internal AI chat platform for a fictional bank, Northbridge Financial Group, built to answer one question: **when a bank rolls out prompt-based agents to employees, how do you evaluate whether it's working?**

Most internal AI pilots track usage. Fewer track value. This prototype separates the two on purpose.

**Live demo:** [Chat](https://internal-ai-assist-eval.lovable.app) · [Admin & Analytics](https://internal-ai-assist-eval.lovable.app/admin)
**Repo:** https://github.com/mkumar84/Internal-AI-Assistant---Adoption-Evaluation
**Stack:** Lovable (frontend), synthetic data, no live LLM calls (mocked responses for demo purposes)

---

## The problem

Banks are giving employees chat interfaces to build and run lightweight agents — draft this, summarize that, triage the other thing. Adoption dashboards show call volume and token counts going up and to the right. That's not the same as proving the agent made anyone's job faster, more accurate, or less prone to escalation.

This prototype models a governance and measurement layer for that gap, applied across four business lines: Personal Banking, Commercial Banking, Wealth Management, and Insurance.

## What's in it

**Chat interface** — eighteen agents across the four lines (e.g., Claims Triage Summarizer, Covenant Watch Summarizer, Meeting Prep Brief, Fraud Signal Explainer, KYC Refresh Assistant, Estate Conversation Guide), each with an editable, versioned system prompt, a declared autonomy level (Suggest / Draft / Act), and a human-in-loop requirement.

**Business fit matrix** — every agent scored on business impact, technical feasibility, governance risk tier, autonomy level, and reusability, plotted as an impact-vs-feasibility quadrant.

**Usage & technical health metrics** — tokens consumed, call volume, prompt revision count, peak usage by hour/day, p50/p95 latency, escalation-to-human rate, estimated cost per session.

**Benefit & value metrics** — kept visually and structurally separate from usage. Time saved per task, quality/rework delta, escalation-avoidance rate, employee confidence score, and a downstream business outcome per agent (cycle time, turnaround time).

**Adoption trend view** — usage volume and benefit trendline overlaid across three rollout phases (Explore → Pilot → Scale), so a gap between "people are using it" and "it's helping" is visible at a glance, not buried in two separate reports.

## Framework

Each agent in the matrix is evaluated against a four-step lens I use across my AI product work — the **Frame-Prove-Earn Loop**:

1. **Frame the problem** — business problem, user, and outcome first, not tool-first
2. **Design with intent** — autonomy and human involvement matched to actual risk
3. **Prove it, don't assume it** — a quality bar and decision gate before scaling, plus a feedback loop after
4. **Earn the scale** — reusable/platform status is earned from evidence, not pitched upfront

## What this is not

Not a real product, not affiliated with or representing any actual bank platform. All data, agents, and metrics are synthetic. Built as a portfolio exercise in AI governance and product measurement for financial services.

## Related work

Part of a series of governance-focused prototypes, including an [AI & ML Governance Command Centre] applying similar risk-tiering to model and agent oversight.

## Notes

Built iteratively in Lovable — the agent roster expanded from an initial 8 to 18 agents across the four business lines during development. Business Fit Matrix scoring (impact, feasibility, risk tier, reuse) is populated for all 18.
