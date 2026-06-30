---
name: douyin-topic-value-research
description: Research Douyin keyword-related hot videos for short-video creators from zero setup through logged-in browser data collection, lightweight candidate scoring, user selection, and selected ASR/OCR copy extraction. Use when Codex needs to help a user log into Douyin, collect keyword search results, extract titles/tags/engagement/publish times/video URLs, judge reusable value output, prepare candidate tables, or fetch selected video scripts for creator research.
---

# Douyin Topic Value Research

Use this skill to find and filter Douyin keyword-related hot videos without wasting time transcribing low-value samples.

Default workflow:

```text
zero setup -> Douyin login -> keyword search data -> top 20 lightweight table -> value-output scoring -> user chooses items -> selected ASR/OCR -> copy + value units
```

Do not download, transcribe, or OCR videos during the first lightweight screen unless the user explicitly selects items.

If the user gives an industry instead of a keyword, convert it to the primary search keyword first. For example, `我是做家访的` means use `家访` as the first keyword unless the user gives a more specific phrase.

When the user says "前20的账号", treat the first pass as "top 20 keyword-related videos and their authors". Do not crawl full creator accounts unless the user explicitly asks to analyze a selected creator's account history.

## Full Workflow From Zero

Use this complete sequence when the user has only a keyword and no prepared data:

1. Prepare local browser access.
2. Ask the user to log into Douyin in a real Chrome session.
3. Collect keyword search results through that logged-in browser.
4. Normalize the results into `rows.json`.
5. Build the lightweight candidate table.
6. Stop and let the user choose videos.
7. Only then download selected videos.
8. Extract selected copy with ASR, OCR, or ASR + OCR.
9. Output value units and reuse recommendations.

Never start from ASR. First collect and screen candidates.

Read `references/zero-to-result-workflow.md` when the user needs the complete beginner-facing path from nothing to usable results.

## Stage 0: Login And Data Collection

Use this stage before lightweight screening when no `rows.json` exists.

### Login Requirement

Use the user's own Douyin login state. Do not attempt to bypass CAPTCHA, account gates, login checks, or rate limits.

Recommended approach:

```text
Start real Chrome with remote debugging -> user logs into Douyin -> Playwright connects to Chrome -> open Douyin search -> intercept browser responses
```

Do not use naked `curl` or direct Python requests for Douyin search. Naked requests are likely to hit verification and return unusable data.

Do not print or expose cookies.

### Start Browser

Start Chrome with a persistent local profile and remote debugging port:

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --remote-debugging-port=9222 `
  --user-data-dir=D:\Temp\douyin-login-profile `
  --new-window https://www.douyin.com/
```

Ask the user to log into Douyin in that Chrome window.

Continue only after the user confirms login is complete.

### Search Collection

Use Playwright to connect to the real Chrome session:

```text
connect_over_cdp("http://127.0.0.1:9222")
```

Open:

```text
https://www.douyin.com/search/{keyword}?type=video&sort_type=1&publish_time=7
```

Filter meaning:

```text
type=video        video results
sort_type=1      most liked
publish_time=7   within one week
```

Listen for browser network responses containing:

```text
/aweme/v1/web/search/item/
```

Parse both response shapes:

```text
aweme_list[]
data[].aweme_info
```

Scroll the page until enough rows are collected or a timeout is reached.

### Required Row Fields

Normalize every video to:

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
  "url": "https://www.douyin.com/video/..."
}
```

Save these rows as `rows.json`. The lightweight screen must read this file or equivalent structured rows.

If search returns zero results, check:

- Is Chrome still running with port `9222`?
- Is the user logged into Douyin?
- Did the page actually load search results?
- Did Douyin change response shape?
- Did the request arrive later than the wait time?

Read `references/data-collection.md` when implementing or repairing the collection step.

## Core Rule

Prioritize videos with reusable value output, not videos that are merely hot.

A video has reusable value only if the audience can take away at least one valid value unit:

- Cause explanation
- Operating method
- Judgement standard
- Pitfall warning
- Trend judgement
- Action suggestion
- Case breakdown

If no value unit can be found, mark the video as `不复用`, even when engagement is high.

## Stage 1: Lightweight Screen

Use this stage when the user gives a keyword such as `codex`, `AI`, `律师`, `家纺`, or `泰国FDA`.

Collect or load the top 10-20 search results with the platform filters:

```text
搜索关键词 / 视频 / 最多点赞 / 一周内
```

Only use lightweight fields:

- Title / description
- Tags
- Author
- Publish time
- Likes
- Comments
- Collects
- Shares
- Video URL

Do not use ASR or OCR in this stage.

If the user asks for more candidates, increase the search result count before deep diving. It is acceptable to screen 20 results because this stage is cheap.

