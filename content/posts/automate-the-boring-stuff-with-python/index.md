---
title: 'Automate the Boring Stuff with Python'
date: '2026-09-19T15:00:00-04:00'
draft: false
tags: [python, programming, book-review]
---

![Automate the Boring Stuff with Python cover](images/cover.jpg)

Sometimes it's fun to read easy books, and this was an easy, fun book. It didn't
go into as much depth about Python as the Python Tutorial on the Python website,
but it covered the basics, then went on a romping overview of using all sorts of
libraries to perform tasks you might need to perform. Some of the tasks were
pretty relevant, like loading an Excel file, working with JSON, or sending
yourself an email; others were cool and could be put to creative uses, like
driving a web browser with Playwright or working with a SQLite database; and
some were kind of niche topics that I'd look back up if I ever needed to deal
with them, like working with XML, OCR, or speech recognition. They were all kind
of fun to play with, so I enjoyed reading this book.

The early chapters quickly move through language fundamentals into practical
text scanning using Python's `re` module and `pathlib` for file traversal:

```python
# Chapters 9 and 10 introduce regular expressions and filesystem operations:
import re
from pathlib import Path

phone_regex = re.compile(
    r"""(
    (\d{3}|\(\d{3}\))?            # Area code
    (\s|-|\.)?                    # Separator
    (\d{3})                       # First 3 digits
    (\s|-|\.)                     # Separator
    (\d{4})                       # Last 4 digits
)""",
    re.VERBOSE,
)

# Scanning text files in the working directory for matching numbers:
for path in Path.cwd().glob("*.txt"):
    content = path.read_text(encoding="utf-8")
    matches = phone_regex.findall(content)
    if matches:
        print(f"Found {len(matches)} phone number(s) in {path.name}")
```

The middle third provides very approachable recipes for manipulating everyday
business documents, like updating produce prices across spreadsheet cells with
`openpyxl`:

```python
# Chapter 14 manipulates spreadsheets using openpyxl:
import openpyxl

wb = openpyxl.load_workbook("produceSales.xlsx")
sheet = wb["Sheet"]

# Updating produce prices in place:
PRICE_UPDATES = {"Garlic": 3.07, "Celery": 1.19, "Lemon": 1.27}

for row_num in range(2, sheet.max_row + 1):
    produce_name = sheet.cell(row=row_num, column=1).value
    if produce_name in PRICE_UPDATES:
        sheet.cell(row=row_num, column=2).value = PRICE_UPDATES[produce_name]

wb.save("updatedProduceSales.xlsx")
```

The later chapters touch on richer automation, using Playwright to control a
headless browser, fill in form inputs, and inspect dynamic page elements:

```python
# Later chapters automate modern web browsers using Playwright:
from playwright.sync_api import sync_playwright

with sync_playwright() as playwright:
    browser = playwright.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto("https://pypi.org")

    # Interacting with live page elements:
    search_input = page.locator("input[name='q']")
    search_input.fill("requests")
    search_input.press("Enter")

    page.wait_for_selector(".package-snippet")
    top_result = page.locator(".package-snippet__name").first.text_content()
    print("Top PyPI search result:", top_result)

    browser.close()
```
