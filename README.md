# US Industrial Construction Permits Feed CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Commercial Building Permit v2 Directory** (1,388,727 total rows across US municipal commercial and industrial building permit lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=us-building-permit-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Industrial Construction Permits Feed"
```

## Sample Schema

Columns: `permit_number`, `metro_label`, `state_name`, `country_name`, `type_label`, `work_type`, `status_label`, `value_display`, `issued_date`, `source_url`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/us-building-permit-v2-lists/new-york
* Browse the complete family catalog: https://specstream.ai/data/us-building-permit-v2-lists
* Pricing comparison (Dodge ConstructConnect Alternative Data Pricing 2026): https://specstream.ai/dodge-constructconnect-alternative-data-pricing-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
