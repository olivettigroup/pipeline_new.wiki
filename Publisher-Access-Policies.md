# Publisher Access Policies

## Overview

Different publishers have different policies regarding text and data mining (TDM) access.  
The Pipeline-2 system is designed to respect these access protocols, whether through authorized scraping, REST APIs, or manual DOI list submissions.

Below is a summary of the current access methods and requirements for major publishers.

---

## Publisher Access Table

| Publisher | Access Method | Notes |
| :--- | :--- | :--- |
| **AAAS** | Authorized scraping | Allowed within TDM agreement terms. |
| **RSC** | Authorized scraping (with notice) | Must notify publisher 1 day in advance, provide crawler IP, and crawl outside business hours (09:00–17:00 UTC). Maintain 10–20 second delay between queries. |
| **ECS & IOP** | Bulk DOI submission | Provide list of DOIs. Publisher performs a data dump into our server. Typically 2 weeks turnaround with reminders. |
| **ACS** | (Problematic) Bulk DOI submission | Previously allowed with signed TDM agreement; currently reneged. Bulk access under dispute via ongoing email discussions. |
| **APS** | Bulk DOI submission | Must contact APS. They assist in downloading based on provided DOI list. |
| **Wiley** | REST API | Provides only PDF outputs (not HTML). Parsing PDFs is more challenging. |
| **Springer** | REST API | Provides HTML outputs. Preferred access method for parsing. |
| **Elsevier** | REST API | Provides HTML outputs, but MIT access is limited to pre-2019 content. |
| **AIP** | Bulk DOI submission | Must contact AIP and provide DOI list for manual assistance. |

---

## Additional Notes

- **Crontab Download Timing:**  
  For RSC and similar publishers that require respectful crawling, ensure automated download jobs are scheduled **outside 09:00–17:00 UTC**.

- **Manual Uploads:**  
  If manual downloads (HTML/PDF) are obtained through DOI lists or external coordination, they can be inserted into `/data/scratch/` for automatic processing in the next pipeline run.

- **Error Handling:**  
  Download failures due to API limits, access restrictions, or missing files are logged and revisited during scheduled crontab reruns.

---

