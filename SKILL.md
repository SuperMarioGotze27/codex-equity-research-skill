---
name: equity-research
description: Investor-grade equity and industry research workflow for public-market analysis. Use when the user asks for an industry report, company deep dive, fund-manager briefing, investment memo, sell-side style report, sector/company re-ranking, valuation, catalysts, risks, quantitative driver analysis, cost structure, supply chain, technical structure, financial model, peer comparison, stock-move explanation, or asks to verify and reorganize market/WeChat/broker research into a rigorous report.
---

# Equity Research

## Goal

Produce investor-grade industry and company research that a portfolio manager can use in discussion. Prioritize quantified drivers, evidence quality, source traceability, peer comparison, valuation framing, catalysts, and explicit反证指标 / disconfirming evidence. Write in the user's language, usually Chinese.

## Use With Other Skills

- Use `verifying` discipline for claims, numbers, charts, quotes, and market narratives.
- Use `pdf` when source reports, annual reports, filings, or broker PDFs need extraction.
- Use `jupyter-notebook` or local data scripts when the task needs tables, returns, sensitivity analysis, or model calculations.
- Use `spreadsheets` when the user wants an Excel workbook or structured model.

## Default Workflow

1. **Scope the question.** Identify industry, company, tickers, market, time point, and target audience. If missing, make conservative assumptions and state them.
2. **Build a claim ledger.** Extract claims from user links, screenshots, reports, and notes. Label each claim as fact, estimate, market narrative, or inference.
3. **Collect sources.** Prefer official filings, exchange disclosures, company IR, regulator data, audited financials, investor presentations, earnings transcripts, reputable data providers, and primary industry sources. Use media or broker summaries only as secondary leads unless the full report is available.
4. **Create a data ledger.** Store downloaded/source files and a simple table of figures, dates, definitions, units, and links. Time-lock market prices and financials.
5. **Map the industry.** Cover value chain, technical architecture, cost stack, supply-demand, pricing power, inventory/lead times, customer concentration, and competitive structure.
6. **Analyze the company.** Decompose revenue, margin, cash flow, capex, capacity, customer adoption, product mix, and management disclosures. Separate old business cash-flow support from new-business optionality.
7. **Quantify drivers.** Build simple bridges and sensitivities before writing conclusions: volume x ASP, share x TAM, revenue x gross margin, market cap / implied earnings, peer relative performance.
8. **Write the briefing.** Lead with the conclusion and what would change the conclusion. Use tables aggressively; keep prose dense and decision-oriented.
9. **Self-check.** Reconcile every important number to a source, flag unverified claims, and include反证指标 / disconfirming evidence.

## Required Output Structure

For a full report, use this order unless the user asks otherwise:

1. Executive takeaways
2. What changed / why now
3. Source and claim-verification table
4. Industry map and technical structure
5. Supply-demand and pricing cycle
6. Cost structure and profit pool
7. Company deep dive
8. Financial model / driver bridge / sensitivity
9. Peer comparison and stock performance
10. Valuation and implied expectations
11. Catalysts, risks, and反证指标 / disconfirming evidence
12. Appendix: data ledger and source links

For a quick answer, compress the same logic into: conclusion, evidence, numbers, risks, follow-up data needed.

## Quant Standards

- Always show the formula behind a derived figure.
- Use absolute values and growth rates together when possible.
- For stock moves, include at least YTD, 1-month or month-to-date, and 1-year returns if data is available.
- For valuation, show market cap, trailing earnings, forward or annualized earnings if available, and the implied profit needed to justify the valuation.
- For cost structure, distinguish company-specific disclosed cost components from industry-level inferred cost stacks.
- For TAM, use source TAM when available; otherwise frame as scenario, not verified fact.

## Evidence Labels

Use these labels in the claim ledger:

- **Verified**: Supported by official filing, company disclosure, regulator/exchange data, downloaded report, or reliable data provider.
- **Partially verified**: Direction is supported, but exact number, scope, or definition is not.
- **Unverified**: Could not locate primary evidence.
- **Inference**: Analyst reasoning from verified components.
- **Market narrative**: Relevant to price action but not independently verifiable as fact.

Never silently turn secondary-source numbers into verified facts. If a broker report is cited but not available in full, say so and downgrade the claim.

## References

Load these only when needed:

- `references/report-template.md`: Full report skeleton and table patterns.
- `references/quant-models.md`: Common formulas and sensitivity table patterns.
- `references/source-policy.md`: Evidence hierarchy and China/HK/US source checklist.
