# Scrapy Course

Notes and code from a **Scrapy** course. The main project is a book scraper that crawls every page of [books.toscrape.com](https://books.toscrape.com), extracts the details of each book, cleans them in an item pipeline, and exports the results to JSON (with an optional MySQL pipeline).

## Table of Contents

- [Features](#features)
- [Repository Structure](#repository-structure)
- [How the Book Scraper Works](#how-the-book-scraper-works)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Scraped Fields](#scraped-fields)
- [Saving to MySQL (optional)](#saving-to-mysql-optional)
- [Notes](#notes)

## Features

- Spider that follows book links and pagination automatically
- Item class (`BookItem`) defining all scraped fields
- Cleaning pipeline: strips whitespace, lowercases categories, converts prices to floats, converts star ratings and review counts to numbers
- Optional pipeline that saves the books to a MySQL database
- Middleware that rotates fake browser headers using the [ScrapeOps](https://scrapeops.io) API
- JSON export through Scrapy's feed exports

## Repository Structure

```
.
├── part-2/                         # Environment used for part 2 of the course
└── part-3/
    └── bookscraper/
        ├── scrapy.cfg
        └── bookscraper/
            ├── items.py            # BookItem definition
            ├── middlewares.py      # Fake user-agent / browser-header middlewares
            ├── pipelines.py        # Cleaning pipeline + MySQL pipeline
            ├── settings.py         # Scrapy settings
            ├── booksdata.json      # Output file
            └── spiders/
                └── bookspider.py   # The spider
```

## How the Book Scraper Works

1. `bookspider` starts at `https://books.toscrape.com/`.
2. For each book on the page, it builds the full book URL and calls `parse_book_page`.
3. It then looks for the "next" button and repeats the process until the last page.
4. `parse_book_page` fills a `BookItem` with the data from the product table and page header.
5. `BookscraperPipeline` cleans and converts the values.
6. The items are written to `booksdata.json`.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/sarahmoussaoui/Scrapy-Course.git
   cd Scrapy-Course/part-3/bookscraper
   ```

2. (Optional) Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. Install the dependencies:
   ```bash
   pip install scrapy requests mysql-connector-python
   ```
   (`mysql-connector-python` is only needed for the MySQL pipeline, but it is imported in `pipelines.py`, so install it anyway.)

## Configuration

The fake browser-header middleware needs a ScrapeOps API key. Create a free account at [scrapeops.io](https://scrapeops.io) and set your key in `bookscraper/settings.py`:

```python
SCRAPEOPS_API_KEY = 'YOUR_API_KEY'
```

Or disable the middleware by removing `ScrapeOpsFakeBrowserHeaderAgentMiddleware` from `DOWNLOADER_MIDDLEWARES`.

## Usage

From the folder containing `scrapy.cfg` (`part-3/bookscraper/`), run:

```bash
scrapy crawl bookspider
```

The results are saved to `booksdata.json` (overwritten at each run).

## Scraped Fields

| Field | Description |
|-------|-------------|
| `url` | Book page URL |
| `title` | Book title |
| `upc` | Product code |
| `product_type` | Product type (lowercase) |
| `price_excl_tax` / `price_incl_tax` / `tax` | Prices and tax (float, without the £ sign) |
| `price` | Displayed price (float) |
| `availability` | Number of copies in stock (int) |
| `num_reviews` | Number of reviews (int) |
| `stars` | Rating from 0 to 5 (int) |
| `category` | Book category (lowercase) |
| `description` | Book description |

## Saving to MySQL (optional)

`pipelines.py` includes a `SaveToMySQLPipeline` that creates a `books` table and inserts each book. It is **not enabled by default**. To use it:

1. Create a MySQL database named `books`.
2. Set your MySQL host, user, and password in the pipeline's `__init__`.
3. Enable it in `settings.py`:
   ```python
   ITEM_PIPELINES = {
       "bookscraper.pipelines.BookscraperPipeline": 300,
       "bookscraper.pipelines.SaveToMySQLPipeline": 400,
   }
   ```

## Notes

- The spider relies on the HTML structure of books.toscrape.com, a practice site made for scraping.
- `ROBOTSTXT_OBEY` is set to `False` in the settings. This is fine for this practice site, but respect `robots.txt` when scraping real websites.
- For learning purposes only.
