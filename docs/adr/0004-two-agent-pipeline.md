---
status: accepted
---

# Two-agent pipeline (Analyst + Risk Reviewer), Auditor is not an agent

The original spec called for five agents (Research, Asset Selection, Gem Discovery, Risk Review, Auditor). On review, three of those were weak as separate agents: Research / Asset Selection / Gem Discovery share the same reasoning surface (macro → sector → name) and split mostly for organisational tidiness rather than genuinely different objectives, and the Auditor's job (write the Slack message) is templating plus light summarisation — calling it an "agent" inflates the architecture and, worse, puts an LLM in the loop for the human-facing message where deterministic numeric content matters most.

The pipeline is collapsed to:

1. **Analyst** — a single LLM agent running phased prompts (macro, sector, ETF, stock, gem). Internal phasing uses LangGraph conditional edges and tool calls rather than separate top-level agents.
2. **Risk Reviewer** — a separate LLM agent with an adversarial objective (find reasons to reject; may propose `EXIT_POSITION`). Kept separate because adversarial role is genuinely different from upstream agents.
3. **Auditor** — a deterministic step. Jinja template renders the Slack approval message from the structured order list and rationales. A single LLM polish call may add a narrative paragraph that contains **no numbers**. All numerical content is Python-rendered from the audit trail.

## Considered Options

- **Five agents** (Research + Asset Selection + Gem Discovery + Risk Review + Auditor). Rejected — three of the five had weakly differentiated objectives, and an LLM-driven Auditor risks hallucinating numbers in the human-facing message.
- **Three agents** (Analyst + Gem Scout + Risk Reviewer). Rejected — gem scouting is a phase of the Analyst's reasoning, not a fundamentally different objective; structural-bet scouting needs guardrails (see future ADR) regardless of whether it's a separate agent.
- **Two agents + deterministic Auditor.** Chosen.
- **One agent.** Rejected — losing the adversarial Risk Reviewer would remove the only built-in second-opinion in the pipeline.

## Consequences

- The Analyst is the most complex single agent in the system; its prompt is phased and its state grows across phases. LangGraph's conditional edges and tool-use patterns carry the multi-step structure that previously lived in agent-to-agent transitions.
- The human-facing Slack message is structurally deterministic. No LLM emits a dollar amount, a ticker, or a percentage into anything the human reads. The narrative paragraph is the only LLM-authored prose and must pass a Policy Engine check that it contains no digits.
- Langfuse observability sees fewer top-level spans but more sub-spans inside the Analyst (one per phase). Trace structure becomes deeper, not wider.
- LLM cost per cycle is materially lower (~3× fewer agent prompts), improving Net alpha. The learning-axis trade-off — less multi-agent linear orchestration practice — is accepted in favour of deeper LangGraph practice on a single complex agent.
