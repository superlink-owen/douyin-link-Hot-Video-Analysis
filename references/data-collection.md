# Douyin Data Collection

This reference explains how to get from no prepared data to a usable `rows.json`.

## Goal

Collect keyword-related Douyin hot videos without downloading or transcribing them.

Output:

```text
rows.json
```

Each row must contain:

```json
{
  "aweme_id": "",
  "desc": "",
  "author": "",
  "create_time": 0,
  "digg_count": 0,
  "comment_count": 0,
  "collect_count": 0,
  "share_count": 0,
  "tags": [],
  "url": ""
}
```

## Why Browser Collection

Use a real logged-in Chrome browser because Douyin can block naked API requests with verification checks.

The browser provides:

- Login state
- Cookies
- Browser fingerprint
- Normal page behavior

Codex only intercepts responses the browser receives.

Do not print cookies.

## Setup

Start Chrome:

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --remote-debugging-port=9222 `
  --user-data-dir=D:\Temp\douyin-login-profile `
  --new-window https://www.douyin.com/
```

Ask the user to log in.

## Collection Logic

Use Playwright:

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp("http://127.0.0.1:9222")
    context = browser.contexts[0]
    page = context.new_page()
```

Open keyword search:

```text
https://www.douyin.com/search/{keyword}?type=video&sort_type=1&publish_time=7
```

Listen for:

```text
/aweme/v1/web/search/item/
```

Parse both:

```text
payload["aweme_list"][]
payload["data"][].aweme_info
```

Scroll while waiting so pagination responses are triggered.

## Field Mapping

Use:

```text
aweme_id                 -> aweme_id
desc                     -> desc
author.nickname          -> author
create_time              -> create_time
statistics.digg_count    -> digg_count
statistics.comment_count -> comment_count
statistics.collect_count -> collect_count
statistics.share_count   -> share_count
text_extra[].hashtag_name -> tags
```

URL:

```text
https://www.douyin.com/video/{aweme_id}
```

## Failure Handling

If zero rows are collected:

1. Confirm Chrome is running with remote debugging port `9222`.
2. Confirm the user is logged in.
3. Open the search page visibly and confirm results appear.
4. Wait longer and scroll.
5. Inspect whether the response path or JSON shape changed.
6. Do not fall back to naked requests as the default.

## Next Step

After `rows.json` exists, return to the skill's lightweight scoring stage.
