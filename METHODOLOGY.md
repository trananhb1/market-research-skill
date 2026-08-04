# Market Research Methodology

Extracted from Fable 5's deep research process for the GeoVault feasibility study (August 2026). This documents how to systematically research the feasibility of a new product or business.

## Architecture: Parallel Multi-Agent Research

The research uses a **4-agent parallel architecture** where each agent specializes in a research domain, followed by a synthesis pass.

```
                    ┌─────────────────┐
                    │  Research Brief  │
                    │  (product desc)  │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────┴────┐  ┌─────┴─────┐  ┌─────┴──────┐  ┌──────────┐
     │ Agent 1:    │  │ Agent 2:  │  │ Agent 3:   │  │ Agent 4: │
     │ Market +    │  │ Compete   │  │ Procure +  │  │ Analogs +│
     │ Funding     │  │ Deep Dive │  │ Targets    │  │ Risks    │
     └────────┬────┘  └─────┬─────┘  └─────┬──────┘  └────┬─────┘
              │              │              │              │
              └──────────────┼──────────────┘              │
                             │                             │
                    ┌────────┴────────┐                    │
                    │  Gap-Fill Pass  │◄───────────────────┘
                    │  (20+ queries)  │
                    └────────┬────────┘
                             │
                    ┌────────┴────────┐
                    │  Synthesis &    │
                    │  Verdict        │
                    └─────────────────┘
```

### Why Parallel Agents

1. **Speed**: 4 agents researching simultaneously vs. sequential queries
2. **Depth**: Each agent runs 15-35 searches in its domain
3. **Independence**: Agents don't bias each other's findings
4. **Coverage**: Total of 100+ queries across all agents

### Agent Specializations

**Agent 1: Market Size & Funding**
- Global market size for the product category
- Number of potential buyers (organizations, governments, etc.)
- Adjacent market sizes for context
- VC/funding landscape for the category
- Revenue benchmarks from comparable companies

**Agent 2: Competitive Landscape**
- Every named competitor — product features, pricing, funding, gaps
- Open-source alternatives
- Adjacent products that could expand into this space
- Competitive positioning matrix

**Agent 3: Procurement & Target Markets**
- How buyers actually purchase in this market
- Per-geography assessment of readiness and demand
- Regulatory requirements (data sovereignty, procurement rules)
- Government marketplace platforms

**Agent 4: Analogs & Risks**
- Companies with similar business models (successful and failed)
- Distribution model precedents
- Documented failure cases and root causes
- Political, currency, and operational risks

---

## Research Principles

### 1. Confidence Tagging

Every factual claim in the output must be tagged:

- **`[CONFIRMED]`** — Directly found in a fetched/viewed primary or reputable secondary source. Include the source URL or name.
- **`[ESTIMATE]`** — Inference, extrapolation, industry knowledge, or from uncertain sources. Clearly state the basis for the estimate.

**Never present an estimate as a confirmed fact.** When analyst reports disagree wildly (e.g., GIS market size ranging $12B to $154B), present the range and explain why.

### 2. Negative Evidence Priority

The research deliberately seeks reasons NOT to proceed:

- Search for "`[product category] startup failed`" and "`[product category] shutdown`"
- Search for "`[incumbent] competitive response smaller competitor`"
- Search for free/open-source alternatives that could undercut the product
- Search for government regulation that could block the business model
- Interview failure postmortems from crowdfunding platforms, TechCrunch, etc.

**Why**: Founder optimism bias is the default. The most valuable research output is the kill risk the founder hasn't considered.

### 3. Primary Source Preference

Source hierarchy (most to least reliable):

1. Company pricing/product pages (current, authoritative)
2. SEC/regulatory filings (audited, legally binding)
3. Government portals and official statistics
4. Reputable tech press (TechCrunch, AEC Magazine, etc.)
5. Industry analyst reports (useful for trends, unreliable for exact numbers)
6. Blog posts and opinion pieces (useful for qualitative insights only)
7. AI-generated summaries and content farms (avoid entirely)

### 4. Multiple Source Triangulation

For quantitative claims (market sizes, pricing, entity counts):

- Seek 2-3 independent sources
- When sources conflict, present the range and explain likely reasons
- Prefer the narrower/more conservative estimate unless the broader one is better sourced
- Note when only one source exists for a claim

### 5. No Fabricated TAM

If reliable market size data doesn't exist for the exact segment:

- State that explicitly: "No analyst report covers this exact segment"
- Provide bounded estimates: "The adjacent X market is $Y; this segment is likely Z% of that"
- Name what validation would be needed: "Talk to N buyers to estimate willingness-to-pay"

**Never fill a gap with a confident-sounding number.** A calibrated "we don't know" is more useful than a fabricated "$3.2B TAM."

