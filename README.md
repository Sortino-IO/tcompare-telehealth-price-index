# T-Compare US Telehealth Price Index

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25399713.svg)](https://doi.org/10.5281/zenodo.25399713)

Verified cash-pay pricing for US online telehealth clinics across testosterone replacement therapy (TRT), enclomiphene, sermorelin, and GLP-1 weight-loss programs. Prices were checked against each provider's public page in December 2026. Fields a provider does not publish are left blank rather than estimated.

Live interactive index: https://www.t-compare.com/data

Methodology: https://www.t-compare.com/methodology

## Summary

| Category | Clinics | Treatment rows | Advertised monthly price (min / median / max, USD) |
|---|---|---|---|
| TRT | 39 | 62 | 28 / 149 / 395 |
| Enclomiphene | 25 | 26 | 42 / 131.47 / 213.21 |
| Sermorelin | 5 | 6 | 69 / 134 / 199 |
| GLP-1 | 12 | 20 | 59 / 136.50 / 299 |
| **Total** | **54 distinct clinics** | **114** | |

Some clinics appear in more than one category, so the category clinic counts add up to more than 54.

## Files

- `data/tcompare-clinic-prices.csv`: 114 rows plus a header row.
- `data/tcompare-clinic-prices.json`: the same 114 rows with dataset metadata, publisher details, and regulatory reference URLs.

Each row includes the clinic name, medication, dosage form, FDA approval vs compounding status with a DailyMed (US National Library of Medicine) or FDA source URL, advertised monthly price, billing commitment, membership fees, published lab costs, a 12-month all-in cost estimate with its formula, the official provider source URL, and the verification date.

Direct downloads:

- JSON: https://www.t-compare.com/data/tcompare-clinic-prices.json
- CSV: https://www.t-compare.com/data/tcompare-clinic-prices.csv

## Public MCP server for AI assistants

A free, read-only remote MCP server (Streamable HTTP, JSON-RPC 2.0 over POST, protocol versions 2025-03-26 and 2024-11-05). No authentication required.

- Endpoint: `https://www.t-compare.com/api/mcp`
- Discovery (GET): https://www.t-compare.com/api/mcp
- Docs: https://www.t-compare.com/data

Tools:

| Tool | What it does |
|---|---|
| `compare_clinics` | Compare clinics by treatment category (`trt`, `enclomiphene`, `sermorelin`, `glp1`), optional monthly budget cap, and optional US state. |
| `find_medication_prices` | Find clinics offering a specific medication (for example enclomiphene, testosterone cypionate, sermorelin, semaglutide, tirzepatide). |
| `get_clinic_details` | Get full verified pricing, lab costs, billing terms, state availability, and HSA/FSA notes for one clinic. |
| `get_fda_and_telehealth_rules` | Get FDA approval vs compounding status with DailyMed/FDA links and current DEA telemedicine controlled-substance rules. |

Example request:

```bash
curl -s https://www.t-compare.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_clinics","arguments":{"category":"trt","limit":3}}}'
```

To list tools, send `{"jsonrpc":"2.0","id":1,"method":"tools/list"}` to the same endpoint.

## License and citation

The data is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) together with the [T-Compare Price Data License](https://www.t-compare.com/data-license): credit T-Compare with a link to the source page, and keep the check date with any figures you reuse. See `LICENSE`.

Suggested citation:

> T-Compare (2026). T-Compare US Telehealth Price Index: TRT, Enclomiphene, Sermorelin, and GLP-1 Clinic Pricing. Version 2026.12. https://www.t-compare.com/data. Licensed under CC BY 4.0.

DOI: [10.5281/zenodo.25399713](https://doi.org/10.5281/zenodo.25399713) (Zenodo record: https://zenodo.org/records/25399713)

The price data is informational only and is not medical advice.
