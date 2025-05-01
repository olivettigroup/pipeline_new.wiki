# Outline of the Pipeline

## Overall Workflow

The Pipeline-2 system operates in three main stages: **Search**, **Download**, and **Parse**.  
Each stage updates the status of records in a MongoDB database, allowing asynchronous operation and easy manual intervention when necessary.

The typical workflow is:

1. **User provides a set of keywords** to the `search.py` module.
2. **Search.py** queries external APIs (Dimensions, Lens, Crossref) and returns a list of DOIs.
3. **New DOIs** are inserted into the `scratch` collection with flags set as:
   - `download: False`
   - `parsed: False`
4. **Download.py** retrieves full-text articles (HTML or PDF) and stores them in `/data/scratch/`.
5. **Parser.py** processes the downloaded files and uploads structured content into MongoDB (`papers` database).
6. **Errors** encountered during download or parsing are logged into the `scratch.errors` collection.

![Pipeline schema](!(https://github.com/user-attachments/assets/e93defd9-7554-4f34-a7b7-e148a95c6c17))
---

## Step 1: Search Stage

- Input: Keywords provided by the user.
- `search.py` sends queries to:
  - **Dimensions API**
  - **Lens API**
  - **Crossref API**
- Collected DOIs are compared against existing entries in the `metadata` database.
- Only new DOIs are inserted into the `scratch` database.
- Initial MongoDB flags for each new record:
  - `download: False`
  - `parsed: False`

---

## Step 2: Download Stage

- Input: DOIs from the `scratch` database where `download: False`.
- `download.py` attempts to fetch full-text articles.
  - **Springer** and **Elsevier**: HTML downloads via REST APIs.
  - **Wiley**: PDF downloads via REST API.
- Files are saved under `/data/scratch/` using DOI-based filenames.
- Upon successful download:
  - MongoDB flags are updated:
    - `download: True`
    - `parsed: False`
- If download fails, the record remains in `scratch` and is flagged for later review.

---

## Step 3: Parse Stage

- Input: Files in `/data/scratch/` where `parsed: False`.
- `parser.py` processes each file:
  - Publisher-specific parsers are used to extract structured content.
  - Preferred format: HTML parsing (PDF parsing only when necessary).
- Successfully parsed articles are uploaded into:
  - **papers** collection (full structured document)
  - **metadata** collection (summary metadata)
- MongoDB flags updated:
  - `download: True`
  - `parsed: True`
- If parsing fails, the record is moved to `scratch.errors`.

---

## Asynchronous Operation and Manual Inputs

- Each module (search, download, parse) can be run independently.
- The system is designed to handle asynchronous updates:
  - Users can search and download at different times.
  - Parsers can pick up newly downloaded files without manual tracking.
- Manual additions:
  - If users have a list of DOIs or downloaded HTML/PDF files from other sources, they can simply place them into `/data/scratch/`.
  - The next parsing run will automatically pick them up.

---

## Typical Flags and Status Updates

| Flag | Meaning |
| :--- | :--- |
| `download: False` | DOI has been identified but not yet downloaded |
| `download: True` | Full text downloaded successfully |
| `parsed: False` | Downloaded but not yet parsed |
| `parsed: True` | Successfully parsed and inserted into papers/metadata |
| `errors` | Any errors encountered during download or parsing are logged separately |

---

# 📈 Related Diagrams

👉 See the "Overall Pipeline Flow" and "MongoDB Record Lifecycle" diagrams for a visual summary.
