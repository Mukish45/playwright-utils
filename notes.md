To master Playwright, learn it like this:

## 1. Core browser automation

Start with:

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=False)
    page = browser.new_page()
    page.goto("https://example.com")
    print(page.title())
    browser.close()
```

You must deeply understand:

```python
page.goto()
page.click()
page.fill()
page.press()
page.locator()
page.wait_for_load_state()
page.wait_for_url()
page.screenshot()
```

This is your Iron Man Mark I suit.

---

## 2. Locators — the most important skill

Bad automation usually dies because of bad selectors.

Prefer:

```python
page.get_by_role("button", name="Submit")
page.get_by_text("Login")
page.get_by_placeholder("Search")
page.get_by_label("Email")
page.locator("[data-testid='product-card']")
```

Avoid brittle stuff like:

```python
div:nth-child(4) > span > button
```

Selector priority:

```text
data-testid > role/name > label/placeholder > text > CSS > XPath
```

XPath is the duct tape. Useful, but if your whole project runs on XPath, the building is haunted.

---

## 3. Waiting correctly

Never rely only on `time.sleep()`.

Use:

```python
page.wait_for_load_state("networkidle")
page.locator("text=Dashboard").wait_for()
page.wait_for_url("**/dashboard")
```

For dynamic apps:

```python
product_card = page.locator("[data-testid='product-card']")
product_card.first.wait_for()
```

Bad:

```python
time.sleep(5)
```

Good:

```python
page.get_by_text("Search results").wait_for(timeout=10000)
```

Sleep is not automation. Sleep is hope wearing pajamas.

---

## 4. Browser, context, and page

Understand the hierarchy:

```text
Browser
 └── Context
      └── Page
```

Use contexts for isolated sessions:

```python
context = browser.new_context()
page = context.new_page()
```

Use persistent context when you want to reuse login/session:

```python
context = p.chromium.launch_persistent_context(
    user_data_dir="browser_profile",
    headless=False
)
page = context.new_page()
```

This is useful for sites where you manually log in once and reuse cookies later.

---

## 5. Codegen

This is the cheat-code tool:

```bash
playwright codegen https://example.com
```

It records your actions and gives you starter code.

But don’t blindly trust generated code. Clean it up into reusable functions.

---

## 6. Debugging tools

Learn these early:

```bash
PWDEBUG=1 python script.py
```

```python
page.pause()
```

```python
page.screenshot(path="debug.png", full_page=True)
```

```python
print(page.content())
```

Trace viewer:

```python
context.tracing.start(screenshots=True, snapshots=True, sources=True)

# actions here

context.tracing.stop(path="trace.zip")
```

View:

```bash
playwright show-trace trace.zip
```

Trace viewer is basically CCTV footage for your automation. Absolute god mode.

---

## 7. Forms and inputs

You need to master:

```python
page.fill("input[name='email']", "test@example.com")
page.check("input[type='checkbox']")
page.select_option("select#city", "coimbatore")
page.set_input_files("input[type='file']", "file.pdf")
```

For custom dropdowns:

```python
page.get_by_text("Select city").click()
page.get_by_text("Coimbatore").click()
```

For keyboard-heavy UI:

```python
page.keyboard.press("ArrowDown")
page.keyboard.press("Enter")
```

---

## 8. Tables and scraping

Basic extraction:

```python
rows = page.locator("table tbody tr")

for i in range(rows.count()):
    row = rows.nth(i)
    cells = row.locator("td").all_inner_texts()
    print(cells)
```

Cards:

```python
cards = page.locator("[data-testid='product-card']")

for i in range(cards.count()):
    card = cards.nth(i)
    name = card.locator(".product-name").inner_text()
    price = card.locator(".price").inner_text()
```

CSV output:

```python
import csv

