# State of Commercial Web Performance, Technical SEO & AI/AEO Readiness in Egypt & GCC (2026)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Dataset: 50 Sites](https://img.shields.io/badge/Cohort-50%20Egypt%20%26%20GCC%20Sites-emerald.svg)](data/egypt-gcc-benchmark-2026-anonymized.csv)
[![Measured: Dec 2026](https://img.shields.io/badge/Measured-2026--12--14-informational.svg)](data/egypt-gcc-benchmark-2026-summary.json)

> **Open-Data Primary Research by [DoGether Tech (دوجيذر تك)](https://dogethertech.com)**
> *Anonymized, reproducible technical benchmark measuring 50 real public commercial websites across **Egypt (30)** and **GCC — Saudi Arabia & UAE (20)** spanning 5 core business sectors.*

---

## Executive Highlights (Key Findings — December 2026)

1. **55.0% of analyzable commercial websites exceed `1,000 ms` TTFB** (Egypt: **62.5%** vs. GCC: **43.8%**), with an overall median TTFB of **`1,144 ms`** (Egypt **`1,329 ms`** vs. GCC **`993 ms`**). Only **15.0%** respond in `< 500 ms`, and **`0%`** of audited Real Estate and Healthcare sites achieved `< 500 ms`.
2. **76.0% still lack an AI-native `/llms.txt` discovery file:** Only **24.0%** (`12/50` — `23.3%` Egypt, `25.0%` GCC) publish a valid `llmstxt.org`-compliant `/llms.txt`, while **10.0%** explicitly restrict AI crawlers (`GPTBot` / `OAI-SearchBot`) in `robots.txt`.
3. **40.0% ship ZERO JSON-LD Structured Data (`application/ld+json`):** While E-Commerce leads at `100%`, **66.7%** of Travel & Tourism sites and **55.6%** of B2B Tech/Fintech sites publish no JSON-LD schema on their homepage.
4. **50.0% of Egyptian commercial homepages lack an SSR `<h1>` tag** in initial HTML (largely driven by client-side SPA hydration and missing semantic hierarchy), compared to **93.8%** SSR `<h1>` presence in GCC.
5. **Only 22.5% expose a direct WhatsApp CTA in initial HTML** (`16.7%` Egypt, `31.3%` GCC, `0%` B2B Tech/Fintech), despite WhatsApp serving as the primary commercial lead channel across MENA.

---

## Regional Comparison Table (Egypt vs. GCC)

| Technical Metric | Overall (`n=50`, `40` analyzable) | Egypt (`n=30`, `24` analyzable) | GCC (`n=20`, `16` analyzable) |
| :--- | :---: | :---: | :---: |
| **Median TTFB (ms)** | **1,144 ms** | 1,329 ms | 993 ms |
| **P90 TTFB (ms)** | **3,766 ms** | 3,766 ms | 3,503 ms |
| **TTFB `< 500 ms`** | **15.0%** | 12.5% | 18.8% |
| **TTFB `>= 1,000 ms`** | **55.0%** | 62.5% | 43.8% |
| **JSON-LD Schema Present** | **60.0%** | 66.7% | 50.0% |
| **`<link rel="canonical">` Present** | **75.0%** | 70.8% | 81.3% |
| **SSR `<h1>` Tag Present** | **67.5%** | 50.0% | 93.8% |
| **Open Graph `og:image` Present** | **62.5%** | 54.2% | 75.0% |
| **`hreflang` Internationalization** | **57.5%** | 58.3% | 56.3% |
| **Explicit Arabic `dir="rtl"` / `lang="ar"`** | **50.0%** | 41.7% | 62.5% |
| **Valid `/llms.txt` (`llmstxt.org` spec)** | **24.0%** | 23.3% | 25.0% |
| **AI Search Bots Restricted (`robots.txt`)** | **10.0%** | 10.0% | 10.0% |
| **Cloudflare Edge Detected** | **48.0%** | 46.7% | 50.0% |
| **Direct WhatsApp CTA in Initial HTML** | **22.5%** | 16.7% | 31.3% |

---

## Sector Breakdown (5 MENA Commercial Verticals)

| Sector | Sites (`Analyzable`) | Median TTFB | TTFB `< 500ms` | JSON-LD Schema | SSR `<h1>` | Valid `/llms.txt` | WhatsApp CTA |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **E-Commerce & Retail** | 11 (9) | **575 ms** | 33.3% | 100.0% | 55.6% | 27.3% | 11.1% |
| **B2B Tech & Fintech** | 10 (9) | **851 ms** | 22.2% | 44.4% | 66.7% | 20.0% | 0.0% |
| **Real Estate & Contracting** | 10 (9) | **1,329 ms** | 0.0% | 55.6% | 77.8% | 30.0% | 44.4% |
| **Travel & Tourism** | 10 (6) | **1,606 ms** | 16.7% | 33.3% | 66.7% | 20.0% | 33.3% |
| **Healthcare & Clinics** | 9 (7) | **1,626 ms** | 0.0% | 57.1% | 71.4% | 22.2% | 28.6% |

---

## الملخص التنفيذي بالعربية — تقرير حالة الأداء والـ SEO وجاهزية الـ AI في مصر والخليج (2026)

أجرت شركة **[دوجيذر تك (DoGether Tech)](https://dogethertech.com)** قياساً تقنياً ميدانياً لعيّنة من **50 موقعاً تجارياً حقيقياً** في **مصر (30 موقعاً)** و**السعودية والإمارات (20 موقعاً)** عبر 5 قطاعات رئيسية (التجارة الإلكترونية، العقارات والمقاولات، السياحة والسفر، الرعاية الصحية، والتقنية والتكنولوجيا المالية) مع **تجهيل كامل للهويات (`Anonymized Cohort IDs`)**:

- **فجوة السرعة (`TTFB`):** **62.5%** من المواقع التجارية المصرية القابلة للتحليل تتجاوز زمن استجابة **1000 مللي ثانية** (متوسط **`1,329 ms`** في مصر مقابل **`993 ms`** في الخليج)، و**0%** فقط من مواقع العقارات والمستشفيات استجابت في أقل من 500 مللي ثانية.
- **فجوة الظهور في محركات الذكاء الاصطناعي (`AEO / GEO`):** **76%** من المواقع التجارية الكبرى لا تمتلك ملف `/llms.txt` متوافق مع معيار `llmstxt.org` حتى ديسمبر 2026، و**40%** لا تحتوي على أي بيانات مهيكلة (`JSON-LD Schema`).
- **فجوة الـ `SSR` في مصر:** **50%** من الصفحات الرئيسية للمواقع المصرية تفتقد وسم `<h1>` في كود HTML الأولي (مقابل **93.8%** في الخليج)، وهو ما يضعف الفهم الدلالي لمحركات البحث ونماذج الـ AI.
- **فجوة التحويل عبر واتساب:** **22.5%** فقط توفّر رابط تواصل واتساب مباشر داخل الـ HTML الأولي (`16.7%` في مصر).

---

## Methodology & Data Integrity

- **Measurement Timestamp:** `2026-12-14T19:53:43Z`
- **Protocol:** Single polite HTTP `GET` request per endpoint (`/`, `/robots.txt`, `/llms.txt`) from a Node.js client with `12s` timeout and standard `Accept-Language: ar-EG,ar;q=0.9,en;q=0.8`.
- **WAF / Bot-Challenge Handling:** Sites returning HTTP `403`/`429` or interstitial challenge pages (`6/50` sites) were marked `analyzable=false` and excluded from HTML metric denominators (`n=40` analyzable HTML) to avoid skewing percentages.
- **Strict `/llms.txt` Validation:** Counted `true` ONLY when returning `HTTP 200`, staying on a `/llms.txt` final pathname (no redirect to `/`), serving non-HTML/non-JSON content, and containing a valid Markdown `# ` heading per `llmstxt.org`.
- **Anonymization:** All company and domain names are stripped and mapped strictly to `cohort_id` (`EG-ECOM-01` .. `GCC-B2B-04`).

## Repository Files

- [`data/egypt-gcc-benchmark-2026-anonymized.csv`](data/egypt-gcc-benchmark-2026-anonymized.csv) — Raw anonymized dataset (`50` rows, `22` columns)
- [`data/egypt-gcc-benchmark-2026-summary.json`](data/egypt-gcc-benchmark-2026-summary.json) — Aggregated overall, regional, and sector JSON summary
- [`CITATION.cff`](CITATION.cff) — Machine-readable citation metadata

## How to Cite This Dataset

```bibtex
@dataset{dogethertech_egypt_gcc_web_aeo_benchmark_2026,
  author       = {{DoGether Tech Engineering Research}},
  title        = {State of Commercial Web Performance, Technical SEO \& AI/AEO Readiness in Egypt \& GCC (2026)},
  month        = dec,
  year         = 2026,
  publisher    = {DoGether Tech},
  url          = {https://github.com/dogethertech-official/egypt-gcc-web-aeo-benchmark-2026}
}
```

## Related Free Diagnostic Tools & 2026 Buyer Guides (DoGether Tech)

- [Software Development Companies in Egypt (2026 Neutral 4-Tier Benchmark, EN)](https://dogethertech.com/en/egypt/software-companies)
- [Website Development Cost in Egypt (6 Engineering Drivers & 3rd-Party Fees, EN)](https://dogethertech.com/en/egypt/website-development-cost)
- [Free Website & AEO Technical Audit Checker](https://dogethertech.com/tools/website-audit)
- [Free Egypt Payment & Shipping Fees Calculator (Paymob / Fawry / InstaPay / Bosta)](https://dogethertech.com/tools/egypt-payment-shipping-fees-calculator)
- [Free Egypt Payroll, Social Insurance (Law 148/2019) & Tax Calculator](https://dogethertech.com/hr-payroll-software#egypt-payroll-tax-calculator)
- [Free Saudi ZATCA Phase 2 Compliance Checker (EN)](https://dogethertech.com/en/tools/zatca-compliance-checker)
- [Free Egypt ETA Law 206/2020 Compliance Checker & Live UUID Generator](https://dogethertech.com/tools/eta-compliance-checker)
- [Free AI WhatsApp Cloud API + n8n ROI Calculator](https://dogethertech.com/tools/ai-whatsapp-automation-roi-calculator)
- [Custom Software Engineering in Egypt & GCC — DoGether Tech](https://dogethertech.com/software-company)

## License

MIT © 2026 [DoGether Tech](https://dogethertech.com) (`info@dogethertech.com`)
