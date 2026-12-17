# CodeAlpha_webscraping

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alizehengr/CodeAlpha_webscraping/blob/main/Web_scraping_with_python.ipynb)

Web scraping of 1,000 books from [books.toscrape.com](https://books.toscrape.com).
Built for the **CodeAlpha Data Analytics Internship, Task 1**.

## Objective

Extract structured book data from books.toscrape.com using Python (Requests and BeautifulSoup) and produce a clean dataset for analysis.

## Related projects

This was the first task I completed. The dataset it produced was later used in:

- [CodeAlpha_EDA](https://github.com/alizehengr/CodeAlpha_EDA): exploratory data analysis (Task 2)
- [CodeAlpha_DataVisualization](https://github.com/alizehengr/CodeAlpha_DataVisualization): charts and dashboard (Task 3)
- Task 2: [CodeAlpha_EDA](https://github.com/alizehengr/CodeAlpha_EDA) explores and tests it
- Task 3: [CodeAlpha_DataVisualization](https://github.com/alizehengr/CodeAlpha_DataVisualization) visualizes it

## Tools

| Tool | Purpose |
|------|---------|
| Python (Google Colab) | Development environment |
| `requests` | Sending HTTP requests |
| `BeautifulSoup` (bs4) | Parsing HTML |
| `pandas` | Structuring the data and exporting to CSV |
| `re` and `time` | Cleaning price text and adding request delays |

## Dataset

| Item | Detail |
|------|--------|
| File | `books.csv` |
| Size | 1,000 rows x 5 columns |
| Coverage | All 50 catalogue pages |

| Column | Description |
|--------|-------------|
| `title` | Full book title |
| `price_gbp` | Price in British pounds |
| `rating` | Star rating (One to Five) |
| `stock` | Availability text |
| `link` | URL to the book page |

### Sample rows

| title | price_gbp | rating | stock |
|-------|-----------|--------|-------|
| A Light in the Attic | 51.77 | Three | In stock |
| Tipping the Velvet | 53.74 | One | In stock |
| Soumission | 50.10 | One | In stock |
| Sharp Objects | 47.82 | Four | In stock |
| Sapiens: A Brief History of Humankind | 54.23 | Five | In stock |

## Approach

1. Looped through all 50 catalogue pages by following the "next" button until it no longer appeared.
2. Parsed each book from its `article` element in the page HTML.
3. Cleaned the price text (for example, "£51.77" became 51.77) and extracted the star rating from the CSS class.
4. Built the full link to each book page.
5. Added a 1-second delay between requests to be polite to the server.
6. Saved the data to CSV and ran quality checks.

## Data quality checks

| Check | Result |
|-------|--------|
| Rows scraped | 1,000 |
| Missing values | 0 in every column |
| Duplicate titles | 1 ("The Star-Touched Queen", two different editions with different links) |
| Price range | £10.00 to £59.99 |
| Mean price | £35.07 |

## Repository contents

| File | Description |
|------|-------------|
| `Web_scraping_with_python.ipynb` | Scraping code with outputs |
| `books.csv` | Scraped dataset (1,000 books) |
| `README.md` | Project documentation |

## How to run

1. Click the **Open in Colab** badge above.
2. Run all cells in order. The scraper needs internet access, which Colab provides by default.
3. The output is saved as `books.csv`.

## Author

Alizeh Asif, CodeAlpha Data Analytics Intern

| Platform | Link |
|----------|------|
| LinkedIn | [alizeh-asif](https://linkedin.com/in/alizeh-asif-61616b449) |
| Instagram | [@al1xeh](https://instagram.com/al1xeh) |

*Completed as part of the CodeAlpha Data Analytics Internship.*
 
