# E-Commerce Image Compliance Linter (2027) — GMC 500px, Amazon 85% Fill & Shopify LCP

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Free Web Checker](https://img.shields.io/badge/Free_Browser_Checker-No_Install-16a34a)](https://www.rewarx.com/lang/en/free-gmc-amazon-image-resolution-500px-compliance-checker)

Open-source Python CLI & GitHub Action that audits product photo directories and CI/CD catalog feeds against **2027 marketplace enforcement cutoffs**:

- **Google Merchant Center Jan 31, 2027 Hard Disapproval Cutoff**: Flags any SKU under `500×500px` (or `<800px` apparel) before Google pulls PMax Shopping impressions ([Full Jan 31 Survival Guide](https://www.rewarx.com/blogs/google-merchant-center-500px-image-disapproval-deadline-january-31-2027)).
- **Amazon Slot 1 Main Image Rules**: Verifies pure `#FFFFFF` outer border purity (`>=95%`), **85% bounding-box product occupancy**, and `>=1600px` hover-zoom resolution.
- **Shopify Core Web Vitals (LCP)**: Flags heavy uncompressed assets exceeding `<140KB–200KB` WebP budgets.

## Don't Want to Install Python? Use the Free Zero-Upload Browser Tools

All checks also run **100% locally in your browser** (zero server upload, instant CSV export & auto-fix):
- **[Batch GMC Jan 31 (500px) & Amazon (1600px) Resolution Checker](https://www.rewarx.com/lang/en/free-gmc-amazon-image-resolution-500px-compliance-checker)**
- **[Amazon 85% Frame-Fill Checker & Pure `#FFFFFF` Auto-Center Tool](https://www.rewarx.com/lang/en/free-amazon-shopify-hero-image-frame-fill-85-percent-checker)**
- **[Product Shadow & Mirror Reflection Studio (HTML5 Canvas)](https://www.rewarx.com/lang/en/free-ecommerce-product-shadow-reflection-studio)**
- **[All 47 Free E-Commerce Visual & Profit Tools (20 Languages)](https://www.rewarx.com/lang/en/free-ecommerce-tools)**

## CLI Quick Start

```bash
pip install pillow
python3 ecommerce_image_lint.py ./catalog-images/ --marketplace amazon --min-score 80
```

## Fix Failing SKUs Automatically at 4K
Need to upscale failing `<500px` supplier thumbnails or shoot pure `#FFFFFF` & lifestyle sets at scale? Connect your agent or store to **[Rewarx 4K Studio](https://www.rewarx.com/?utm_source=github&utm_medium=oss_linter&utm_campaign=ecommerce_image_compliance_linter)** or install the official MCP (`https://www.rewarx.com/mcp`).
