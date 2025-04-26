# Module Guide: search.py

## Overview

The `search.py` module is responsible for discovering new scientific papers based on user-supplied keywords.  
It queries external databases such as **Crossref**, **Dimensions**, and **Lens** to retrieve matching records.  
New DOIs identified during this process are inserted into the `scratch` database for subsequent download and parsing.

The search module acts as the **entry point** of the Pipeline-2 workflow.

---

## Input Parameters

When running `search.py`, the following inputs are typically required:

- **Keywords**: A list of search terms or phrases to query.
- **Search Size** (optional): Number of results to retrieve per source (default varies depending on the API limits).
- **Given Name** (optional): A string used to name and organize searches internally (useful for tracking).
- **Output Folder** (optional): Location to save any output files (optional, since the primary storage is MongoDB).

---

## Supported External APIs

The module supports searching through:

- **Crossref API**
  - Retrieves bibliographic metadata for scientific articles.
- **Dimensions API**
  - Provides broader access to papers across multiple disciplines.
- **Lens API**
  - Useful for cross-domain literature and patents.

Each source may return slightly different metadata fields, but the system normalizes DOIs across them.

---

## Search Workflow

1. **Query Construction**
   - For each keyword, properly formatted API queries are constructed.

2. **API Request**
   - API requests are sent sequentially or in batch mode (depending on the API).

3. **Metadata Extraction**
   - Metadata such as DOI, title, authors, journal, and year are extracted.

4. **Deduplication and Metadata Check**
   - Retrieved DOIs are compared against the existing `metadata` collection.
   - Only new DOIs (not previously processed) are selected.

5. **Insertion into Scratch**
   - New DOIs are inserted into the `scratch` collection with flags:
     - `download: False`
     - `parsed: False`
   - Additional fields like `source` (Crossref, Dimensions, or Lens) are also recorded.

---

## MongoDB Changes

For every new DOI found:

- A record is created in `scratch` with fields:
  - `doi`
  - `source`
  - `download: False`
  - `parsed: False`
  - `attempts: 0`
  - (Optional) Metadata fields like title or publisher if available

This prepares the DOI for subsequent downloading and parsing stages.

---

## Best Practices for Using search.py

- **Use Specific Keywords:**  
  Narrow keywords lead to higher relevance and fewer false positives.
  
- **Limit Search Size:**  
  To prevent overloading APIs, keep search limits reasonable (e.g., 200–500 results per source).

- **Check for Overlaps:**  
  The deduplication step ensures no duplication, but reviewing highly similar queries can prevent redundancy.

- **Batch Searches:**  
  For very large lists of keywords, consider batching searches over time to avoid API rate limits.

- **Logging:**  
  Ensure search logs are maintained for troubleshooting failed queries or API downtime.

---

