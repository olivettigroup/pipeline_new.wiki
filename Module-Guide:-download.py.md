# Module Guide: download.py

## Overview

The `download.py` module handles the downloading of full-text articles based on DOIs listed in the `scratch` database.  
It connects to publisher-specific APIs or fetches documents manually based on available access methods.  
Successfully downloaded files are saved into the `/data/scratch/` directory, and the download status for each DOI is updated in MongoDB.

This stage ensures that the pipeline has local copies of articles for parsing.

---

## Input Requirements

- **Scratch Database Entries:**  
  Records where:
  - `download: False`
  - `parsed: False`
  
- **Access Credentials:**  
  API keys or institutional access tokens (where required) for specific publishers.

- **Data Storage Folder:**  
  Local filesystem path (usually `/data/scratch/`) where downloaded files will be saved.

---

## Publisher-specific Download Methods

| Publisher | Access Method | Format | Notes |
| :--- | :--- | :--- | :--- |
| **Springer** | REST API | HTML | Preferred — good parsing compatibility |
| **Elsevier** | REST API | HTML | Limited to pre-2019 access due to MIT license |
| **Wiley** | REST API | PDF | Only PDFs available, harder to parse |
| **Manual Upload** | Copy to /data/scratch | HTML or PDF | If files are manually obtained from other publishers |

- For unsupported publishers (e.g., AAAS, ACS, APS, AIP), manual methods (e.g., institutional access, publisher-provided downloads) are used to gather articles.

---

## Download Workflow

1. **Query Scratch Database**
   - Identify all DOIs where `download: False`.
   
2. **Determine Publisher**
   - Use DOI prefixes, metadata, or manual mapping to identify publisher.
   
3. **Attempt Download**
   - Send request via appropriate publisher API.
   - If successful, save file to `/data/scratch/{doi_safe_filename}.html` or `.pdf`.

4. **Update MongoDB Flags**
   - Upon successful download:
     - `download: True`
     - `parsed: False`
   - Record `file_path` to aid later parsing.
   
5. **Handle Failures**
   - If download fails:
     - Increment `attempts` counter in `scratch`.
     - Optionally log minimal error information.

---

## MongoDB Changes

After a successful download:

- `download` field in `scratch` is updated to `True`.
- `file_path` field is added (relative path to the local file).
- `parsed` remains `False` (parsing happens separately).
- `attempts` counter is incremented for any download attempt.

Failed downloads are **not** removed — they are retried in later scheduled jobs or manually reviewed.

---

## Best Practices for Using download.py

- **Respect API Limits:**  
  Implement wait times (e.g., 1–2 seconds) between API requests to prevent throttling or IP bans.

- **Batch Downloads:**  
  For large DOI sets, download in batches to reduce pressure on APIs and minimize partial failures.

- **Save Logs:**  
  Maintain logs of download attempts, successes, and failures for traceability.

- **Manual Uploads:**  
  For publishers without APIs (e.g., ACS, APS, AIP), manually obtained files should be added to `/data/scratch/` using a standardized filename format (DOI-based).

- **Periodic Retrying:**  
  Failed downloads should be periodically retried, especially for transient API issues.

---

