# Wuzzuf Job Listings: Scraper and Analysis

Scrapes job listings from Wuzzuf (Egypt's job board), cleans them, analyses the market and stores the result in MongoDB.

## Steps

1. **Scraping**: requests and BeautifulSoup, with random delays between pages.
2. **Cleaning**: format the location column, drop columns that aren't needed, clean experience, company name and job title, pull details out of the skills text, and remove duplicates and nulls.
3. **Output**: save the clean data to Excel.
4. **Analysis**: charts of work location, experience level, years of experience, industry, job type and job title.
5. **Storage**: load the clean data into MongoDB.

## Tech

Python, requests, BeautifulSoup, pandas, regex, Matplotlib, MongoDB.

## Files

- `TOOLS_project[1][2].ipynb`: the notebook.
- `wuzzuf_jobs_20250501_113750.xlsx`: raw scraped data.
- `wuzzuf_jobs_cleaned1.xlsx`: cleaned data.
