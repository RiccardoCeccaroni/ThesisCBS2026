# Thesis Data — LLM Chatbots vs Search Engines

Supporting data for an MSc thesis at Copenhagen Business School comparing how ChatGPT and Google Search shape consumer value across the online purchasing journey.

Author: Riccardo Ceccaroni
Supervisor: Professor Ad de Jong
Data collected in Copenhagen, March–April 2026.

## Repository contents

- `data/Study2_Pricing_and_Brand.xlsx` — pricing and brand exposure experiment, 60 products on three platforms (ChatGPT, Google Shopping carousel, Google organic results).
- `data/Study3_Review_Content.xlsx` — review content experiment, 24 products on two sources (ChatGPT, top three Google organic reviews).

## `Study2_Pricing_and_Brand.xlsx`

Seven sheets.

- **README** — author, supervisor, sample, procedure, and sheet index.
- **Product list** — 60 products with category, price tier, and the query used.
- **ChatGPT prices** — eight prices per product, ordered as returned by ChatGPT.
- **Google Carousel prices** — eight prices per product from the Google Shopping carousel.
- **Google Organic prices** — eight prices per product from the first eight non-advertised Google results.
- **Brands** — unique brand lists per product for ChatGPT and Google Carousel (organic excluded).
- **Analysis** — per-product summary statistics, aggregate tests, and tier breakdowns. Reproduces every figure in §4.2 of the thesis.

Prices are in Danish Kroner.

## `Study3_Review_Content.xlsx`

Four sheets.

- **README** — author, supervisor, sample, procedure, and sheet index.
- **Products** — 24 products with category and good type (search, experience, credence).
- **Reviews** — 96 raw review texts (24 products × 4 sources: ChatGPT plus the three top Google organic reviews per product), filterable by product, source, category, and good type.
- **Analysis** — aggregate statistics on attribute coverage and sentiment direction. Reproduces every figure in §4.3 of the thesis.

ChatGPT responses are preserved as returned (including markdown formatting), since the analysis was performed on the raw text.

## Notes

Statistical tests in both Analysis sheets were computed in Python with `scipy.stats`. The raw data in the price and review sheets reproduces all p-values and effect sizes reported in the thesis.

## License

Data and analysis are made available for academic review of the thesis. Contact the author for any reuse.
