# precios-mercado

Python scraper that tracks grocery prices in Cali (D1, Jumbo), normalizes them per unit and suggests where to buy each item.

## Why

My household does the monthly grocery run across several stores in Cali, on a motorcycle, in several trips. This project answers one question **before leaving home**: what should we buy at each store to spend less?

## Status

🚧 Phase 1 in progress: scraping 10 products from D1 and saving prices to CSV.

## Roadmap

- [ ] **Phase 1:** D1 scraper for 10 products → CSV
- [ ] **Phase 2:** Add Jumbo, normalize price per unit ($/kg, $/L), match products by barcode (EAN)
- [ ] **Phase 3:** Price history + weekly run with GitHub Actions
- [ ] **Phase 4:** Mobile-friendly web app with a shopping plan per motorcycle trip
- [ ] **Phase 5:** Telegram alerts when a product drops in price
- [ ] **Phase 6 (optional):** Read receipts with OCR

## Setup (Windows)

```powershell
git clone https://github.com/Elian1509/precios-mercado.git
cd precios-mercado
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Scraping policy

Personal, respectful use only: one run per week, only the products on my list, pauses between requests, an identifiable User-Agent, and each store's terms and `robots.txt` are reviewed before scraping it.
