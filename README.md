[Global Aml Screening Index](https://apify.com/ntriqpro/global-aml-screening-index?fpr=data)

# Global AML Screening Index

Real-time AML (Anti-Money Laundering) compliance risk screening for any country.

## Purpose

This Actor provides comprehensive AML compliance screening by aggregating 4 authoritative data sources:

- **OFAC Sanctions** - Current US Treasury sanctions programs
- **World Bank WGI** - Governance indicators (corruption, rule of law, political stability)
- **GDELT** - AML-related news sentiment and volume (past 30 days)
- **State Department** - Travel advisory levels (proxy for geopolitical risk)

Produces a single **AML Risk Score (0-100)** with component weights:

1. OFAC Active Sanctions (40%)
2. State Department Advisory Level (30%)
3. World Bank Governance (20%)
4. GDELT AML News Volume (10%)

## Input

### Required

- **countryCode** (string) — Two-letter ISO country code (e.g., `RU`, `KP`, `US`, `SG`)

## Output

```
{
  "query": {
    "countryCode": "RU"
  },
  "ofac": {
    "activeSanctionsPrograms": 1,
    "isActivelySanctioned": true,
    "programs": ["Russia Sanctions (OFAC)"]
  },
  "worldBankWGI": {
    "controlOfCorruption": -0.78,
    "ruleOfLaw": -0.65,
    "politicalStability": -1.23
  },
  "gdelt": {
    "newsCount30d": 520,
    "avgTone": -4.2,
    "sources": [
      {
        "title": "Russia sanctions impact...",
        "url": "...",
        "publishDate": "2024-01-15"
      }
    ]
  },
  "stateDept": {
    "advisoryLevel": 4,
    "levelLabel": "Do Not Travel"
  },
  "amlRiskScore": 87,
  "dataAvailability": {
    "ofac": true,
    "wgi": true,
    "gdelt": true,
    "stateDept": true
  },
  "successfulSourceCount": 4,
  "sources": [
    {
      "name": "US Treasury OFAC",
      "url": "https://sanctionssearch.ofac.treasury.gov",
      "license": "Public Domain",
      "attribution": "Data source: US Treasury OFAC (Public Domain)"
    },
    ...
  ],
  "disclaimer": "...",
  "timestamp": "2024-01-20T10:30:45.123Z"
}
```

## Pricing

- **Pay-Per-Event**: $0.22 per successful query
- Charged only when at least 1 data source returns successful data
- No charge if all sources fail

## Data Sources & Licenses

| Source | License | Attribution |
| --- | --- | --- |
| US Treasury OFAC | Public Domain (17 U.S.C. § 105) | Data source: US Treasury OFAC (Public Domain) |
| The World Bank WGI | CC-BY 4.0 | Data source: The World Bank (CC BY 4.0) |
| GDELT Project | CC-BY 4.0 | Data source: The GDELT Project (CC BY 4.0) |
| State Department | Public Domain | Data source: US Department of State (Public Domain) |

## Legal Disclaimer

⚠️ **NOT AML, compliance, legal, or investment advice.**

- Does NOT replace official KYC/AML/sanctions screening procedures
- Does NOT constitute regulatory compliance certification
- Does NOT recommend business decisions or counterparty risk ratings
- Users must perform independent compliance verification per local regulations

This Actor aggregates publicly available data for informational purposes only. All data is redistributed under original license terms with attribution.

## Use Cases

- **Compliance Risk Assessment** — Quick screening of new counterparties by country
- **Geopolitical Risk Monitoring** — Track changes in sanctions/advisory status
- **Due Diligence** — Initial AML risk assessment before deeper investigation
- **Portfolio Risk** — Monitor compliance exposure by country of operation
- **Regulatory Reporting** — Historical record of AML risk assessment

## Examples

### Russia (High Risk)

```
Country Code: RU
AML Risk Score: 87 (Very High)
OFAC: Active sanctions (Russia Sanctions)
Travel Advisory: Level 4 (Do Not Travel)
Governance: Low (rule of law -0.65)
AML News: 520 articles in 30 days, avg tone -4.2
```

### Singapore (Low Risk)

```
Country Code: SG
AML Risk Score: 15 (Low)
OFAC: No active sanctions
Travel Advisory: Level 1 (Normal Precautions)
Governance: High (rule of law +1.23)
AML News: 8 articles in 30 days, avg tone -0.5
```

## Notes

- OFAC data is hardcoded with current active programs (updated at deployment)
- World Bank WGI data lags 1-2 years (latest available 2023 data)
- GDELT sentiment is machine-interpreted; review actual articles for context
- State Department advisories are hardcoded based on official levels
- All results should be verified against authoritative sources before legal decisions

## Support

For issues, data corrections, or feature requests, contact: [contact@ntriq.co.kr](mailto:contact@ntriq.co.kr)

---

## 🔗 Related Actors by ntriqpro

Extend this actor with the ntriqpro intelligence network:

- [**compliance-intel-mcp**](https://apify.com/ntriqpro/compliance-intel-mcp) — MCP server aggregating global compliance & sanctions data
- [**ofac-sanctions-screener**](https://apify.com/ntriqpro/ofac-sanctions-screener) — US Treasury OFAC sanctions list screening
- [**eu-sanctions-monitor**](https://apify.com/ntriqpro/eu-sanctions-monitor) — EU consolidated sanctions list monitoring

## ⭐ Love it? Leave a Review

Your rating helps professionals discover this actor. [Rate it here](https://apify.com/ntriqpro/global-aml-screening-index/reviews).