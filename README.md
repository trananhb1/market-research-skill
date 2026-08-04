# Market Research Skill

A reusable Claude Code skill for deep market feasibility research using Fable 5's multi-agent parallel research methodology.

## What It Does

Takes a product concept and produces a comprehensive, source-backed feasibility report covering:

1. **Market Size & Demand** — TAM/SAM with source triangulation
2. **Competitive Landscape** — deep product/pricing/gap analysis
3. **Procurement Reality** — how buyers actually buy in this market
4. **Target Market Assessment** — per-geography readiness scoring
5. **Analog Companies** — business model precedents
6. **Risks & Failure Modes** — negative evidence prioritized
7. **Funding & Revenue Benchmarks** — pricing comparables, fundability
8. **Feasibility Verdict** — go/no-go with critical caveats
9. **Research Methodology** — full audit trail of searches and sources

## Usage

```
/market-research <product description>
```

Or invoke from Claude Code:

```
claude "use the market-research skill to evaluate [product idea]"
```

## Methodology

See [METHODOLOGY.md](METHODOLOGY.md) for the full research framework extracted from Fable 5's approach.

## Example Output

See [examples/geovault.md](examples/geovault.md) — the original GeoVault feasibility study that produced this skill.

## Key Principles

- **Every claim tagged** `[CONFIRMED]` or `[ESTIMATE]` — no unqualified assertions
- **Negative evidence prioritized** — deliberately seek failure cases to counter founder bias
- **Primary sources preferred** — company pricing pages, government portals, SEC filings over blog posts
- **Multiple source triangulation** — 2-3 independent sources for quantitative claims
- **No fabricated TAM** — if the data doesn't exist, say so instead of inventing a number

## License

MIT
