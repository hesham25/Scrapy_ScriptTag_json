# Scrapy: Extracting JSON Embedded in a Script Tag

A small Scrapy project that demonstrates a common scraping pattern: the data you need is not in the visible HTML at all, but embedded as a JSON object inside a `<script>` tag in the page.

The included spider (`finder`) targets a store-finder page. It locates the script variable that holds the store locations, parses it as JSON, then digs into each location's nested HTML fragment for the details: store manager, optometrist, services, phone, email, image and link.

## What it does

- Fetches the store-finder page with Scrapy
- Finds the `<script>` block containing the locations object and slices out the JSON
- Loads it with `json.loads` and iterates the locations array
- Parses each location's embedded HTML description with XPath for the contact and service fields
- Yields one item per store

## Tech stack

- Python 3
- Scrapy
- requests-html (XPath parsing of the embedded fragments)

## Setup

1. Install dependencies:

   ```
   pip install scrapy requests-html
   ```

2. Run the spider and export the items:

   ```
   scrapy crawl finder -O stores.csv
   ```

## Usage

To reuse the pattern on another site, point `start_urls` at the page, adjust the script variable name in `parse()`, and map the fields you need from the parsed JSON.

## Tests

No automated tests. Output was verified against the live page during development.

## Notes

If the site renames the script variable or changes the JSON shape, the slicing logic in `parse()` is the one place to update.
