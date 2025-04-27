# Module Guide: parser.py

## Overview

The `parser.py` module is responsible for processing downloaded documents and extracting structured content.  
It converts raw HTML or PDF files into a standardized JSON-like structure organized by sections and paragraphs.  
Parsed documents are then inserted into the `papers` and `metadata` collections in MongoDB.

This module transforms raw documents into machine-readable structured datasets for downstream applications.

---

## Input Requirements

- **Scratch Database Entries:**  
  Records where:
  - `download: True`
  - `parsed: False`

- **Local Files:**  
  Downloaded HTML or PDF files stored under `/data/scratch/`, referenced by `file_path` in the `scratch` database.

---

## Parsing Methods

| Publisher | Input Format | Parsing Strategy | Notes |
| :--- | :--- | :--- | :--- |
| **Springer** | HTML | HTML parsing with BeautifulSoup | Well-structured and preferred |
| **Elsevier** | HTML | HTML parsing with publisher-specific logic | Metadata-rich but complex structures |
| **Wiley** | PDF | PDF parsing using PDF parsers (limited accuracy) | Less reliable due to PDF formatting |
| **Manual Uploads** | HTML/PDF | Depending on file type | Custom or fallback parsers used |

Each parser is tuned for the known structure of that publisher’s output formats.

---

## Parse Workflow

1. **Query Scratch Database**
   - Identify DOIs where `download: True` and `parsed: False`.
   
2. **Load File**
   - Access the local file at `file_path`.
   - Determine file type (HTML or PDF).

3. **Apply Publisher-Specific Parser**
   - If HTML, parse sections, titles, and paragraphs using BeautifulSoup.
   - If PDF, extract text blocks and heuristically organize them into sections.

4. **Structure Parsed Output**
   - Extract the following components:
     - Title
     - Authors
     - Abstract
     - Sections (with headers and paragraphs)
   - Build a structured document dictionary.

5. **Insert into MongoDB**
   - Insert full parsed record into the `papers` collection.
   - Insert summary metadata into the `metadata` collection.

6. **Update MongoDB Flags**
   - Set `parsed: True` in the corresponding `scratch` record.

7. **Handle Failures**
   - If parsing fails:
     - Move the record to `scratch.errors` with error details.

---

## MongoDB Changes

After a successful parse:

- **papers** collection:
  - Full document structured into sections and paragraphs.
- **metadata** collection:
  - Bibliographic fields such as title, authors, year, journal.
- **scratch** collection:
  - `parsed` field updated to `True`.
  
If parsing fails:

- DOI and minimal error info inserted into `scratch.errors`.

---

## Typical Parsed Document Structure

```json
{
    "doi": "10.xxxx/xxxx",
    "title": "Title of the Paper",
    "abstract": "Abstract text...",
    "paragraphs": [
        {
            "text": "First paragraph text.",
            "section": "Introduction",
            "subsection": None
        },
        {
            "text": "Second paragraph text.",
            "section": "Introduction",
            "subsection": None
        },
        {
            "text": "Third paragraph text.",
            "section": "Methods",
            "subsection": "Sample Preparation"
        },
        ...
    ]
}

```

---

## Best Practices for Using parser.py

- **Prioritize HTML Parsing:**  
  Always prefer HTML downloads for better structure and easier parsing.

- **Manual Review of PDFs:**  
  PDFs are prone to messy parsing; manually review critical papers if possible.

- **Use Section Headers:**  
  Reliable section header detection improves downstream tasks like summarization, entity extraction, or knowledge graph construction.

- **Error Handling:**  
  Keep track of which publishers or file types have high parsing failure rates to improve future versions of parsers.

- **Version Control Parsers:**  
  As publishers update their HTML structures over time, maintain versioned parser functions to accommodate changes.

---

