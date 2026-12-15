# CodeAlpha_webscraping
Books to Scrape: Web Scraping Project

A Python web scraper that collects data on every book listed on books.toscrape.com and saves it to a CSV file.

Built as part of the CodeAlpha Data Analytics Internship (Task: Web Scraping).

What it does

• Sends HTTP requests to the catalogue pages and parses the HTML
• Follows the "next" button through all pages (50 pages, 1,000 books)
• Extracts the details of each book
• Converts prices to numbers and links to full URLs
• Loads the data into a pandas DataFrame
• Runs basic data checks (null values, duplicate titles, rating counts, price statistics)
• Exports the result to books.csv

Data collected

Column	Description
title	Full title of the book
price_gbp	Price in British pounds, as a number
rating	Star rating (One to Five)
stock	Availability (e.g. "In stock")
link	Full URL of the book's detail page

Tools and libraries

• Python 3
• requests: fetching web pages
• BeautifulSoup (bs4): parsing HTML
• pandas: organizing, checking and exporting data
• re and time: converting price text and pausing between requests

How to run

1. Install the dependencies:
pip install requests beautifulsoup4 pandas
2. Open the notebook in Google Colab or Jupyter.
3. Run all cells in order.
4. The scraped data is saved as books.csv.

How it works

1. Request: requests.get() downloads each catalogue page.
2. Parse: BeautifulSoup finds every <article class="product_pod">, which holds one book.
3. Extract: title, price, rating, stock status and link are pulled from each book.
4. Convert: the price text (e.g. £51.77) is turned into a float (51.77), and relative links are turned into full URLs.
5. Paginate: the scraper follows the "next" link until there are no more pages, waiting 1 second between requests to be polite to the server.
6. Check and save: the data is loaded into a DataFrame, checked for nulls and duplicates, summarized (rating counts and price stats), and exported to CSV.

Output

• books.csv: one row per book, 1,000 rows and 5 columns

Author

Alizeh Asif
