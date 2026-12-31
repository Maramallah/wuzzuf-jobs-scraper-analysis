# Wuzzuf Job Market Scraper and Analysis

Collects job listings from Wuzzuf, one of Egypt's main job boards, cleans them, explores what employers are looking for and stores the result in MongoDB. The final dataset has **3,852 job listings**.

**Stack:** Python · Requests · BeautifulSoup · Pandas · Matplotlib · Folium · MongoDB

## Pipeline

```mermaid
flowchart LR
    A[Wuzzuf website] --> B[Scraper]
    B --> C[Raw Excel file]
    C --> D[Cleaning]
    D --> E[Clean Excel file]
    E --> F[Market analysis]
    E --> G[(MongoDB)]
```

### 1. Scraping
The `WuzzufScraper` class collects the title, company, location, job type, salary, skills and experience of each listing. It handles failed requests and waits a random time between pages.

### 2. Cleaning
- Splits location into city and country
- Standardises experience, company names and job titles
- Extracts experience level and industry from the skills text
- Removes duplicates, empty rows and unused columns

### 3. Analysis
Charts show the top cities, hiring companies, industries, job titles, experience levels and job types, along with a word cloud and an interactive map. The most common titles in the data are Graphic Designer (55), Sales Representative (39) and Accountant (38).

### 4. Storage
The clean dataset is loaded into a MongoDB collection for later queries.

## Getting started

```bash
pip install requests beautifulsoup4 pandas openpyxl matplotlib seaborn scikit-learn wordcloud folium pymongo
```

Open `TOOLS_project[1][2].ipynb` and update the file paths. To skip scraping, start from one of the included Excel files. The storage step needs MongoDB running on `localhost:27017`.

| File | Description |
|---|---|
| `TOOLS_project[1][2].ipynb` | Scraper, cleaning, analysis and storage |
| `wuzzuf_jobs_20250501_113750.xlsx` | Raw data, collected on 1 May 2025 |
| `wuzzuf_jobs_cleaned1.xlsx` | Clean data |

The scraper depends on Wuzzuf's page layout and may need new selectors if the site changes. Check the site's terms of use before running it.
