<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-stockx"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="StockX Scraper for Python. Product listings and search." width="100%">
  </picture></a>
</p>

# StockX Scraper for Python

Use `scrape_search` for a StockX results URL. If you have the page for a specific release, pass it directly to `scrape_product`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-stockx) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/stockx-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [stockx.py](stockx.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_product` | `url` | None |
| `scrape_search` | `url` | `max_pages`, `with_details`, `max_details` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "name": {"type": "string"},
      "urlKey": {"type": "string"},
      "title": {"type": "string"},
      "brand": {"type": "string"},
      "description": {"type": "string"},
      "model": {"type": "string"}
    }
  }
}
```

<details>
<summary><code>scrape_product</code> · id, listingType, deleted, gender</summary>

```json
{
  "type": "object",
  "properties": {
    "id": {"type": "string"},
    "listingType": {"type": "string"},
    "deleted": {"type": "boolean"},
    "gender": {"type": "string"},
    "title": {"type": "string"},
    "brand": {"type": "string"},
    "description": {"type": "string"},
    "model": {"type": "string"},
    "variants": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "market": {
            "type": "object",
            "properties": {
              "bidAskData": {"type": "object"},
              "salesInformation": {"type": "object"},
              "statistics": {"type": "object"}
            }
          }
        }
      }
    },
    "market": {
      "type": "object",
      "properties": {
        "bidAskData": {
          "type": "object",
          "properties": {
            "lowestAsk": {"type": ["integer", "null"]},
            "numberOfAsks": {"type": ["integer", "null"]},
            "highestBid": {"type": ["integer", "null"]},
            "numberOfBids": {"type": ["integer", "null"]}
          }
        },
        "salesInformation": {
          "type": "object",
          "properties": {
            "lastSale": {"type": "integer"},
            "salesLast72Hours": {"type": "integer"}
          }
        },
        "statistics": {
          "type": "object",
          "properties": {"lastSale": {"type": "object"}}
        }
      }
    },
    "pricing": {
      "type": "object",
      "properties": {
        "minimumBid": {"type": "number"},
        "market": {
          "type": "object",
          "properties": {"state": {"type": "object"}}
        },
        "variants": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {"id": {"type": "string"}}
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/stockx-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
