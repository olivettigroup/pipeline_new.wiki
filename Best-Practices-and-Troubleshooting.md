# Best Practices and Troubleshooting

## Overview

This section outlines recommended workflows, common pitfalls, and troubleshooting tips for running the Pipeline-2 system efficiently and reliably.  
Following these best practices ensures smoother ingestion, better data quality, and easier recovery from failures.

---

## Best Practices

### 1. Running the Pipeline

- **Run Modules Sequentially:**  
  Although the system supports asynchronous operation, it is good practice to complete Search → Download → Parse for a batch before starting a new large search.

- **Use Specific, Focused Keywords:**  
  Narrower search queries yield higher-quality DOI lists and reduce noise.

- **Batch Workloads:**  
  When possible, batch downloads and parses to avoid overwhelming APIs or MongoDB connections.

- **Crontab Scheduling:**  
  Schedule downloads and parses at off-peak hours (e.g., early morning UTC) to minimize conflicts and API throttling, especially important for RSC and Crossref.

### 2. Managing Scratch Records

- **Monitor Download and Parse Flags:**
  - `download: False` and `parsed: False` → pending
  - `download: True` and `parsed: False` → ready for parsing
  - `download: True` and `parsed: True` → successfully processed

- **Periodic Cleanup:**  
  Move resolved errors and reprocess records from `scratch.errors` periodically.

- **Manual File Uploads:**  
  When adding files manually into `/data/scratch/`, ensure filenames are consistent with DOI-based conventions.

### 3. Logging and Monitoring

- **Save Logs:**  
  Always capture logs from `search.py`, `download.py`, and `parser.py` runs.
  
- **Track Failures:**  
  Review `scratch.errors` periodically to understand recurring problems with specific publishers or formats.

- **Track API Limits:**  
  Respect API request limits to prevent bans. Add sleep times (e.g., 1–2 seconds) between requests if needed.

### 4. Updating Parsers

- **Version Parsers:**  
  Publisher HTML formats can change without notice. Maintain version-controlled parsers and periodically audit them for parsing accuracy.

- **Test on Small Batches:**  
  Before running a full parse, test new parsers on 5–10 documents.

---

## Troubleshooting Guide

| Problem | Possible Cause | Suggested Action |
| :--- | :--- | :--- |
| No DOIs found after search | Poor keyword choice or API downtime | Try broader keywords or test APIs manually |
| Download failure for all DOIs | API credential expired or access limits hit | Check API keys, rotate IPs, or contact publisher |
| Download failure for specific DOIs | DOI not available in publisher API | Attempt manual download or contact publisher |
| Parsing failure for HTML files | Changes in publisher website structure | Update BeautifulSoup parser logic |
| Parsing failure for PDFs | Poor text extraction quality | Consider manual review or fallback parsers |
| Record stuck in scratch (not moving to papers) | Download or parse not completed | Investigate file existence and error logs |
| MongoDB connection errors | Server overload or authentication issues | Restart MongoDB service or adjust connection settings |

---

## Recovery from Failures

- **Retry Strategy:**  
  Automatically or manually retry downloads and parses for failed records after fixing the underlying cause.

- **Manual Re-Ingestion:**  
  If you manually download or repair files, place them into `/data/scratch/` and mark the record appropriately (`download: True`).

- **Use scratch.errors for Auditing:**  
  Maintain a system to periodically review and attempt recovery from `scratch.errors` logs.

- **Track Attempt Counters:**  
  Records with high `attempts` values (>3) may require manual intervention or exclusion.

---

# ✅ Summary

By following these practices:
- Maximize successful ingestion rates
- Minimize downtime or manual debugging
- Ensure the long-term sustainability of the data pipeline

---
