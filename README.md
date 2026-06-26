Automated book price monitoring system built with Selenium and BeautifulSoup. Scrapes book information, stores historical price data, compares previous records, and sends email alerts when prices cross a target threshold.

# 📚 Book Price Monitor

A web scraping project built with Selenium and BeautifulSoup that gradually evolved from a simple scraper into a small monitoring system.

The first version simply collected book information from Books to Scrape. That worked, but after running it a few times I realized the script was doing the same thing over and over again without remembering anything from previous runs.

Instead of treating every execution as an isolated scrape, I started treating each run as another observation. The project now stores historical records, compares newly scraped prices against previous ones, and sends an email only when a book crosses a user-defined price threshold.

The website itself is intentionally simple, but the focus of this project wasn't the website—it was designing the workflow around the collected data.

---

## What the project does

- Scrapes every book displayed on the homepage
- Extracts:
  - Title
  - Price
  - Rating
  - Availability
- Stores every execution in a CSV file
- Compares the latest prices with previously collected records
- Detects price changes between runs
- Sends a single email containing every book that crosses the target price
- Prevents repeated notifications while a book remains below the threshold

---

## Project Evolution

Instead of building everything at once, the project grew step by step.

**Version 1**
- Scrape a single book

**Version 2**
- Scrape every book on the homepage

**Version 3**
- Store scraped data instead of replacing it

**Version 4**
- Compare current prices with historical records

**Version 5**
- Send consolidated email alerts while avoiding duplicate notifications

---

## Project Workflow

```text
BooksToScrape
        │
        ▼
Selenium
        │
        ▼
BeautifulSoup
        │
        ▼
Extract Book Information
        │
        ▼
Store Historical Records (CSV)
        │
        ▼
Compare With Previous Records
        │
        ▼
Generate Email Alert
```

---

## Technologies Used

- Python
- Selenium
- BeautifulSoup4
- Pandas
- CSV
- SMTP (Gmail)

---

## Repository Structure

```text
Book Price Monitor.ipynb
Books_V2.csv
README.md
```

---

## One observation while building this

Books to Scrape is a static practice website, so prices rarely change. That means the interesting part of this project isn't discovering price trends—it's building the monitoring logic around the data.

The same workflow can be applied to websites where prices change regularly, without changing the overall architecture of the project.

---

## Future Improvements

Some ideas that could extend the project:

- Monitor multiple pages instead of only the homepage
- Store data in SQLite or PostgreSQL instead of CSV
- Schedule automatic execution with Task Scheduler or Cron
- Build a dashboard to visualize historical price changes
- Support multiple online stores

---

## What I learned

This project wasn't about writing the shortest scraper possible.

It was about thinking beyond data extraction.

Collecting information is only one part of the process. Making that information persistent, comparing it over time, and reacting only when something meaningful changes turned out to be a much more interesting problem than scraping the page itself.


## Screenshots

### Monitoring Output

![Monitoring Output](images/monitoring-output.png)

---

### Historical Dataset

![CSV Dataset](images/books-csv.png)

---

### Email Notification

![Email Alert](images/email-alert.png)
