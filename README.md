# CCPA ADMT 2027, Sec-GPC & iOS PrivacyInfo.xcprivacy Auditor

![CCPA ADMT 2027, Sec-GPC & iOS PrivacyInfo Auditor](media/banner.png)

- **Install on VS Code Marketplace**: [marketplace.visualstudio.com/items?itemName=flyinghippo.ccpa-admt-ai-privacy-manifest-auditor](https://marketplace.visualstudio.com/items?itemName=flyinghippo.ccpa-admt-ai-privacy-manifest-auditor)
- **Install on Open VSX (Cursor / Windsurf / VSCodium)**: [open-vsx.org/extension/flyinghippo/ccpa-admt-ai-privacy-manifest-auditor](https://open-vsx.org/extension/flyinghippo/ccpa-admt-ai-privacy-manifest-auditor)
- **GitHub Marketplace Action**: [github.com/marketplace/actions/ccpa-admt-2027-sec-gpc-ios-privacyinfo-auditor](https://github.com/marketplace/actions/ccpa-admt-2027-sec-gpc-ios-privacyinfo-auditor)
- **Free Companion Web Tool**: [tryouraitools.com/tools/ca-admt-gpc-notice-grader/](https://tryouraitools.com/tools/ca-admt-gpc-notice-grader/?utm_source=github&utm_medium=readme&utm_campaign=exp018_admt_privacy)

```bash
code --install-extension flyinghippo.ccpa-admt-ai-privacy-manifest-auditor
```


Protect **Cursor, Windsurf, Claude Code, and VS Code** codebases ahead of **January 1, 2027 California CCPA ADMT enforcement** (`$2,849-$8,547/violation`), live **Sec-GPC / Global Privacy Control** audits, and **Apple App Store `PrivacyInfo.xcprivacy`** Required Reason API checks.

| Tier | Capabilities Included | Price | Instant Action (Company Card VAT Receipt) |
| :--- | :--- | :---: | :--- |
| **Free Local + Generators** | Unlimited CCPA ADMT, `PrivacyInfo.xcprivacy` & `gpc.json` scan + Free Starter Generators + 2 free calls/day per IP live `Sec-GPC` check | `$0` | Built-In |
| **30-Day Solo Pass** | **1,000 live `Sec-GPC` URL checks/30d** + **SARIF 2.1.0 & Legal Ops Markdown Audit Export** (one-time, zero auto-renew) | **`$9` / 30d** | [Get $9 30d Solo Pass via Creem](https://www.creem.io/product/prod_2yrRHr0OZdowtBmDmryynL?utm_source=github&utm_medium=readme&utm_campaign=exp018_admt_privacy) |
| **CCPA ADMT Notice Kit** | Ready-to-publish 2027 CA Pre-Use Notice, Opt-Out Modal & ADMT Risk Assessment Workbook | **Creem Direct** | [Get ADMT Legal Ops Kit](https://www.creem.io/product/prod_2aFwfluO92dDHwNnLTdLkC?utm_source=github&utm_medium=readme&utm_campaign=exp018_admt_privacy) |
| **90-Day Team Pass (Up to 5 Devs)** | **15,000 shared live checks/90d** across all Track B compliance gateways + SARIF CI export (one-time, zero auto-renew, single VAT receipt) | **`$49` / 90d** | [Get $49 Team Pass (5 Devs)](https://www.creem.io/product/prod_1CENIyBiLdpYRZkObnGTce?utm_source=github&utm_medium=readme&utm_campaign=exp018_admt_privacy) · [Starter Pack ($9)](https://www.creem.io/product/prod_4PLpRylHKkJvatLkeJQiUX?utm_source=github&utm_medium=readme&utm_campaign=exp018_admt_privacy) |

> **Company Card Friendly (1-Field Key, Zero Account Required):**
> - **Interactive CA ADMT & GPC Notice Grader**: [tryouraitools.com/tools/ca-admt-gpc-notice-grader/](https://tryouraitools.com/tools/ca-admt-gpc-notice-grader/?utm_source=github&utm_medium=readme&utm_campaign=exp018_admt_privacy)
> - **Instant Activation & Expense Approval**: Paste `ch_...` via `CCPA ADMT & Privacy: Activate Starter Pass Key` (or [/claim](https://einvoice-api.tryouraitools.com/claim)), and run `CCPA ADMT & Privacy: Copy Manager Expense Note` for instant Creem PDF/VAT receipt reimbursement copy.

## Companion GitHub Action (`@v1`)

```yaml
name: CCPA ADMT, Sec-GPC & PrivacyInfo Audit
on: [pull_request]
jobs:
  privacy-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: xiaomo945/ccpa-admt-ai-privacy-manifest-auditor@v1
        with:
          target-dir: '.'
          sarif-output: '.admt-privacy-audit/report.sarif.json'
          fail-on-critical: 'true'
```

## License

MIT

## 2027 California CPPA ADMT Quick Reference
- Free Public Checklist (Jan 1 Active): [CA CPPA ADMT Pre-Use Notice & Opt-Out Checklist Gist](https://gist.github.com/xiaomo945/f64bd9bd87842bf64cf2b159d0de47a0) | [All 22 Q1 Compliance Checklists](https://gist.github.com/xiaomo945/1f9313d6413dcced0ee33b0f5e3bfce5)

## 2027 US Global Privacy Control (`Sec-GPC: 1`) Empirical Audit
- Study #16 (`n=150` live A/B header audit): [Sec-GPC: 1 Compliance Audit Gist](https://gist.github.com/xiaomo945/76ac47916a4919ea413a18f240f6e94d) | [All 24 Free Q1 Compliance Checklists](https://gist.github.com/xiaomo945/1f9313d6413dcced0ee33b0f5e3bfce5)

- **2027 Colorado SB 26-189 ADMT & Top 20 Free PDF Bundle**: [Colorado SB 26-189 (4 CCR 904-6) Checklist (DP-33)](https://gist.github.com/xiaomo945/bdff1e69ef3365ef596a010cdb30ba84) · [Download Top 20 Free PDF Bundle ZIP](https://github.com/xiaomo945/us-compliance-validator-mcp/releases/download/v2027.1-free-compliance-bundle/Top20-Free-2027-Compliance-CheatSheets-PDF-Bundle.zip) · [All 30 Free Checklists](https://gist.github.com/xiaomo945/1f9313d6413dcced0ee33b0f5e3bfce5)
- **Live Study #16 Canonical Report (`Sec-GPC: 1` n=150 Differential Audit)**: [Read Full Report](https://tryouraitools.com/research/jan-2027-sec-gpc-ab-differential-tracker-audit/) | [Zero-JS Partner Compliance Widgets](https://tryouraitools.com/partners/widgets/)

- **2027 California AB 2013 GenAI Disclosure & Top 22 PDF Bundle**: [CA AB 2013 12-Element Checklist (DP-34)](https://gist.github.com/xiaomo945/def7cd29c719530a87b37490b84804f3) · [Download Top 22 Free PDF Bundle ZIP (44 Files)](https://github.com/xiaomo945/us-compliance-validator-mcp/releases/download/v2027.1-free-compliance-bundle/Top22-Free-2027-Compliance-CheatSheets-PDF-Bundle.zip) · [All 32 Free Checklists](https://gist.github.com/xiaomo945/1f9313d6413dcced0ee33b0f5e3bfce5)

- **2027 AU Privacy Act ADM & Texas TRAIGA Checklists + Top 24 PDF Bundle**: [Australia APP 1.7-1.9 ADM (DP-36)](https://gist.github.com/xiaomo945/2a69368cd16cb6b34f22168248cb5fe2) · [Texas HB 149 TRAIGA & SB 1188 Health AI (DP-37)](https://gist.github.com/xiaomo945/8511e07169da7997f63c5221a7b4b44b) · [Download Top 24 Free PDF Bundle ZIP (48 Files)](https://github.com/xiaomo945/us-compliance-validator-mcp/releases/download/v2027.1-free-compliance-bundle/Top24-Free-2027-Compliance-CheatSheets-PDF-Bundle.zip) · [All 34 Free Checklists](https://gist.github.com/xiaomo945/1f9313d6413dcced0ee33b0f5e3bfce5)
- **Offline Compliance Kit (Gumroad Mirror)**: [DP-25 California CPPA ADMT Compliance Pack ($29)](https://9062378722276.gumroad.com/l/2027-california-cppa-admt-compliance-pack?utm_source=github_readme)

- **California AI Transparency Act SB 942 / AB 853 / C2PA + Top 34 Free PDF Bundle**: [CA AI Transparency Checklist (DP-47)](https://gist.github.com/xiaomo945/aa720d803bcacdc5474378fdcde03b65) · [Download Top 34 Free PDF Bundle ZIP (68 Files)](https://github.com/xiaomo945/us-compliance-validator-mcp/releases/download/v2027.1-free-compliance-bundle/Top34-Free-2027-Compliance-CheatSheets-PDF-Bundle.zip) · [All 45 Free Checklists](https://gist.github.com/xiaomo945/1f9313d6413dcced0ee33b0f5e3bfce5)
- **California Jan 1, 2027 AI Transparency SB 942 / C2PA Provenance Pack (Gumroad)**: [DP-47 Pack ($29)](https://9062378722276.gumroad.com/l/2027-california-caita-sb942-sb1000-c2pa-provenance-pack?utm_source=github_readme)

### Production Compliance Kit (Optional, Standard Pricing)
- **2027 CA/CO ADMT & AI Privacy Audit Kit ($19)**: Editable notice templates, risk-assessment worksheets, and opt-out implementation checklists available at [Creem](https://www.creem.io/product/prod_6KK2fVLjTb5Un9J1yOlbY1).

## Feedback & Reviews

Found a real issue caught before CI or production? Please [leave a quick review on VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=flyinghippo.ccpa-admt-ai-privacy-manifest-auditor&ssr=false#review-details) (or open a GitHub issue) so we can prioritize new checks.
