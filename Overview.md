# Overview

## Purpose of the Pipeline

The **Pipeline-2** system is designed to automate the acquisition, parsing, and structuring of scientific literature, primarily focused on materials science and sustainability topics.  
It provides a scalable, modular framework that allows researchers to:

- Search for papers using keywords
- Download full-text documents from multiple publisher APIs or manual sources
- Parse documents into structured formats
- Upload the resulting data into a MongoDB database for downstream analysis

The pipeline is built to handle the diverse access policies of different publishers and to support asynchronous and manual additions of new data sources when needed.

---

## Key Features

- **Multi-source Search:** Queries sent to Dimensions, Lens, and Crossref APIs based on user-supplied keywords.
- **Flexible Downloading:** Supports API-based downloads (e.g., Springer, Elsevier, Wiley) and manual addition of HTML/PDF files.
- **Modular Parsing:** Publisher-specific parsers convert raw downloads into structured, paragraph-level outputs.
- **Database Integration:** Clean separation of in-progress (`scratch`) and finalized (`papers`, `metadata`) records in MongoDB.
- **Error Management:** Automatic logging of download and parsing failures into `scratch.errors`.
- **Crontab Integration:** Scheduled runs allow continuous ingestion without manual intervention.

---

## High-Level Workflow

1. **Search Stage:**
   - User provides a set of keywords.
   - The system searches multiple databases (Dimensions, Lens, Crossref) and collects relevant DOIs.
   - New DOIs are checked against existing metadata and inserted into the `scratch` database.

2. **Download Stage:**
   - Full-text documents are downloaded using publisher-specific APIs or manual methods.
   - Files are saved in the `/data/scratch/` folder.
   - Download status is updated in MongoDB (`download: True`, `parsed: False`).

3. **Parse Stage:**
   - Downloaded files are parsed into structured formats.
   - Parsed records are inserted into the `papers` database and metadata records are updated.
   - Flags are set (`download: True`, `parsed: True`).
   - Any errors encountered are logged into the `scratch.errors` collection.

This modular structure allows different components to operate asynchronously and supports mixed modes of automated and manual data ingestion.

---
