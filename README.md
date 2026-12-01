# bdjobs-scraper
DISCLAIMER: This is obviously only for educational and research purposes.

Asynchronous Python scraper for collecting Bangladesh job market listings from BDJobs.com via its internal JSON APIs. Outputs a UTF-8 CSV containing 31+ normalized fields per listing.

> **Disclaimer:** For educational and research purposes only. Please respect BDJobs.com's terms of service.

## Quick Start

```bash
git clone https://github.com/Aryan3212/bdjobs-scraper.git
cd bdjobs-scraper
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Run Full Scrape

Fetches all paginated listing IDs, retrieves full job details in concurrent batches, and writes `dataset/bdjobs-<timestamp>.csv` (~5,500–6,000 jobs, ~10 minutes, ~13 MB):

```bash
python scraper/bdjobs.py
```

### Run a Quick Sample

Adjust `TEST_PAGES` and `TEST_JOBS_LIMIT` in `test_quick.py`, then run:

```bash
python test_quick.py
```

Writes `dataset/bdjobs-test-<timestamp>.csv`.

### Run Unit Tests

```bash
PYTHONPATH=. python tests/test.py
```

## How It Works

BDJobs serves listings through a client-rendered Angular SPA backed by two public JSON endpoints:

1. **List endpoint** (`JobSearch/GetJobSearch?isPro=1&rpp=50&pg=<page>`): Paginates through regular and premium listings (0.25s delay between pages) to collect job IDs.
2. **Details endpoint** (`JobSubsystem/jobDetails?jobId=<id>`): Fetches structured JSON per job in parallel batches of 20 using an `aiohttp` connection pool (`limit=5`) with up to 10 retry passes for failed requests.
3. **Normalization & Export**: Strips embedded HTML tags with BeautifulSoup and writes a UTF-8 CSV (preserving Bengali text) with alphabetically sorted columns.

## Extracted Fields (31+)

- **Role:** Job ID, title, vacancies, nature (full-time/part-time), workplace, description, context
- **Company:** Name, business type, address, website, logo
- **Requirements:** Education, experience, skills, age, gender, additional requirements
- **Compensation & Logistics:** Salary range (min/max), benefits, location, posted date, deadline, application method/URL

## Contributing

Issues and PRs are welcome if BDJobs updates its API schema or endpoints.