with open("output.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "price"])
    writer.writeheader()
    writer.writerow({"name": name, "price": price})
```

---

## 9. Network interception

This is where you become dangerous — in a good way.

Watch API calls:

```python
page.on("request", lambda req: print("REQ", req.method, req.url))
page.on("response", lambda res: print("RES", res.status, res.url))
```

Capture JSON API response:

```python
with page.expect_response(lambda r: "search" in r.url and r.status == 200) as response_info:
    page.get_by_placeholder("Search").fill("milk")
    page.keyboard.press("Enter")

response = response_info.value
data = response.json()
print(data)
```

Many modern websites render UI from JSON APIs. Scraping the API response is cleaner than scraping DOM text.

---

## 10. Authentication/session handling

Save login state:

```python
context.storage_state(path="auth.json")
```

Reuse login state:

```python
context = browser.new_context(storage_state="auth.json")
```

Flow:

```text
manual_login.py -> saves auth.json
scraper.py -> reuses auth.json
```

Never hardcode passwords. Use environment variables.

```python
import os

email = os.getenv("APP_EMAIL")
password = os.getenv("APP_PASSWORD")
```

---

## 11. Downloads/uploads

Downloads:

```python
with page.expect_download() as download_info:
    page.get_by_text("Download CSV").click()

download = download_info.value
download.save_as("report.csv")
```

Uploads:

```python
page.set_input_files("input[type='file']", "input.pdf")
```

---

## 12. Handling popups/new tabs

```python
with context.expect_page() as new_page_info:
    page.get_by_text("Open report").click()

new_page = new_page_info.value
new_page.wait_for_load_state()
```

Dialogs:

```python
page.on("dialog", lambda dialog: dialog.accept())
```

---

## 13. Robust automation structure

Don’t write giant scripts.

Use this structure:

```text
automation/
 ├── main.py
 ├── config.py
 ├── selectors.py
 ├── pages/
 │    ├── login_page.py
 │    ├── search_page.py
 ├── services/
 │    ├── scraper.py
 │    └── csv_writer.py
 └── data/
      └── input.csv
```

Think in actions:

```python
def set_location(page, location):
    ...

def search_product(page, product):
    ...

def extract_results(page):
    ...
```

Good automation is boring, predictable, and modular. Like a monk with a keyboard.

---

## 14. Error handling and retries

Use try/except around unstable actions:

```python
from playwright.sync_api import TimeoutError

try:
    page.get_by_text("Search").click(timeout=5000)
except TimeoutError:
    page.screenshot(path="error.png")
    raise
```

Retry pattern:

```python
def retry(fn, attempts=3):
    last_error = None
    for _ in range(attempts):
        try:
            return fn()
        except Exception as e:
            last_error = e
    raise last_error
```

---

## 15. Anti-patterns to avoid

Avoid:

```python
time.sleep(10)
```

Avoid:

```python
page.locator("div div div span").click()
```

Avoid:

```python
page.click("text=Submit")
```

when there are multiple Submit buttons.

Avoid scraping at high speed.

Avoid bypassing CAPTCHAs, login protections, paywalls, or bot detection.

---

## 16. Testing with Playwright

For serious automation, learn Playwright Test.

Install:

```bash
pip install pytest-playwright
playwright install
```

Example:

```python
def test_homepage(page):
    page.goto("https://example.com")
    assert page.title() == "Example Domain"
```

Run:

```bash
pytest
```

---

## 17. Real-world skills to master

These are the skills that separate beginner from beast:

```text
1. Selector design
2. Dynamic waits
3. Network response capture
4. Session reuse
5. Error screenshots/traces
6. Retry logic
7. CSV/JSON/database export
8. Proxy-free polite automation
9. Handling infinite scroll
10. Reading messy DOMs
11. Automating file downloads
12. Debugging flaky flows
13. Structuring scripts like mini-products
14. Respecting robots.txt and site terms
```

---

## 18. Suggested learning path

Week 1:

```text
Open pages, click, fill forms, read text, screenshots
```

Week 2:

```text
Locators, waits, codegen, debugging, trace viewer
```

Week 3:

```text
Tables, cards, pagination, CSV export, error handling
```

Week 4:

```text
Network capture, auth state, downloads, reusable architecture
```

Week 5+:

```text
Build real automations:
- price tracker
- invoice downloader
- job scraper
- internal dashboard extractor
- regulatory portal form filler
- RRC/NM/OCD data collector
```

---

## 19. Mini projects to become dangerous

Build these in order:

```text
1. Google Search result title extractor
2. E-commerce product price scraper
3. Table-to-CSV scraper
4. Login + session reuse automation
5. Download report automation
6. Multi-location product availability tracker
7. API-response based scraper
8. Form-filling bot with screenshots
9. Portal monitor with retry + trace logs
10. Full pipeline: input CSV -> browser automation -> output CSV
```

---

## 20. Golden rule

Playwright mastery is not about clicking buttons.

It is about controlling uncertainty.

The browser is chaos. Your job is to make it deterministic.