---

## Search Strategy

### Query Templates by Research Area

**Market Size:**
```
"[category] market size [year] [year+1] CAGR forecast billion"
"number of [buyer type] [region] by country"
"[category] spending budget survey [buyer type]"
"[government program] [country] funding digital [year]"
```

**Competitive Landscape:**
```
"[competitor name] pricing [year]"
"[competitor name] features review"
"[product category] startup SaaS [year]"
"[action verb] [input format] [output] web 3D map planning startup"
"open source alternative to [competitor]"
```

**Procurement:**
```
"government software procurement cycle length sales cycle [category]"
"data sovereignty requirements [country] [data type]"
"[country] government marketplace digital procurement platform"
"SaaS companies selling to local government successfully"
```

**Target Markets:**
```
"[country] [relevant program/mandate] digital status [year]"
"[country] local government technology adoption readiness"
"[country] number of [administrative unit] municipalities"
"[country] payment methods [year] credit card mobile wallet"
```

**Failure Cases:**
```
"[category] startup failed shutdown [year range]"
"[incumbent] competitive response crush smaller competitor"
"gov-tech civic-tech failure reasons investor"
"[country] corruption procurement risk CPI"
```

### Source Validation

After finding a claim via search, validate by:

1. **Fetch the actual page** (WebFetch) — don't trust search snippets
2. **Check the date** — data older than 2 years may be stale
3. **Check the author's incentive** — analyst reports selling consulting, competitors trashing rivals
4. **Cross-reference** — if one source says X, search for "[competitor to source] + same topic"

---

## Output Structure

The final report follows this structure:

```markdown
# [Product] Feasibility Research

**Date:** [Month Year]
**Prepared for:** [Founder name]
**Product:** [One-line description]
**Status:** Deep feasibility study based on web research

## 1. Market Size & Demand
### 1.1 Number of potential buyers
### 1.2 Market size (with source variance noted)
### 1.3 Adjacent/related markets
### 1.4 Demand signals (programs, mandates, funding)

## 2. Competitive Landscape
### 2.x [One subsection per competitor]
### Summary table: advantage vs. disadvantage

## 3. Procurement Reality
### 3.1 How buyers purchase
### 3.2 Marketplace platforms
### 3.3 Successful precedents
### 3.4 Regulatory requirements

## 4. Target Markets Assessment
### 4.x [One subsection per geography]
### Each rated: LOW / MEDIUM / HIGH attractiveness

## 5. Similar Business Models
### 5.x [Analog companies and what transfers]

## 6. Risks & Failure Modes
### 6.x [Each risk with comparable failure case]

## 7. Funding & Revenue Benchmarks
### 7.1 Pricing comparables table
### 7.2 Revenue benchmarks by stage
### 7.3 Fundability assessment
### 7.4 Bootstrap vs. VC recommendation

## 8. Feasibility Verdict
### GO / NO-GO / CONDITIONAL GO
### The case FOR (numbered, evidence-backed)
### Critical caveats (kill risks)
### Recommended first steps

## 9. Research Methodology
### Searches conducted (by category)
### Key sources fetched
### Data quality notes
```

---

## Customization Points

When adapting this methodology for different products/markets:

1. **Agent count**: 4 is default. For simpler products (B2C SaaS), 2-3 may suffice. For complex markets (regulated industries), add a 5th agent for regulatory deep-dive.

2. **Target markets**: Replace the per-geography sections with whatever segmentation matters (verticals, company sizes, use cases).

3. **Procurement section**: Skip for consumer products. Expand for enterprise/government.

4. **Failure cases**: Always include. The most common mistake is skipping this section because "our product is different."

5. **Search depth**: Aim for 15-35 searches per agent. Below 10 is shallow; above 50 hits diminishing returns.

---

## Anti-Patterns to Avoid

1. **Confirmation bias searching**: Only searching for "[product] market opportunity" instead of also searching for "[product] failed" and "[product] problems"

2. **Analyst report worship**: Taking a single Mordor Intelligence or Grand View Research number as gospel. These reports are marketing tools for their consulting services. Always triangulate.

3. **Extrapolating from total market to addressable**: "The GIS market is $12B therefore our $49/mo SaaS will capture X%" — this math is meaningless without segmentation.

4. **Ignoring free alternatives**: If an open-source tool does 80% of what the product does, that's the real competitor, not the enterprise incumbent.

5. **Treating estimates as facts after writing them down**: A number in a document feels more real than a number in conversation. Tag everything.

6. **Skipping the "who failed and why" section**: This is the highest-ROI research. One well-documented failure (Cityzenith for GeoVault) shapes strategy more than ten market-size estimates.
