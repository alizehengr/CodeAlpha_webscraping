# CodeAlpha_webscraping

 CodeAlpha_WebScraping

Task

Web scraping project for the CodeAlpha Data Analytics Internship (Task 1).

Objective

Extract structured book data from books.toscrape.com using Python libraries (Requests and BeautifulSoup) and produce a clean dataset for downstream analysis.

Tools Used

• Python (Google Colab)
• requests: HTTP requests
• BeautifulSoup (bs4): HTML parsing
• pandas: data structuring and CSV export
• re and time: price text cleaning and request delays

Dataset

books.csv: 1,000 books scraped across all 50 catalogue pages.

| Column | Description |
|--------|-------------|
| `title` | Full book title |
| `price_gbp` | Price in British pounds |
| `rating` | Star rating (One to Five) |
| `stock` | Availability text |
| `link` | URL to the book page |

Approach

1. Looped through all catalogue pages using the "next" button.
2. Parsed each <article class="product_pod"> element.
3. Cleaned the price text and extracted the star rating from CSS classes.
4. Added a 1-second delay between requests.
5. Saved the data to CSV and ran null and duplicate checks.

How to Run

Open the notebook in Google Colab and run all cells in order. The scraper needs internet access, which Colab provides by default. The output is saved as books.csv.

Author

Alizeh Asif, CodeAlpha Data Analytics Intern

• Instagram: @al1xeh
• LinkedIn: Alizeh asif