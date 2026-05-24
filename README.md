# Codex Equity Research Skill

An investor-grade equity and industry research workflow for Codex.

This skill is designed for public-market analysis tasks such as industry reports, company deep dives, fund-manager briefings, investment memos, supply-chain analysis, valuation framing, stock-move explanations, and rigorous reorganization of WeChat, broker, or market narratives.

## What It Does

- Extracts and verifies claims from articles, screenshots, broker summaries, filings, and user notes.
- Builds industry maps, technical structure, cost stacks, supply-demand analysis, and profit-pool views.
- Decomposes public companies by segment, revenue drivers, margin structure, cash flow, capacity, customers, catalysts, and risks.
- Forces quantified driver bridges and scenario tables before conclusions.
- Marks weak evidence explicitly instead of treating market narratives as verified facts.

## Best Used For

- "Build me a fund-manager briefing on this industry."
- "Re-rank this sector and explain the investable chain."
- "Verify this WeChat article and turn it into a rigorous equity research note."
- "Explain why this stock has rallied and what expectations are priced in."
- "Break down cost structure, technical structure, upstream/downstream players, and valuation."

## Structure

```text
equity-research/
  SKILL.md
  agents/
    openai.yaml
  references/
    report-template.md
    quant-models.md
    source-policy.md
```

## Installation

Copy this repository folder into your Codex skills directory:

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\equity-research"
```

Restart Codex so the skill is discovered.

If you use a custom `CODEX_HOME`, copy it to:

```text
$CODEX_HOME/skills/equity-research
```

## Recommended Companion Skills

This skill works best with:

- `verifying` for source discipline and claim verification.
- `pdf` for extracting filings and broker reports.
- `jupyter-notebook` for calculations, return tables, valuation scenarios, and sensitivity analysis.
- `spreadsheets` when an Excel workbook or structured financial model is needed.

## Evidence Policy

The skill prefers official filings, company announcements, exchange disclosures, regulator data, IR materials, downloaded PDFs, and traceable market data. Broker summaries, WeChat posts, media articles, and channel checks are treated as leads unless the original source is available.

## License

MIT.
