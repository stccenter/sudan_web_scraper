# Keyword Filtering List (Sudan Web Scraper)

This file documents the keyword list and filtering procedure used in the paper:

It is published in this repository to improve **methodological transparency** and **reproducibility**.

---

## 1) Purpose (as used in the paper)
- **Stage:** First-stage relevance filter before extraction and storage.  
- **Scope:** Focus the scraper on **Sudan conflict–related** content.  
- **Where applied:**  
  - Headlines are scanned for keywords; on a match, the **full article** is scraped.  
  - Priority scraping from site sections dedicated to the Sudan conflict (section targeting).  
- **Automation cadence:** Hourly (CRON), consistent with the workflow in the paper.

---

## 2) Current English Keyword List

The following list is exactly what the scraper matches against **headlines** (case-insensitive).  
If any item is present, the article is scraped and stored.

```python
keywords = [
    "conflict", "war", "crisis", "clashes", "military", "coup", 
    "violence", "rebels", "humanitarian", "aid", "refugees", "displacement", 
    "peacekeeping", "negotiations", "ceasefire", "sanctions", "regional stability", 
    "ethnic violence", "casualties", "troops", "opposition", "diplomacy", 
    "instability", "tensions", "talks", "agreements", "resolution", "bloodshed",
    "brutality", "massacre", "fighting", "destruction", "assault", "warfare", "killing", 
    "killed", "kill", "rape", "physical abuse", "sexual abuse", "child soldiers", 
    "child abuse", "child prostitution", "torture", "reconstruction", "risk", "landmines",
    "battles", "battle", "tortured", "torture", "assassination", "rsf", "artillery"
]
