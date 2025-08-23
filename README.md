# Job Scraper Project

This Python project scrapes job listings from [Wuzzuf](https://wuzzuf.net) based on specific keywords like "machine learning", "data analysis", "data science", and "business intelligence".

## Features
- Collects job **titles**, **companies**, and **locations**.
- Handles multiple pages of search results automatically.
- Saves scraped jobs into a **CSV file**.

## Requirements
- Python 3.7 or higher
- Libraries:
```bash
pip install requests beautifulsoup4 pandas lxml


## After running, the script will create a CSV file with the scraped jobs:
mljobs.csv (for the initial single-keyword version)
all_jobs.csv (for the enhanced multi-keyword version)

## Keywords Used
- "machine learning"
- "data analysis"
- "data science"
- "business intelligence"

## Notes
- The script uses **BeautifulSoup** and **requests** to scrape data.
- Make sure you have an internet connection when running the script.


If the website structure changes, some selectors may need to be updated.

Always respect website terms of use when scraping.
