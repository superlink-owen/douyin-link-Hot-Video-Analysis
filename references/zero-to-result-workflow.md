# Zero To Result Workflow

Use this when the user knows nothing and wants to start from an industry or keyword.

## User Input

User may say:

```text
我是做家访的
我做律师账号
帮我找 AI 相关选题
我要泰国 FDA 方向的前20条
```

Extract the primary keyword:

```text
我是做家访的 -> 家访
我做律师账号 -> 律师
帮我找 AI 相关选题 -> AI
泰国 FDA 方向 -> 泰国FDA
```

If the phrase is too broad, still run the first keyword, then suggest adjacent keywords after the first table.

## Step 1: Prepare Login

If no logged-in browser is available, start Chrome:

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --remote-debugging-port=9222 `
  --user-data-dir=D:\Temp\douyin-login-profile `
  --new-window https://www.douyin.com/
```

Ask the user to log into Douyin.

Do not continue until the user confirms login.

## Step 2: Collect Top 20 Rows

Use the data collection method in `data-collection.md`.

Search:

```text
https://www.douyin.com/search/{keyword}?type=video&sort_type=1&publish_time=7
```

Collect 20 video rows if possible.

Save:

```text
outputs/{keyword}/rows.json
```

Each row must include:

- Video ID
- Title / description
- Author
- Publish time
- Likes
- Comments
- Collects
- Shares
- Tags
- URL

## Step 3: Build Candidate Pool

Score each row with:

```text
Value-output potential: 40
Keyword relevance: 20
Reusable transferability: 20
Engagement strength: 15
Analysis cost: 5
```

Output a candidate table using `output-templates.md`.

Important:

- Do not download videos.
- Do not transcribe audio.
- Do not OCR frames.
- Stop after the table and let the user choose.

## Step 4: User Chooses

Accept natural language selection:

```text
第4条
第4和第10条
前3条都要
第1条走OCR
第5条转写
```

Map the selected sequence number back to `aweme_id`.

## Step 5: Extract Copy For Selected Videos

For each selected video:

1. Download the video.
2. Decide extraction method:
   - Clear spoken video -> ASR
   - Screen text / no speech -> OCR
   - Both -> ASR + OCR
3. Extract copy.
4. Keep raw transcript and cleaned transcript separate.
5. Preserve video basis data.

Prefer local:

```text
E:\CodexSkills\douyin-link-storyboard
```

For ASR, use the skill's normal pipeline:

```text
downloaded/
transcripts/
artifacts/transcripts.jsonl
artifacts/timeline-draft.jsonl
```

If ASR returns only text such as `字幕by...`, treat it as likely no spoken copy and switch to OCR/visual analysis.

## Step 6: Output Selected Video Report

Use the selected video template in `output-templates.md`.

Each selected video must include:

- Basic video data
- Extracted copy
- Extraction method
- Value unit
- Transfer logic
- Reuse direction
- Final decision

## Step 7: Optional Next Actions

After the selected report, ask what the user wants next:

```text
继续深挖更多条
把这条改写成我的账号选题
把它做成口播文案
进入视频制作流程
```

Do not automatically create videos from topic research unless the user asks.
