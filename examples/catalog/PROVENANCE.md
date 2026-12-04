# Sample data provenance

`supplier_simple.csv`, `supplier_messy.csv`, and `supplier_edge.csv` are **synthetic**. The script `backend/tools/build_catalog_examples.py` generated them. They are not customer exports and not interview transcripts. The expected answers in `expected.json` were written by an assistant and need an independent human review.

The split has 40 development cases and 20 held-out cases. The held-out cases were not used to tune the prompt after the first Azure call. They are still not an independently prepared set, because the same assistant authored the data and the expectations. The split confirms that the prototype runs. It does not establish production quality or the G1 business criteria.

## Public fact examples

`public_references.csv` contains two small, hand-assembled fact examples from public IKEA pages. It is not an original supplier file and it does not imply a partnership. Full descriptions, photos, and the catalogue are not copied. The `supplier_text` column is a shortened attribute summary. Names and prices refer to the item or pack on the page, not a normalized unit price. The data is a snapshot from 2 November 2026 and is not updated automatically.

| source_id | Source | Recorded facts |
| --- | --- | --- |
| public-dvala | https://www.ikea.com/pl/pl/p/dvala-poszewka-niebieski-10615461/ | SKU 106.154.61; blue; cotton; pack price 19.99 PLN |
| public-gurli | https://www.ikea.com/pl/pl/p/gurli-poszewka-naturalny-80598731/ | SKU 805.987.31; natural; cotton; price 9.99 PLN |

`naturalny` is not mapped automatically to `beige`, even if a photo might look that way. That is an intentional vocabulary limit: the trial should also show non-delivery without guessing. The vocabulary was not extended after this test.

## Export profile

Headers were checked against Shopify documentation: https://help.shopify.com/en/manual/products/import-export/using-csv . The export uses status `draft`, `Published on online store=false`, option columns for a single variant, and a price without a currency symbol. A store import has not been performed. Before use, the product price must be read in the same currency as the store. The CSV does not convert currency.
