# Ireland CRO Dublin Active LTD Firms 2026

Structured zero PII sample of active Dublin private companies limited by shares from the Irish Companies Registration Office, with CRO numbers, registration dates, annual return dates, and source URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **111,330 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (111,330 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/ie-cro-company-lists/ie-normal-ltd-private-company-limited-by-shares-in-dublin
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/ie-cro-company-lists/ie-normal-ltd-private-company-limited-by-shares-in-dublin.md
* **Browse all slices in this family:** https://specstream.ai/data/ie-cro-company-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `company_number` | Verified field from SpecStream |
| `name` | Verified field from SpecStream |
| `company_type` | Verified field from SpecStream |
| `status` | Verified field from SpecStream |
| `county` | Verified field from SpecStream |
| `reg_date` | Verified field from SpecStream |
| `last_ar` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
