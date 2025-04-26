# MongoDB Databases and Collections

## Overview

The Pipeline-2 system uses several MongoDB databases and collections to manage the state of papers, metadata, errors, and additional resources.  
This structure ensures that different stages of the pipeline (search, download, parse) are tracked independently, allowing modular execution and easy debugging.

---

## Database and Collection Summary

| Database / Collection | Description |
| :--- | :--- |
| **scratch** | Working collection where new DOIs are inserted and tracked until parsing is complete. Holds flags for download and parse status. |
| **scratch.errors** | Collection where download and parsing failures are logged. Allows later review and reprocessing. |
| **metadata** | Collection containing metadata records for successfully parsed papers. Includes title, authors, journal, and other bibliographic fields. |
| **papers** | Collection containing full structured parsed content from papers. Organized by DOI, title, section headers, and paragraphs. |
| **crossref** | Collection holding raw metadata returned from Crossref searches. Useful for search enrichment or backup. |
| **images** | (Optional / Future) Designed to store extracted images or figures from parsed articles. |
| **patents** | (Optional / Future) Designed to store parsed patent documents for cross-linking with papers. |

---

## Scratch Collection Details

Each record in `scratch` typically includes the following fields:

- `doi`: DOI of the paper
- `download`: Boolean flag indicating if the full text was successfully downloaded
- `parsed`: Boolean flag indicating if parsing into structured format was successful
- `source`: Source of DOI (e.g., Crossref, Dimensions, Lens)
- `publisher`: Publisher name if known
- `file_path`: Location of the downloaded file
- `attempts`: Number of download or parse attempts
- `error_info` (optional): Brief error message if download or parsing failed

The `scratch` collection acts as the **staging area** for the entire pipeline.

---

## Papers Collection Details

Each record in `papers` typically includes:

- `doi`
- `title`
- `authors`
- `journal`
- `year`
- `abstract`
- `paragraphs`: A structured list of parsed paragraphs, often labeled by type (Introduction, Methods, Results, Discussion, etc.)
- `sections`: Section headers extracted from the document structure

The `papers` database is considered the **final structured output** of the pipeline and can be used for downstream machine learning, analysis, or search applications.

---

## Metadata Collection Details

Each record in `metadata` provides:

- `doi`
- `title`
- `authors`
- `year`
- `journal`
- `source`
- Additional bibliographic fields like `volume`, `issue`, `pages`, `publisher`

This provides an easy lookup table for metadata without needing to parse full documents.

---

## Error Logging in scratch.errors

If a paper fails during download or parsing, the problematic DOI and associated error information are captured in `scratch.errors`.  
This enables:

- Systematic review of failures
- Re-attempting downloads or parses later
- Tracking persistent issues with specific publishers or formats

---

