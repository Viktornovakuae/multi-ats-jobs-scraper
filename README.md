# Multi-ATS Jobs & B2B Hiring Signals Scraper (No Cookies)

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-FF9900?style=for-the-badge&logo=apify&logoColor=white)](https://apify.com/viktornovakuae/multi-ats-jobs-hiring-signals?fpr=1q038u)
[![MCP Ready](https://img.shields.io/badge/MCP-Ready-38BDF8?style=for-the-badge)](https://mcp.apify.com/?tools=viktornovakuae/multi-ats-jobs-hiring-signals)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)

Extract structured open roles, departments, locations, salary bands, and B2B buying signals across **5 major Applicant Tracking Systems** (`Greenhouse`, `Lever`, `Ashby`, `Workable`, and `SmartRecruiters`) directly from public JSON endpoints — **zero LinkedIn cookies, zero browser bans**.

## Quick Start (Python)
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")
run = client.actor("viktornovakuae/multi-ats-jobs-hiring-signals").call(run_input={
    "companies": ["stripe", "linear", "figma"],
    "keywordFilter": "Account Executive",
    "maxJobsPerCompany": 15
})
for job in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(job)
```

## Quick Start (MCP for Claude / Cursor)
```json
{
  "mcpServers": {
    "multi-ats-jobs": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=viktornovakuae/multi-ats-jobs-hiring-signals,viktornovakuae/b2b-contact-email-validator"
    }
  }
}
```

## Related Workflows & Docs
- **Run live in browser (Free demo included):** https://apify.com/viktornovakuae/multi-ats-jobs-hiring-signals?fpr=1q038u
- **Pair with DNS MX Email Validator:** https://apify.com/viktornovakuae/b2b-contact-email-validator?fpr=1q038u
- **n8n & Make.com Templates:** https://github.com/Viktornovakuae/apify-b2b-ai-n8n-actors
- **Architecture Guide:** https://dev.to/viktornovakuae/how-to-build-a-cookie-free-b2b-lead-pipeline-ats-hiring-signals-live-dns-mx-email-validation-4da