### Judgement Locations

For lightweight screening, judge value output mainly from:

1. Title / description
2. Tags
3. Author positioning
4. Engagement data
5. Publish time

Title / description is the primary location. Tags and data are only supporting signals.

### Scoring

Use a 100-point score:

```text
Value-output potential: 40
Keyword relevance: 20
Reusable transferability: 20
Engagement strength: 15
Analysis cost: 5
```

#### Value-output potential, 40

Score title / description for explicit value promises.

High-value signals:

- Why / reason / not A but B
- How / method / process / tutorial / zero-base
- Judgement / standard / suitable for whom
- Pitfall / avoid / do not
- Trend / change / future
- Action / what to do next
- Case / breakdown / workflow / review

Low-value signals:

- Pure emotion
- Pure shock
- Pure fear
- Pure result number
- Pure personal feeling
- Pure outcome display
- Pure complaint
- Pure exaggerated adjective
- Conclusion without object, reason, method, or standard

If the title only says things like `十分钟一百条`, `被吓到了`, `绷不住了`, `没活路了`, or `太强了`, score value-output low unless it also promises a method, explanation, standard, or breakdown.

#### Keyword relevance, 20

Score whether the video is really about the keyword, not just using it as a tag.

#### Reusable transferability, 20

Score whether the logic can be reused by the user's account or another industry.

Lower this score when the video is tied to a narrow personal business scenario and does not expose a reusable method.

#### Engagement strength, 15

Use likes, comments, collects, and shares. Prefer collect/like and share/like over raw likes.

Engagement never proves value output by itself.

#### Analysis cost, 5

Estimate whether the next step is cheap.

- Clear口播: lower cost
- Long video: higher cost
- No口播 / screen-heavy: mark likely OCR
- Mixed speech and on-screen text: mark ASR + OCR

## Lightweight Output

For each result, output:

```text
序号
标题/简介
作者
发布时间
点赞 / 评论 / 收藏 / 分享
标签
链接
总分
建议: 优先深挖 / 观察备用 / 暂时跳过
建议动作: ASR / OCR / ASR+OCR / 跳过
判定理由
```

After outputting the table, stop and ask the user to choose items. Do not deep-dive automatically.

User can select by saying:

```text
要第4条
第4和第10条
第1条走OCR
第5条转写
```

Use the lightweight table template in `references/output-templates.md`.

## Stage 2: User-Selected Deep Dive

Only run deep dive after the user selects one or more videos.

Use:

- ASR when the video has口播
- OCR when the video has little/no口播 and relies on screen text
- ASR + OCR when both speech and screen text carry meaning

For Douyin video copy extraction, prefer the existing local skill:

```text
E:\CodexSkills\douyin-link-storyboard
```

Its normal path is:

```text
download -> Whisper small via skill script -> txt + srt -> transcripts.jsonl -> timeline-draft.jsonl
```

Keep raw transcript separate from cleaned transcript.

### Selected Video Download

For selected videos, use the local `douyin-link-storyboard` skill or its pipeline. It should produce:

```text
downloaded/
transcripts/
artifacts/transcripts.jsonl
artifacts/timeline-draft.jsonl
artifacts/frame-summary.json
```

If ASR produces no usable speech, do not treat the video as having no copy automatically. Check whether the video is screen-text driven and switch to OCR.

Examples:

```text
ASR result only says "字幕by..." -> likely OCR/visual-text video
long spoken tutorial -> ASR first
screen recording with large captions -> OCR or ASR+OCR
```

## Deep-Dive Output

For each selected video, output:

```text
标题
视频基础信息
口播文案 or OCR文案
价值单元类型
价值单元内容
可迁移逻辑
可复用方向
最终判定: 可复用 / 可观察 / 不复用
```

Video basis must include:

- Video ID
- Author
- Publish time
- Likes
- Comments
- Collects
- Shares
- Tags
- URL

Do not output one long unseparated transcript. Separate each video clearly with headings and `---`.

Use the selected-video copy template in `references/output-templates.md`.

## Final Decision

Use only three final labels:

- `可复用`: has a valid value unit and can transfer to the user's account
- `可观察`: may have value but needs more ASR/OCR/comment confirmation
- `不复用`: no value unit or no transferable logic

High engagement plus no value unit is still `不复用`.

## References

Read `references/data-collection.md` when setting up Douyin login, browser interception, and row extraction.

Read `references/output-templates.md` before producing candidate tables or selected-video transcript reports.

Read `references/zero-to-result-workflow.md` when explaining or executing the full user journey for a non-technical user.

Read `references/value-output-rules.md` when scoring feels ambiguous or the user asks how the value-output rules are defined.
