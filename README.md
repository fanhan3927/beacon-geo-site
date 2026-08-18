# Beacon · 灯塔 GEO — 出海品牌生成式引擎优化服务网站

A bilingual (English-primary / Chinese-secondary) marketing website for **Beacon**, a Generative Engine Optimization (GEO) agency serving Chinese brands going global. Design follows Apple's minimal aesthetic.

为出海品牌提供 GEO（生成式引擎优化）服务的中英双语介绍网站，采用苹果极简设计风格。

## Pages

| Page | File | 说明 |
|---|---|---|
| Home 主页 | `index.html` | Hero + AI answer mock, services, metrics, featured case |
| Services 服务介绍 | `services.html` | 6 GEO services + FAQ |
| Case Studies 案例研究 | `case-studies.html` | Featured + 3 case cards, KPIs |
| Workflow 工作流程 | `workflow.html` | 6-phase timeline + engagement models |
| About 关于我们 | `about.html` | Mission, values, offices, team |
| Contact 联系我们 | `contact.html` | Validated contact form + info |
| Book Diagnosis 预约诊断 | `book.html` | GEO diagnosis booking form |

## Stack

Pure static HTML + CSS + vanilla JS — no build step, no dependencies.

- `css/styles.css` — design system (typography, buttons, cards, dark sections)
- `js/main.js` — nav, scroll reveal, counters, form validation, mobile drawer
- `assets/favicon.svg` — brand mark
- All icons/illustrations are inline SVG; zero external resources

## Run locally

```bash
python -m http.server 8090
# open http://127.0.0.1:8090
```

## Deploy

Static site — works on GitHub Pages, Netlify, Vercel, Cloudflare Pages, or any static host.

> Note: brand name, contact details and case metrics are illustrative placeholders for demonstration.
