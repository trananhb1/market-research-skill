---
name: market-research
description: Deep feasibility research for a product idea using Fable 5 multi-agent parallel methodology
user_invocable: true
---

# Market Research Skill

When the user invokes `/market-research <product description>`, conduct a comprehensive feasibility study.

## Instructions

1. **Parse the product brief** from the user's input. Extract: product name, what it does, target buyers, proposed pricing (if any), existing traction (if any).

2. **Launch 4 parallel research agents** using the Agent tool with `model: "fable"`:

   **Agent 1 — Market & Funding:**
   - Search for global market size of the product category (2-3 analyst sources, note variance)
   - Count potential buyers (organizations, governments, companies by segment)
   - Find gov-tech/category-specific VC investors and funding benchmarks
   - Find revenue benchmarks from comparable companies at various stages

   **Agent 2 — Competitive Landscape:**
   - Research every named competitor: features, pricing, funding, target market, gaps
   - Search for open-source alternatives
   - Search for adjacent products that could expand into this space
   - Build a competitive positioning table

   **Agent 3 — Procurement & Target Markets:**
   - Research how buyers in this market actually purchase software
   - Assess 4-6 target geographies: readiness, demand signals, regulatory requirements
   - Find government/enterprise marketplace platforms where the product could list
   - Research data sovereignty and compliance requirements

   **Agent 4 — Analogs & Risks:**
   - Find 3-5 companies with similar business/distribution models (successful AND failed)
   - Search specifically for startups in this category that failed — document why
   - Assess political, currency, operational risks for target markets
   - Evaluate bootstrap vs. VC path for this type of product

3. **Synthesize findings** into a single document following the structure in METHODOLOGY.md:
   - Tag every claim `[CONFIRMED]` or `[ESTIMATE]`
   - Prioritize negative evidence (failure cases, free alternatives, kill risks)
   - Present market size ranges when sources conflict
   - State explicitly when data doesn't exist instead of fabricating numbers

4. **Write the verdict** — GO / NO-GO / CONDITIONAL GO with:
   - Numbered evidence-backed reasons FOR
   - Critical caveats that could kill the venture
   - Concrete recommended first steps (not generic advice)

5. **Save the report** to `{working_directory}/docs/FEASIBILITY_RESEARCH.md` or the path the user specifies.

## Key Rules

- Use `model: "fable"` for all research agents (deep research capability)
- Every agent should run 15-35 web searches minimum
- After agents complete, do a gap-fill pass with 10-20 additional searches for areas where agent findings were thin or conflicting
- Never present an estimate as a confirmed fact
- Always include failure cases — skip this and the research is worthless
- The verdict must include critical caveats, not just cheerleading
- Include a Research Methodology section documenting all searches run (for audit trail)
