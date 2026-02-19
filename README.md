# The World's Oldest Business

Explore the oldest continuously operating businesses from around the world with this SQL and Jupyter Notebook analysis.

## What's Inside?

📊 **Dataset**: Information on 163 of the world's oldest businesses still operating today
- Founding years ranging from **578 AD to 1999**
- Companies from nearly every country worldwide
- Business categories and geographic distribution

🏢 **Key Finding**: **Kongō Gumi** (Japan, 578 AD) is the oldest business still in operation – a construction company that's been around for 1,400+ years!

## Quick Stats

| Metric | Value |
|--------|-------|
| Oldest Business | Kongō Gumi, 578 AD (Japan) |
| Most Common Industry | Banking & Finance (37 businesses) |
| Data Span | 578 - 1999 (1,421 years) |
| Geographic Coverage | All 6 continents |

## Files

- **`notebook.ipynb`** - Interactive Jupyter notebook with SQL analysis queries
- **`dataset/`** - CSV files and database setup script

## Quick Start

```bash
# 1. Create the database
psql -d oldestbusinesses -f dataset/createdb.sql

# 2. Open the analysis
jupyter notebook notebook.ipynb
```

## What You'll Learn

The notebook covers SQL fundamentals with real data:
- Aggregations (COUNT, MIN, MAX)
- JOINing multiple tables
- GROUP BY and filtering with HAVING
- Ordering and sorting results

## Data Source

Compiled by [BusinessFinancing.co.uk](https://businessfinancing.co.uk/the-oldest-company-in-almost-every-country) – research into the oldest company in nearly every country.